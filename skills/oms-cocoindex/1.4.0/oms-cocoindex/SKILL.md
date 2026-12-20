---
name: oms-cocoindex
description: Build incremental data pipelines with cocoindex v1.4.0, a Python framework on a Rust engine for ETL, RAG indexing, vector search and knowledge graphs. Use when writing or debugging cocoindex v1 code - App, Environment, @coco.lifespan, @coco.fn memoization and batching, mount / mount_each / use_mount, target states, live components, the 22 built-in connectors (Postgres, Qdrant, LanceDB, Neo4j, Kafka, S3, Google Drive, Snowflake and more), embedding and text-splitting ops, or the cocoindex CLI - and when porting a v0.3 flow. The v0.3 API (flow_def, FlowBuilder, DataScope, DataSlice) does not exist in v1; do not mix the two vocabularies.
---

# Cocoindex v1.4.0 — Component-based Pipelines

Cocoindex pipelines are Python *components* mounted into an *Environment* and run by an *App*. You declare the target states you want (rows, points, files, graph nodes) as a function of the source, and the engine applies only the difference. Functions are decorated with `@coco.fn` (optionally memoized), or with `@coco.fn.as_async` when they need batching, a rate limit or a runner such as the GPU. Shared resources (DB pools, embedders) are provided in a `@coco.lifespan` function and read with `coco.use_context(KEY)`. State lives in a local LMDB store.

