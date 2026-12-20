# Connectors

Cocoindex v1.4.0 ships 22 connector packages under `cocoindex.connectors`. Import one with `from cocoindex.connectors import <package>`; each package exposes the union of its modules' `__all__`.

**Several packages declare the same names**: `TableSchema`, `ColumnDef`, `ValueEncoder`, `table_target`, `declare_table_target`, `mount_table_target`, `TopicStream`, `VectorDef` and more. They are different objects with different parameters. Read the section of the package you use, write the name with its package (`postgres.TableSchema`), and never pass one package's object to another's.

## Which package

| Package | Role | Install `cocoindex[...]` | Section |
|---|---|---|---|
| `localfs` | source (live) and target | none needed | [files](connectors-files.md#local-filesystem--cocoindexconnectorslocalfs) |
| `amazon_s3` | source | `amazon_s3` | [files](connectors-files.md#amazon-s3--cocoindexconnectorsamazon_s3) |
| `azure_blob` | source | `azure_blob`, and `aiohttp` beside it | [files](connectors-files.md#azure-blob-storage--cocoindexconnectorsazure_blob) |
| `oci_object_storage` | source (live with a stream) | **`oci`** | [files](connectors-files.md#oci-object-storage--cocoindexconnectorsoci_object_storage) |
| `google_drive` | source | `google_drive` | [files](connectors-files.md#google-drive--cocoindexconnectorsgoogle_drive) |
| `google_docs` | target, with read-back (experimental) | `google_docs` | [files](connectors-files.md#google-docs--cocoindexconnectorsgoogle_docs) |
| `kafka` | source (live) and target | `kafka` | [streams](connectors-streams.md#kafka--cocoindexconnectorskafka) |
| `iggy` | source (live) and target | `iggy` | [streams](connectors-streams.md#iggy--cocoindexconnectorsiggy) |
| `discord` | source | `discord` | [streams](connectors-streams.md#discord--cocoindexconnectorsdiscord) |
| `postgres` | source and target (pgvector) | `postgres` | [sql](connectors-sql.md#postgres--cocoindexconnectorspostgres) |
| `sqlite` | target (sqlite-vec) | `sqlite`, for vectors only | [sql](connectors-sql.md#sqlite--cocoindexconnectorssqlite) |
| `doris` | target | `doris` | [sql](connectors-sql.md#doris--cocoindexconnectorsdoris) |
| `bigquery` | target | `bigquery` | [sql](connectors-sql.md#bigquery--cocoindexconnectorsbigquery) |
| `snowflake` | target | `snowflake` | [sql](connectors-sql.md#snowflake--cocoindexconnectorssnowflake) |
| `qdrant` | target | `qdrant` | [vector](connectors-vector.md#qdrant--cocoindexconnectorsqdrant) |
| `lancedb` | target | `lancedb` | [vector](connectors-vector.md#lancedb--cocoindexconnectorslancedb) |
| `turbopuffer` | target | `turbopuffer` | [vector](connectors-vector.md#turbopuffer--cocoindexconnectorsturbopuffer) |
| `valkey` | target | `valkey` | [vector](connectors-vector.md#valkey--cocoindexconnectorsvalkey) |
| `zvec` | target (in-process) | `zvec` | [vector](connectors-vector.md#zvec--cocoindexconnectorszvec) |
| `neo4j` | target (graph) | `neo4j` | [graph](connectors-graph.md#neo4j--cocoindexconnectorsneo4j) |
| `falkordb` | target (graph) | `falkordb` | [graph](connectors-graph.md#falkordb--cocoindexconnectorsfalkordb) |
| `surrealdb` | target (tables and relations) | `surrealdb` | [graph](connectors-graph.md#surrealdb--cocoindexconnectorssurrealdb) |

The extras are declared in `pyproject.toml` [SRC:pyproject.toml:L76].

## What they share

**A source** gives keyed items to `coco.mount_each`: the result of an `items()` method, or the feed itself for `kafka.topic_as_map` and `iggy.topic_as_map`.

```python
await coco.mount_each(process_file, localfs.walk_dir(path, live=True).items(), target)
```

**A target** comes in three forms (`google_docs` has only `declare_doc`). Take the first one unless you have a reason not to:

| Form | Returns | Use |
|---|---|---|
| `await pkg.mount_<kind>_target(db, name, ...)` | a target that is ready | in the pipeline: declare rows, points or files on it |
| `pkg.declare_<kind>_target(db, name, ...)` | a pending target (`coco.PendingS`) | inside a child component that returns it through `coco.use_mount` |
| `pkg.<kind>_target(db, name, ...)` | a `coco.TargetState` | to pass to `coco.mount_target` yourself |

- **The connection is a `ContextKey`.** Provide the client or pool in the lifespan and pass the key, not the client. The key's name is part of the target's identity, so renaming it makes CocoIndex treat the target as new [SRC:python/cocoindex/connectors/postgres/_target.py:L1711].
- **`managed_by`** (every target but those of `localfs`, `google_docs`, `kafka` and `iggy` has it) takes `ManagedBy.SYSTEM` (the default: CocoIndex creates, alters and drops the container) or `ManagedBy.USER` (you own the container, CocoIndex only writes into it): `from cocoindex.connectorkits.target import ManagedBy` [SRC:python/cocoindex/connectorkits/target.py:L10]. `cocoindex.connectorkits` is otherwise left out of this skill on purpose.
- **A target you stop declaring is removed**, with its data, unless you manage it yourself.
- **These targets write a nested dataclass or Pydantic value as text, not as an object.** `postgres`, `sqlite`, `bigquery`, `snowflake`, `doris`, `lancedb` and `zvec` put its `str()` into the JSON they store: `"Address(city='x')"` for a dataclass, `"city='x'"` for a Pydantic model, also inside a list or a dict. Make the field a `dict` and fill it with `dataclasses.asdict(...)` or `.model_dump()` [SRC:python/cocoindex/connectors/postgres/_target.py:L179] [SRC:python/cocoindex/connectors/sqlite/_target.py:L232]. `valkey` stores the `str()` of every payload value, a `dict` included: give it the text you want, such as `json.dumps(...)` [SRC:python/cocoindex/connectors/valkey/_target.py:L384].

## Writing a connector of your own

1. Write a `TargetHandler` with `reconcile()` and a module-level `TargetActionSink`. A container passes `child_handler=` to the sink. See [target-state.md](target-state.md).
2. Register it once at import: `_PROVIDER = coco.register_root_target_states_provider("my_connector", MyHandler())` [AST:python/cocoindex/_internal/target_state.py:L659].
3. Wrap the provider in a class with your own methods (`declare_row(...)`), and give users a `mount_*_target` that calls `coco.mount_target(state)` [AST:python/cocoindex/_internal/api.py:L696].
4. For a source, subclass `FileLike` ([resources.md](resources.md#filelike)) or return an async iterable of `(key, item)`; for a live one, implement `LiveMapView` or `LiveMapFeed` ([live-components.md](live-components.md#livemapfeed-and-livemapview)).

`python/cocoindex/connectors/postgres/_target.py` is the fullest example in the source.

## v0.3.37 backends: where they are now

| v0.3.37 | v1.4.0 |
|---|---|
| `sources.AzureBlob` | `cocoindex.connectors.azure_blob` |
| `targets.Neo4j` | `cocoindex.connectors.neo4j` |
| `targets.FalkorDB` | `cocoindex.connectors.falkordb` |
| `targets.Turbopuffer` | `cocoindex.connectors.turbopuffer` |
| `targets.Nodes` / `targets.Relationships` | the node and relationship targets of `neo4j` and `falkordb`, the relation target of `surrealdb` |
| `targets.PostgresSqlCommand` | `postgres.TableTarget.declare_sql_command_attachment(...)` |
| `targets.Pinecone`, `targets.ChromaDB`, `targets.Ladybug` (formerly Kuzu) | no built-in connector: write one as above |