Coming from v0.3.37? That API was removed as a whole: see [Migration](#migration-from-v0337).

## Quick Start

```python
# pip install "cocoindex[postgres,sentence_transformers]"
import pathlib
from collections.abc import AsyncIterator
from dataclasses import dataclass
from typing import Annotated

import asyncpg
from numpy.typing import NDArray

import cocoindex as coco
from cocoindex.connectors import localfs, postgres
from cocoindex.ops.sentence_transformers import SentenceTransformerEmbedder
from cocoindex.ops.text import RecursiveSplitter
from cocoindex.resources.chunk import Chunk
from cocoindex.resources.file import FileLike, PatternFilePathMatcher
from cocoindex.resources.id import IdGenerator

PG_DB    = coco.ContextKey[asyncpg.Pool]("my_app.pg_db")
EMBEDDER = coco.ContextKey[SentenceTransformerEmbedder]("my_app.embedder", detect_change=True)

@coco.lifespan
async def env_lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    async with asyncpg.create_pool("postgres://localhost/mydb") as pool:
        builder.provide(PG_DB, pool)
        builder.provide(EMBEDDER, SentenceTransformerEmbedder("sentence-transformers/all-MiniLM-L6-v2"))
        yield

@dataclass
class DocEmbedding:
    id: int
    filename: str
    chunk_start: int
    chunk_end: int
    text: str
    embedding: Annotated[NDArray, EMBEDDER]   # vector size and type come from the embedder

@coco.fn
async def process_chunk(chunk: Chunk, filename: pathlib.PurePath, id_gen: IdGenerator,
                        table: postgres.TableTarget[DocEmbedding]) -> None:
    table.declare_row(row=DocEmbedding(
        id=await id_gen.next_id(chunk.text),
        filename=str(filename),
        chunk_start=chunk.start.char_offset,
        chunk_end=chunk.end.char_offset,
        text=chunk.text,
        embedding=await coco.use_context(EMBEDDER).embed(chunk.text),
    ))

@coco.fn(memo=True)      # an unchanged file is skipped
async def process_file(file: FileLike, table: postgres.TableTarget[DocEmbedding]) -> None:
    text = await file.read_text()
    chunks = RecursiveSplitter().split(text, chunk_size=2000, chunk_overlap=500, language="markdown")
    id_gen = IdGenerator()
    await coco.map(process_chunk, chunks, file.file_path.path, id_gen, table)

@coco.fn
async def app_main(sourcedir: pathlib.Path) -> None:
    target = await postgres.mount_table_target(
        PG_DB,
        table_name="doc_embeddings",
        table_schema=await postgres.TableSchema.from_class(DocEmbedding, primary_key=["id"]),
    )
    target.declare_vector_index(column="embedding")
    files = localfs.walk_dir(sourcedir, live=True, recursive=True,
                             path_matcher=PatternFilePathMatcher(included_patterns=["**/*.md"]))
    await coco.mount_each(process_file, files.items(), target)

app = coco.App(coco.AppConfig(name="MyApp"), app_main, sourcedir=pathlib.Path("./docs"))
```

Run it with `COCOINDEX_DB=./state.lmdb cocoindex update main.py`: one update, then exit. Add `-L` to keep watching the files; that needs the `live=True` on `walk_dir`. Source: [SRC:python/cocoindex/__init__.py:L13] · [SRC:examples/text_embedding/main.py:L2] · `live=True` [SRC:examples/files_transform/main.py:L23]

<!-- [MANUAL:quick-start-notes] -->
<!-- Add custom notes here. This section is preserved during skill updates. -->
<!-- [/MANUAL:quick-start-notes] -->

## Common Workflows

**Run an app.** `app.update()` returns an awaitable `UpdateHandle`; `app.update_blocking()` is the sync form. `live=True` keeps live components running, `full_reprocess=True` ignores every cache, `preview=True` returns the planned actions without applying them, and `component_selector=[...]` runs only the given `StablePath`s. [AST:python/cocoindex/_internal/app.py:L218] [SRC:python/cocoindex/_internal/app.py:L312]

```python
with coco.runtime():                 # starts and stops the environment; also `async with`
    app.update_blocking(report_to_stdout=True)

handle = app.update()                # async: follow progress, then take the result
result = await coco.show_progress(handle)
```

**Provide resources.** In a `@coco.lifespan` function use `builder.provide(KEY, value)`, `builder.provide_with(KEY, cm)` or `await builder.provide_async_with(KEY, cm)`, then read with `coco.use_context(KEY)` in any component. Outside components: `(await coco.default_env()).get_context(KEY)`. [SRC:python/cocoindex/_internal/environment.py:L504] [AST:python/cocoindex/_internal/component_ctx.py:L423] [SRC:python/cocoindex/_internal/environment.py:L299]

**Mount components.** Each takes an optional leading `coco.component_subpath(...)`:

- `await coco.mount(fn, *args)`: one component in the background. [AST:python/cocoindex/_internal/api.py:L359]
- `await coco.mount_each(fn, items, *args)`: one per `(key, item)`; `fn` gets the item. A key that repeats raises `AlreadyDeclaredError`. [AST:python/cocoindex/_internal/api.py:L454]
- `result = await coco.use_mount(fn, *args)`: waits for the child's return value. [AST:python/cocoindex/_internal/api.py:L190]
- `await coco.map(fn, items, *args)`: plain concurrency, no components. [AST:python/cocoindex/_internal/api.py:L611]

**Write to a target.** Mount it with the connector's `mount_*_target(...)`, then declare rows, points or files on it. What you stop declaring is deleted. Which connector, and its parameters: [connectors.md](references/connectors.md).

**Batch, rate-limit, use the GPU.** Only `@coco.fn.as_async` does this: `@coco.fn` raises `ValueError` for `batching`, `max_batch_size`, `max_in_flight`, `rate_limiter` and `runner`. [SRC:python/cocoindex/_internal/function.py:L2298]

```python
@coco.fn.as_async(batching=True, max_batch_size=64, runner=coco.GPU(0.5))   # half a GPU per batch
def embed_batch(texts: list[str]) -> list[NDArray]:
    device = f"cuda:{coco.current_gpu()}"
    ...

vector = await embed_batch("one text")     # callers pass one item
```

**Embed, split, transcribe.** `SentenceTransformerEmbedder` (local) and `LiteLLMEmbedder` (any provider) both have `await embed(text)`; `RecursiveSplitter` splits text and code; `LiteLLMTranscriber` turns audio into text. No op extracts with an LLM: call `litellm.acompletion` in a memoized function with `deps={"model": ..., "prompt": ...}`. [AST:python/cocoindex/ops/sentence_transformers.py:L53] [AST:python/cocoindex/ops/litellm.py:L344] [AST:python/cocoindex/ops/text.py:L121] [AST:python/cocoindex/ops/litellm.py:L612] [SRC:examples/hn_trending_topics/main.py:L109]

**Handle failures.** A failed background component is logged and does not stop the others. To act on it, use `async with coco.exception_handler(handler): ...` or `builder.set_exception_handler(handler)`. Returning from the handler swallows the failure; raising passes it on. [AST:python/cocoindex/_internal/component_ctx.py:L524]

**Poll a source.** `await coco.mount(coco.auto_refresh(sync_users, interval=datetime.timedelta(minutes=5)), target)` runs `sync_users` again after each interval in live mode. [AST:python/cocoindex/_internal/live_component.py:L635]

**Keep a value between runs.** `cur = coco.use_state("cursor", initial_value=0)`; read and assign `cur.value`. [AST:python/cocoindex/_internal/api.py:L842]

## Key API Summary

| Export | What it is | Provenance |
|---|---|---|
| `App(name_or_config, main_fn, /, *args, **kwargs)` | Pipeline runner. `update(*, full_reprocess, live, preview, component_selector)`, `update_blocking(*, report_to_stdout, ...)`, `await drop()`, `drop_blocking(*, report_to_stdout)`. | [AST:python/cocoindex/_internal/app.py:L218] |
| `AppConfig(name, environment=..., max_inflight_components=None)` | Config of an `App`. The default environment starts on first use. | [AST:python/cocoindex/_internal/app.py:L212] |
| `UpdateHandle[R]` | Awaitable; `stats()`, `watch()`, `result()`. | [AST:python/cocoindex/_internal/app.py:L55] |
| `Environment(settings, *, name, context_provider, event_loop, exception_handler)` | The runtime. `get_context(key)`, `close()`. Rarely built by hand. | [AST:python/cocoindex/_internal/environment.py:L210] |
| `EnvironmentBuilder` | Argument of the lifespan: `settings`, `provide`, `provide_with`, `provide_async_with`, `set_exception_handler`. | [AST:python/cocoindex/_internal/environment.py:L114] |
| `lifespan` | Decorator that registers the lifespan. | [SRC:python/cocoindex/_internal/environment.py:L504] |
| `fn` | `@coco.fn` takes `memo`, `memo_key`, `version`, `logic_tracking` and `deps`, all by keyword, and keeps sync or async. `@coco.fn.as_async(...)` adds `batching, max_batch_size, max_in_flight, rate_limiter, runner` and always gives an async function. | [SRC:python/cocoindex/_internal/function.py:L2445] |
| `mount`, `mount_each`, `use_mount`, `mount_target`, `map` | Start components, targets and concurrent calls. All async. | [AST:python/cocoindex/_internal/api.py:L359] [AST:python/cocoindex/_internal/api.py:L696] |
| `component_subpath(*key_parts)` | Names a component; first argument of a mount, or a `with` block that prefixes mounts. | [AST:python/cocoindex/_internal/component_ctx.py:L348] |
| `start`, `stop`, `start_blocking`, `stop_blocking`, `runtime()`, `default_env()` | Lifecycle of the default environment. | [AST:python/cocoindex/_internal/api.py:L734] [AST:python/cocoindex/_internal/api.py:L786] |
| `GPU`, `GPU(fraction)`, `GPURunner`, `Runner` | Runners for `as_async`. The GPU pool has one slot per GPU, shared by fraction. | [SRC:python/cocoindex/_internal/runner.py:L527] [AST:python/cocoindex/_internal/runner.py:L405] |
| `configure_gpu_pool(num_gpus)`, `current_gpu()`, `current_gpus()`, `current_gpu_fraction()`, `GPUPool` | Size of the pool, and the GPU a call was given. | [AST:python/cocoindex/_internal/runner.py:L373] [AST:python/cocoindex/_internal/runner.py:L324] [SRC:python/cocoindex/_internal/core.pyi:L849] |
| `RetryWithSmallerBatch` | Raise it in a batched body to retry with smaller batches. | [AST:python/cocoindex/_internal/batching.py:L31] |
| `ContextKey[T](key, *, detect_change=False)` | Typed key of a provided value. With `detect_change`, a new value invalidates the memo entries that read it. | [AST:python/cocoindex/_internal/context_keys.py:L99] |
| `Settings(db_path, db_settings, ...)`, `LmdbSettings(max_dbs, map_size)` | State store settings. `Settings.from_env()` reads `COCOINDEX_LMDB_MAX_DBS` and `COCOINDEX_LMDB_MAP_SIZE` only. | [AST:python/cocoindex/_internal/setting.py:L59] [AST:python/cocoindex/_internal/setting.py:L24] |
| `TargetHandler`, `TargetActionSink[ActionT]`, `TargetReconcileOutput`, `TargetStateProvider`, `TargetState` | For connector authors: `reconcile()`, then a sink from `from_fn` or `from_async_fn`, with `child_handler=` for containers. | [AST:python/cocoindex/_internal/target_state.py:L526] [AST:python/cocoindex/_internal/target_state.py:L228] |
| `declare_target_state`, `declare_target_state_with_child`, `register_root_target_states_provider` | Declare states; register a connector's handler. | [AST:python/cocoindex/_internal/target_state.py:L614] [AST:python/cocoindex/_internal/target_state.py:L659] |
| `LiveComponent`, `LiveComponentOperator`, `LiveMapFeed`, `LiveMapView`, `LiveMapSubscriber`, `auto_refresh` | Continuous components and change feeds. | [AST:python/cocoindex/_internal/live_component.py:L203] [AST:python/cocoindex/_internal/live_component.py:L502] |
| `exception_handler`, `ExceptionContext`, `ExceptionHandler` | Handlers for failures of background components. | [AST:python/cocoindex/_internal/component_ctx.py:L524] [AST:python/cocoindex/_internal/component_ctx.py:L62] |
| `use_state(key, initial_value=None, *, type_hint=None)`, `StateHandle` | A value per component that lasts between runs. | [AST:python/cocoindex/_internal/api.py:L842] |
| `stats_group(title, *, report_to_stdout=False)`, `StatsGroupHandle` | Separate progress for part of an update. | [AST:python/cocoindex/_internal/component_ctx.py:L481] |
| `timeout(duration: timedelta)`, `check_cancellation()`, `DeadlineExceededError` | Cooperative deadlines. | [AST:python/cocoindex/_internal/deadline.py:L36] |
| `LogicDep`, `use_logic_dep`, `logic_propagated_to_callers` | Logic dependencies per call, and through callbacks. | [AST:python/cocoindex/_internal/logic_dep.py:L29] [AST:python/cocoindex/_internal/logic_propagated_to_callers.py:L144] |
| `DataDep`, `use_data_dep` | Record data a memoized function reads itself. Experimental. | [AST:python/cocoindex/_internal/data_dep.py:L66] |
| `register_memo_type`, `register_memo_key_function`, `memo_fingerprint`, `prev_type_id`, `NotMemoKeyable` | How values enter memo keys. | [AST:python/cocoindex/_internal/memo_fingerprint.py:L356] |
| `unpickle_safe`, `serialize_by_pickle` | Class decorators for stored values. | [AST:python/cocoindex/_internal/serde.py:L164] |
| `AlreadyDeclaredError` | `ValueError` for a key declared twice. | [SRC:python/cocoindex/_internal/core.pyi:L26] |

Deprecated: `ChildTargetDef` and `ChildSlot` (use `child_handler=`), `logic_tracked` (now `logic_propagated_to_callers`). [AST:python/cocoindex/_internal/target_state.py:L141] [AST:python/cocoindex/_internal/target_state.py:L118] [AST:python/cocoindex/_internal/logic_propagated_to_callers.py:L211]

See:
- [Component API](references/component-api.md): App, environment, lifespan, `fn`, batching, GPU pool, mounts, exception handlers, state, timeouts
- [Memoization](references/memoization.md): memo keys, state functions, logic and data dependencies
- [Connectors](references/connectors.md): which package, extras, shared contract; then [files](references/connectors-files.md), [streams](references/connectors-streams.md), [SQL](references/connectors-sql.md), [vector stores](references/connectors-vector.md), [graphs](references/connectors-graph.md)
- [Target states](references/target-state.md): writing a target connector
- [Live components](references/live-components.md): `process_live`, feeds, views
- [Ops](references/ops.md): text, code search, embedders, transcription, entity resolution
- [Resources](references/resources.md): files, chunks, ids, vector schemas, `LiveMap`, `RateLimiter`
- [Settings and CLI](references/settings-cli.md)
- [Internal names](references/internals.md): other names of the source, for reading a traceback or connector code, and how to import one

<!-- [MANUAL:api-notes] -->
<!-- Add custom notes here. This section is preserved during skill updates. -->
<!-- [/MANUAL:api-notes] -->

## Key Types

```python
# Paths and keys
StableKey = None | bool | int | str | bytes | uuid.UUID | Symbol | tuple[StableKey, ...]
StablePath              # path of a component; `/` appends a part
ROOT_PATH               # the empty StablePath
Symbol                  # a name that is not a string key: coco.Symbol("setup")

# Updates
UpdateStatus            # StrEnum: "running" | "ready"
ComponentStats          # num_execution_starts, num_unchanged, num_adds, num_deletes, num_reprocesses, num_errors; num_processed, num_finished, num_in_progress
UpdateStats             # by_component: dict[str, ComponentStats]; total
UpdateSnapshot[R]       # stats, status, result
UpdateHandle[R]         # awaitable; stats(), watch(), result()
DropHandle              # awaitable; stats(), watch(). App.drop() itself returns None
ComponentMountHandle    # await handle.ready()

# Static typing of pending and resolved targets
PendingS, ResolvedS, MaybePendingS, ResolvesTo[ResolvedT]

# Absence
NON_EXISTENCE           # the only NonExistenceType instance; test with is_non_existence(obj)
MemoStateOutcome        # (state, memo_valid=False, recollect_after_run=False)

# Decorator option
LogicTracking = Literal["full", "self"] | None
```

Provenance: [SRC:python/cocoindex/_internal/stable_path.py:L9] [SRC:python/cocoindex/_internal/stable_path.py:L10] [AST:python/cocoindex/_internal/stable_path.py:L16] [SRC:python/cocoindex/_internal/stable_path.py:L59] · [AST:python/cocoindex/_internal/update_stats.py:L136] [AST:python/cocoindex/_internal/update_stats.py:L141] [AST:python/cocoindex/_internal/update_stats.py:L166] [AST:python/cocoindex/_internal/update_stats.py:L186] · [AST:python/cocoindex/_internal/app.py:L159] · [AST:python/cocoindex/_internal/api.py:L158] · [AST:python/cocoindex/_internal/pending_marker.py:L74] [AST:python/cocoindex/_internal/pending_marker.py:L89] [SRC:python/cocoindex/_internal/pending_marker.py:L115] [AST:python/cocoindex/_internal/pending_marker.py:L118] · [AST:python/cocoindex/_internal/typing.py:L51] [SRC:python/cocoindex/_internal/typing.py:L64] [AST:python/cocoindex/_internal/typing.py:L67] [AST:python/cocoindex/_internal/typing.py:L71] · [SRC:python/cocoindex/_internal/function.py:L91]

## Architecture at a Glance

- **Entry point:** `cocoindex/__init__.py` re-exports the 98 names of `_internal/api.py`'s `__all__`. Always `import cocoindex as coco`. [SRC:python/cocoindex/__init__.py:L13] [SRC:python/cocoindex/_internal/api.py:L955]
- **Submodules are not loaded by that import.** Import `cocoindex.connectors.*`, `cocoindex.ops.*` and `cocoindex.resources.*` yourself; `coco.resources` raises `AttributeError`.
- **Connectors:** 22 packages in `cocoindex.connectors`: `amazon_s3`, `azure_blob`, `bigquery`, `discord`, `doris`, `falkordb`, `google_docs`, `google_drive`, `iggy`, `kafka`, `lancedb`, `localfs`, `neo4j`, `oci_object_storage`, `postgres`, `qdrant`, `snowflake`, `sqlite`, `surrealdb`, `turbopuffer`, `valkey`, `zvec`.
- **Ops:** `cocoindex.ops.{code,litellm,sentence_transformers,text}` and `cocoindex.ops.entity_resolution`.
- **Resources:** `cocoindex.resources.{chunk,embedder,file,id,live_map,rate_limit,schema,view}`.
- **State:** an LMDB store at `Settings.db_path`, which the default environment takes from `COCOINDEX_DB` when you set none. [SRC:python/cocoindex/_internal/environment.py:L434]
- **Rust:** the engine is in `rust/`, behind `cocoindex._internal.core`. There is also a Rust SDK crate, `cocoindex` [SRC:rust/sdk/cocoindex/Cargo.toml:L2], with its own CLI [SRC:rust/cli/Cargo.toml:L2]. This skill covers the Python API only.

## CLI

```sh
cocoindex [-V] [-e ENV_FILE] [-d APP_DIR] COMMAND ...

cocoindex update APP_TARGET [-L] [--preview] [--select PATH]... [--full-reprocess] [--reset] [-f] [-q]
cocoindex show [APP_TARGET] [STABLE_PATH] [--db PATH --app-name NAME] [--tree] [-l] [-r] [-p] [--fingerprints] [--target-states]
cocoindex ls   [APP_TARGET] [--db PATH]
cocoindex drop APP_TARGET [-f] [-q]
cocoindex init [PROJECT_NAME] [--dir DIR]
cocoindex auth sign-in  google-drive|google-docs [CLIENT_SECRETS] [--token-path PATH]
cocoindex auth sign-out google-drive|google-docs [--token-path PATH]
```
[AST:python/cocoindex/cli.py:L637] [AST:python/cocoindex/cli.py:L1184] [AST:python/cocoindex/cli.py:L754]

- `APP_TARGET` is a `.py` path or a module name, with `:app_name` or `:app_name@env_name` when the module registers several apps. The suffix is the app's name, not a variable or a v0.3 flow.
- `update` exits with status 1 when a component failed and no handler swallowed it, except with `--live`. [SRC:python/cocoindex/cli.py:L1197]
- `--reset` and `drop` delete target data. They ask first, unless you pass `-f`.

Every option: [settings-cli.md](references/settings-cli.md#cli-the-cocoindex-command).

## Migration from v0.3.37

Every public module of v0.3.37 is gone, so a port is a rewrite. Existing v0.3.37 state (in Postgres) cannot be read: plan to index again.

| v0.3.37 | v1.4.0 |
|---|---|
| `@cocoindex.flow_def(name=...)`, `open_flow(name, fl_def)` | `coco.App(coco.AppConfig(name=...), main_fn, ...)` with a `@coco.fn` function |
| `@cocoindex.transform_flow()` | `@coco.fn` |
| `FlowBuilder.add_source(spec)` | `await coco.mount_each(fn, items, ...)`, where `items` is `localfs.walk_dir(...).items()`, `postgres.PgTableSource(...).fetch_rows().items(key_fn)` (`key_fn` maps a row to its key), or for Kafka the feed itself: `kafka.topic_as_map(consumer, "topic")` [AST:python/cocoindex/connectors/kafka/_source.py:L502] |
| `DataSlice.transform(...)`, `.row()` | a normal call, `await coco.map(fn, items)`, or `await coco.mount(...)` |
| `DataCollector.collect(...)`, `.export(...)` | `target = await postgres.mount_table_target(...)`, then `target.declare_row(row=...)` |
| `Flow.update()`, `Flow.setup()` | `app.update_blocking()` or `await app.update()`; setup is part of it |
| `Flow.drop()` | `await app.drop()` or `app.drop_blocking()` |
| `FlowLiveUpdater(flow)` | `app.update(live=True)`; follow `handle.watch()` |
| `functions.SplitRecursively`, `SplitBySeparators` | `ops.text.RecursiveSplitter`, `SeparatorSplitter` |
| `functions.DetectProgrammingLanguage`, `ParseJson` | `ops.text.detect_code_language(filename=...)`, `json.loads` |
| `functions.SentenceTransformerEmbed` | `ops.sentence_transformers.SentenceTransformerEmbedder(...)` |
| `functions.EmbedText(api_type=..., model=...)`, `LlmSpec`, `LlmApiType`, the provider configs | `ops.litellm.LiteLLMEmbedder("provider/model", api_key=...)` |
| `functions.ExtractByLlm(...)` | no op: call `litellm.acompletion` in a memoized `@coco.fn` |
| `sources.LocalFile`, `GoogleDrive`, `AmazonS3`, `AzureBlob`, `Postgres` | `connectors.localfs`, `google_drive`, `amazon_s3`, `azure_blob`, `postgres` |
| `targets.Postgres`, `Qdrant`, `LanceDB`, `Neo4j`, `FalkorDB`, `Turbopuffer`, `DorisTarget` | `connectors.postgres`, `qdrant`, `lancedb`, `neo4j`, `falkordb`, `turbopuffer`, `doris` |
| `targets.Pinecone`, `ChromaDB`, `Ladybug` | no built-in connector: [write one](references/connectors.md#writing-a-connector-of-your-own) |
| `VectorSimilarityMetric`, `VectorIndexDef`, `FtsIndexDef` | options of each connector, such as `target.declare_vector_index(column=..., metric="cosine")` |
| `Settings(database=DatabaseConnectionSpec(...))` | `coco.Settings(db_path=...)`: LMDB, no Postgres |
| `auth_registry.add_auth_entry`, `ref_auth_entry` | `builder.provide(KEY, value)` and `coco.use_context(KEY)` |
| `GlobalExecutionOptions`, `ServerSettings`, `QueryInfo`, `QueryOutput`, `Flow.add_query_handler` | gone. Limit concurrency with `AppConfig(max_inflight_components=...)`; query the target store with its own client |
| `utils.get_target_default_name`, `get_target_storage_default_name` | gone; you name each table, collection or index yourself |
| `add_flow_def`, `remove_flow`, `Flow.close()`, `cocoindex.storages` | gone; `app.drop()` removes an app and what it wrote |
| `cocoindex setup`, `evaluate`, `server` | gone; `update` sets up, `update --preview` shows planned changes |

## Gotchas

- **Pin the version:** `cocoindex==1.4.0` in `requirements.txt` or `pyproject.toml`. v1 minor releases remove names and change behavior: 1.0.0 still had `ServerSettings` and `QueryInfo`, and 1.4.0 does not.
- **`mount*`, `map`, `App.update`, `App.drop`, `start` and `stop` are async.** From sync code use `update_blocking()`, `drop_blocking()`, `start_blocking()`, `stop_blocking()`. [SRC:python/cocoindex/_internal/app.py:L371] [AST:python/cocoindex/_internal/api.py:L744]
- **`Settings.from_env()` does not read `COCOINDEX_DB`.** Only the default environment does, and it raises `ValueError` when neither `db_path` nor the variable is set. [SRC:python/cocoindex/_internal/setting.py:L122] [SRC:python/cocoindex/_internal/environment.py:L434]
- **A live component runs `process_live` in one-shot updates too.** `mark_ready()` ends it there: a `process_live` that loops must call it after the first full pass, or the update never finishes. `LiveMapFeed` sources such as Kafka work in one-shot updates: they catch up and stop. [SRC:python/cocoindex/_internal/live_component.py:L417]
- **Inside `process_live` use the operator.** `coco.mount`, `mount_each` and `use_mount` raise `RuntimeError` there. [SRC:python/cocoindex/_internal/live_component.py:L94]
- **`deps=` is read once, when the function is decorated.** Pass per-call values as arguments. [SRC:python/cocoindex/_internal/function.py:L2274]
- **A repeated `ContextKey` name or `mount_each` key raises `AlreadyDeclaredError`**, a `ValueError`. Use names such as `"my_module.PG_DB"`. [SRC:python/cocoindex/_internal/context_keys.py:L107]
- **`logic_tracking` decides what a code change invalidates:** `"full"` (the default) follows the function and every `@coco.fn` function it reaches, `"self"` the function alone, `None` nothing (and then `deps` is not allowed). Editing a plain helper without `@coco.fn` re-runs nothing. [SRC:python/cocoindex/_internal/function.py:L91] [SRC:docs/src/content/docs/programming_guide/function.mdx:L94]
- **`use_mount` returns what the child returns.** `ResolvesTo[T]` only tells the type checker that a pending target comes back resolved.
- **The GPU runner works in this process by default.** `COCOINDEX_RUN_GPU_IN_SUBPROCESS=1` moves GPU work to worker processes; the function and its arguments must then be picklable. [SRC:python/cocoindex/_internal/runner.py:L440]
- **Same name, different connector.** `TableSchema`, `ColumnDef`, `mount_table_target` and others exist in many packages and are not interchangeable: write `postgres.TableSchema`.
- **`@coco.fn.as_async` batches take one item per call.** The body gets a list, the caller does not pass one.
- **`cocoindex.connectorkits` and `cocoindex.inspect` are left out of this skill on purpose**, apart from `connectorkits.target.ManagedBy`.

<!-- [MANUAL:integration-notes] -->
<!-- Add custom notes here. This section is preserved during skill updates. -->
<!-- [/MANUAL:integration-notes] -->
