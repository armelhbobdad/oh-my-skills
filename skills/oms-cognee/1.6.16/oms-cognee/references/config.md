# cognee.config — Full Method Reference

`cognee.config` is a namespace class with 45 static methods: 44 public ones plus the private `_update_config` helper the bulk setters share. The setters mutate Cognee's global runtime state — call them before any `add`/`cognify`/`search` invocation. `get`/`get_all` read it back. Changes stay in-memory for the current process unless `set(..., persist=True)` writes them to `.env`. Graph and vector engines are cached per set of connection settings, so an engine requested after a change uses the new values; when backend access control gives a dataset its own databases, that dataset's stored connection details are used instead of the global graph and vector settings. `[SRC:cognee/api/v1/config/config.py:L3-L9]` `[SRC:cognee/api/v1/config/config.py:L186-L187]`

Source: `[AST:cognee/api/v1/config/config.py:L180]`

Every bulk `set_*_config(config_dict)` setter goes through `_update_config`, which raises `InvalidConfigAttributeError` on unknown keys and coerces string values to the field's declared `bool`/`int`/`float` type (so `"true"` or `"4"` land as `True` / `4`). `[SRC:cognee/api/v1/config/config.py:L444-L454]` `[SRC:cognee/api/v1/config/config.py:L144-L177]`

## Contents

- [System paths](#system-paths)
- [LLM configuration](#llm-configuration)
- [Embedding configuration](#embedding-configuration)
- [Chunking configuration](#chunking-configuration)
- [Vector database configuration](#vector-database-configuration)
- [Graph database configuration](#graph-database-configuration)
- [Relational and migration DB configuration](#relational-and-migration-db-configuration)
- [Translation configuration](#translation-configuration)
- [Recall configuration](#recall-configuration)
- [Models / monitoring](#models--monitoring)
- [Generic setter](#generic-setter)
- [Generic getters](#generic-getters)

## System paths

- `system_root_directory(system_root_directory: str)` — Sets the base directory and cascades to relational/graph/vector DB paths. When `vector_db_provider == "lancedb"`, updates `vector_db_url` to `{databases_directory_path}/cognee.lancedb`. `[SRC:cognee/api/v1/config/config.py:L210]`
- `data_root_directory(data_root_directory: str)` — Sets the ingestion data root. `[SRC:cognee/api/v1/config/config.py:L238]`

## LLM configuration

- `set_llm_provider(llm_provider: str)` — One of `"openai"` (default), `"anthropic"`, `"gemini"`, `"ollama"`, `"mistral"`, `"bedrock"`, `"azure"`, `"custom"` (a generic API at the URL set with `set_llm_endpoint`), `"llama_cpp"`, `"mcp-sampling"` (completions are delegated to the host MCP session, so no API key is needed). The name is checked when the LLM client is created, not when it is set. `[SRC:cognee/infrastructure/llm/config.py:L21-L34]` `[SRC:cognee/infrastructure/llm/config.py:L111]` `[SRC:cognee/api/v1/config/config.py:L372]` `[SRC:cognee/api/v1/config/config.py:L377-L382]`
- `set_llm_endpoint(llm_endpoint: str)` — Custom base URL for the LLM API. `[SRC:cognee/api/v1/config/config.py:L388]`
- `set_llm_model(llm_model: str)` — Model identifier (e.g., `"gpt-4o-mini"`, `"claude-3-sonnet"`). `[SRC:cognee/api/v1/config/config.py:L400]`
- `set_llm_api_key(llm_api_key: str)` — API key for the LLM provider. `[SRC:cognee/api/v1/config/config.py:L412]`
- `set_llm_config(config_dict: dict)` — Bulk update of LLM config. Raises `InvalidConfigAttributeError` on unknown keys. `[SRC:cognee/api/v1/config/config.py:L459]`

## Embedding configuration

- `set_embedding_provider(embedding_provider: str)` — e.g., `"openai"`, `"fastembed"`, `"azure"`, `"litellm"`. `[SRC:cognee/api/v1/config/config.py:L472]`
- `set_embedding_model(embedding_model: str)` — Model name (e.g., `"openai/text-embedding-3-large"`, `"BAAI/bge-small-en-v1.5"`). `[SRC:cognee/api/v1/config/config.py:L484]`
- `set_embedding_dimensions(embedding_dimensions: int)` — Vector size (e.g., `3072` for text-embedding-3-large, `384` for bge-small). Coerces string → int and raises `ValueError` for non-positive values. `[SRC:cognee/api/v1/config/config.py:L496]`
- `set_embedding_endpoint(embedding_endpoint: str)` — Custom embedding API URL. `[SRC:cognee/api/v1/config/config.py:L524]`
- `set_embedding_api_key(embedding_api_key: str)` — API key for the embedding provider. `[SRC:cognee/api/v1/config/config.py:L536]`
- `set_embedding_config(config_dict: dict)` — Bulk update. Routes `embedding_dimensions` through its dedicated setter to keep the integer-coercion + positive-value validation in place, and checks `embedding_max_concurrent_requests` first: `0` means no cap, a negative value raises `ValueError`. Valid keys include: `embedding_provider`, `embedding_model`, `embedding_dimensions`, `embedding_endpoint`, `embedding_api_key`, `embedding_api_version`, `embedding_max_completion_tokens`, `embedding_batch_size`, `embedding_max_concurrent_requests`, `embedding_rate_limit_enabled`, `embedding_rate_limit_requests`, `embedding_rate_limit_interval`, `embedding_encoding_format`, `huggingface_tokenizer`. The older `embedding_max_concurrent_data_points` is translated into a request cap unless `embedding_max_concurrent_requests` is set, now or earlier. `[SRC:cognee/api/v1/config/config.py:L548]` `[SRC:cognee/api/v1/config/config.py:L558-L567]` `[SRC:cognee/api/v1/config/config.py:L579-L589]`

## Chunking configuration

These settings have no effect on `add`, `cognify` or `remember`, which never read them: pass `chunk_size=` and `chunker=` to `cognify()` or `remember()` instead. `[SRC:cognee/infrastructure/data/chunking/get_chunking_engine.py:L9-L19]`

- `set_chunk_strategy(chunk_strategy: object)` — Object controlling chunk strategy. `[SRC:cognee/api/v1/config/config.py:L592]`
- `set_chunk_engine(chunk_engine: object)` — Object controlling chunk engine. `[SRC:cognee/api/v1/config/config.py:L604]`
- `set_chunk_overlap(chunk_overlap: object)` — Overlap between chunks. `[SRC:cognee/api/v1/config/config.py:L616]`
- `set_chunk_size(chunk_size: object)` — Target chunk size. `[SRC:cognee/api/v1/config/config.py:L628]`

## Vector database configuration

- `set_vector_db_provider(vector_db_provider: str)` — Built-ins: `"lancedb"` (default, subprocess adapter), `"pgvector"`, `"turso"` (needs the `turso` extra). ChromaDB, Qdrant and `"neptune_analytics"` (moved to cognee-community; core no longer accepts the name) are not built in: they need a community adapter registered through `use_vector_adapter` (imported from `cognee.infrastructure.databases.vector`, not top-level `cognee`), otherwise engine creation raises `OSError`. The setter does not check the name, and it leaves `vector_dataset_database_handler` at `"lancedb"`, so with access control on (the default) the next `add` or `search` raises `OSError` for any other provider. `[SRC:cognee/context_global_variables.py:L138-L144]` Set both with `set_vector_db_config({"vector_db_provider": "turso", "vector_dataset_database_handler": "turso"})`, or set `VECTOR_DB_PROVIDER` before cognee is imported. `[SRC:cognee/infrastructure/databases/vector/config.py:L59-L72]` `"pgvector"` also needs `vector_db_host`, `vector_db_port`, `vector_db_username` and `vector_db_password`. `[SRC:cognee/infrastructure/databases/vector/create_vector_engine.py:L183-L190]` `[SRC:cognee/api/v1/config/config.py:L640]` `[SRC:cognee/api/v1/config/config.py:L646-L649]` `[SRC:cognee/infrastructure/databases/vector/config.py:L33]` `[SRC:cognee/infrastructure/databases/vector/create_vector_engine.py:L129-L132]` `[SRC:cognee/infrastructure/databases/vector/__init__.py:L6]` `[SRC:cognee/infrastructure/databases/vector/create_vector_engine.py:L275-L280]` `[SRC:cognee/infrastructure/databases/turso/runtime.py:L6-L17]` `[SRC:cognee/infrastructure/databases/vector/create_vector_engine.py:L291-L296]` `[SRC:cognee/tests/unit/infrastructure/databases/test_removed_neptune_providers.py:L1]`
- `set_vector_db_subprocess_enabled(vector_db_subprocess_enabled)` — Runs the LanceDB client in a dedicated worker process. Accepts a `bool` or a boolean-like string; on by default. `[SRC:cognee/api/v1/config/config.py:L655]` `[SRC:cognee/infrastructure/databases/vector/config.py:L38]` `[SRC:cognee/infrastructure/databases/vector/create_vector_engine.py:L259-L267]`
- `set_vector_db_config(config_dict: dict)` — Bulk vector DB config update. `[SRC:cognee/api/v1/config/config.py:L703]`
- `set_vector_db_key(db_key: str)` — API key for the vector DB provider. `[SRC:cognee/api/v1/config/config.py:L714]`
- `set_vector_db_url(db_url: str)` — Database URL. `[SRC:cognee/api/v1/config/config.py:L726]`

## Graph database configuration

- `set_graph_database_provider(graph_database_provider: str)` — e.g., `"ladybug"` (default; `"kuzu"` is still accepted as an alias), `"ladybug-remote"` / `"kuzu-remote"`, `"neo4j"`, `"postgres_demo"` (demo only, not production-ready; `"postgres"` is still accepted), `"turso"`, or a name registered with `use_graph_adapter`. `"neptune"` and `"neptune_analytics"` moved to cognee-community and are no longer accepted by core. The setter does not check the name: an unknown one raises `OSError` when the graph engine is created. It leaves `graph_dataset_database_handler` at `"ladybug"`, so with access control on (the default) the next `add` or `search` raises `OSError` for any provider but `"ladybug"` and `"kuzu"`. `[SRC:cognee/context_global_variables.py:L130-L136]` Pass the provider, its handler and its connection settings to `set_graph_db_config` instead, or set `GRAPH_DATABASE_PROVIDER` before cognee is imported. `[SRC:cognee/infrastructure/databases/graph/config.py:L73-L90]` Use the handler `"turso_graph"` for `"turso"`, `"postgres_graph"` for `"postgres_demo"`, and for `"neo4j"` either `"neo4j"` (needs Enterprise or AuraDB) or `"neo4j_community"` (one Docker container per dataset) `[SRC:cognee/infrastructure/databases/graph/neo4j_driver/Neo4jDatasetDatabaseHandler.py:L31-L46]`. `"ladybug-remote"` and `"kuzu-remote"` need `ENABLE_BACKEND_ACCESS_CONTROL=false`. `[SRC:cognee/infrastructure/databases/dataset_database_handler/supported_dataset_database_handlers.py:L37-L85]` The embedded Ladybug DB runs in a subprocess by default. `[SRC:cognee/api/v1/config/config.py:L298]` `[SRC:cognee/api/v1/config/config.py:L303-L308]` `[SRC:cognee/infrastructure/databases/graph/get_graph_engine.py:L385-L389]` `[SRC:cognee/infrastructure/databases/graph/config.py:L47]` `[SRC:cognee/infrastructure/databases/graph/get_graph_engine.py:L448-L461]` `[SRC:cognee/infrastructure/databases/graph/get_graph_engine.py:L505-L519]` `[SRC:cognee/tests/unit/infrastructure/databases/test_removed_neptune_providers.py:L1]`
- `set_graph_database_subprocess_enabled(graph_database_subprocess_enabled)` — Runs the embedded Ladybug (Kuzu) client in a dedicated worker process, isolating its memory and file locks; only the `ladybug`/`kuzu` provider reads it. Accepts a `bool` or a boolean-like string; on by default. `[SRC:cognee/api/v1/config/config.py:L314]` `[SRC:cognee/infrastructure/databases/graph/config.py:L62]` `[SRC:cognee/infrastructure/databases/graph/get_graph_engine.py:L448-L461]`
- `set_kuzu_num_threads(kuzu_num_threads)` — Max threads per query; `0` (default) keeps Kuzu's own default of one per CPU. Accepts `int` or a digit string, must be `>= 0`. `[SRC:cognee/api/v1/config/config.py:L334]` `[SRC:cognee/infrastructure/databases/graph/config.py:L65]`
- `set_kuzu_buffer_pool_size(kuzu_buffer_pool_size)` — Buffer pool size in bytes, `>= 1`. Default `1 << 35` (32 GB). `[SRC:cognee/api/v1/config/config.py:L348]` `[SRC:cognee/infrastructure/databases/graph/ladybug/adapter.py:L187]`
- `set_kuzu_max_db_size(kuzu_max_db_size)` — Max on-disk DB size in bytes, `>= 1`. Default `1 << 37` (128 GiB, the power of 2 nearest 100 GB, as Ladybug takes only a power of 2; the cap is address-space accounting, not an allocation); the method docstring's "4 GB" is stale. `[SRC:cognee/api/v1/config/config.py:L360]` `[SRC:cognee/api/v1/config/config.py:L364]` `[SRC:cognee/infrastructure/databases/graph/ladybug/adapter.py:L188-L190]` `[SRC:cognee/infrastructure/databases/graph/config.py:L67]`
- `set_graph_db_config(config_dict: dict) -> None` — Bulk graph DB config update. `[SRC:cognee/api/v1/config/config.py:L692]`
- `set_graph_model(graph_model: object)` — Stores a graph model class that extraction never reads: pass `graph_model=` to `cognify()` or `remember()` instead. `[SRC:cognee/api/v1/config/config.py:L286]`

## Relational and migration DB configuration

- `set_relational_db_config(config_dict: dict)` — Bulk relational DB config update. `[SRC:cognee/api/v1/config/config.py:L670]`
- `set_migration_db_config(config_dict: dict)` — Bulk migration DB config update. `[SRC:cognee/api/v1/config/config.py:L681]`

## Translation configuration

- `set_translation_provider(provider: str)` — e.g., `"llm"`, `"google"`, `"azure"`. `[SRC:cognee/api/v1/config/config.py:L740]`
- `set_translation_target_language(target_language: str)` — e.g., `"en"`, `"es"`, `"fr"`. `[SRC:cognee/api/v1/config/config.py:L752]`
- `set_translation_config(config_dict: dict)` — Bulk translation config update. `[SRC:cognee/api/v1/config/config.py:L764]`

## Recall configuration

- `set_recall_warmup_shortcircuit(recall_warmup_shortcircuit)` — On by default: a graph-only recall against datasets whose knowledge graph has never been built returns an instant `source="system"` marker (`memory_warming_up`, or `memory_empty` / `build_failed` when nothing was added or the last build failed) instead of running graph search plus an LLM call. With the chunks indexed but the graph not built, as in the middle of a normal cognify, recall does search, at chunk level unless you pin `query_type`, and appends a marker such as `memory_extracting` or `memory_extraction_failed` `[SRC:cognee/api/v1/recall/recall.py:L1169-L1199]`; data that was never cognified gives `memory_staged` `[SRC:cognee/api/v1/recall/recall.py:L235-L244]`. When the recall scope includes other sources, the cold graph lane contributes no results and its marker is appended after the lanes are merged; `only_context=True` calls skip the check and never get a marker. Accepts a `bool` or a boolean-like string. `[SRC:cognee/api/v1/config/config.py:L777]` `[SRC:cognee/modules/recall/config.py:L19]` `[SRC:cognee/api/v1/recall/recall.py:L1135-L1137]` `[SRC:cognee/api/v1/recall/recall.py:L1200-L1214]` `[SRC:cognee/api/v1/recall/recall.py:L195-L232]` `[SRC:cognee/api/v1/recall/recall.py:L284-L305]` `[SRC:cognee/api/v1/recall/recall.py:L1643]`
- `set_recall_warmup_threshold(recall_warmup_threshold)` — Minimum datapoint count considered "warm" (default `1`, must be `>= 1`). `[SRC:cognee/api/v1/config/config.py:L795]` `[SRC:cognee/modules/recall/config.py:L25]`
- `set_recall_warmup_cache_ttl(recall_warmup_cache_ttl)` — Seconds a warm verdict is cached in-process (default `60.0`, must be `>= 0`). `[SRC:cognee/api/v1/config/config.py:L809]` `[SRC:cognee/modules/recall/config.py:L31]`
- `set_recall_config(config_dict: dict)` — Bulk recall config update. `[SRC:cognee/api/v1/config/config.py:L823]`

## Models / monitoring

- `monitoring_tool(monitoring_tool: object)` — Only `"none"`, the default, works: the setter stores any value, but with another one the next LLM or embedding adapter to be loaded raises `UnsupportedObserverError`. `[SRC:cognee/modules/observability/get_observe.py:L278-L298]` `[SRC:cognee/api/v1/config/config.py:L250]`
- `set_classification_model(classification_model: object)` — Stored, but nothing in cognee uses it. `[SRC:cognee/api/v1/config/config.py:L262]`
- `set_summarization_model(summarization_model: object)` — Response model of the chunk summaries; it needs a `summary` field. Used only with `summary_method="llm"`, not with the default `"from_extraction"`. `[SRC:cognee/tasks/summarization/summarize_text.py:L51-L70]` `[SRC:cognee/api/v1/config/config.py:L274]`

## Generic setter

```python
cognee.config.set(key: str, value, persist: bool = False)
```

Maps well-known keys to specific setter methods via a dispatch table. Unknown keys that correspond to an attribute on `EmbeddingConfig` fall back through `set_embedding_config({key: value})`. Anything else raises `InvalidConfigAttributeError`.

With `persist=True` it also writes the resulting value as an env var (the field's alias, else `key.upper()`) into the `.env` this process loaded, or into `.env` in the current directory, creating it if needed. It then returns `{"path": ..., "created": ..., "env_var": ...}`. With the default `persist=False` it returns `None`. `[SRC:cognee/api/v1/config/config.py:L998-L1011]` `[SRC:cognee/api/v1/config/config.py:L102-L121]` `[SRC:cognee/api/v1/config/config.py:L72-L90]`

**Known keys in the dispatch table (30):** `llm_provider`, `llm_model`, `llm_api_key`, `llm_endpoint`, `embedding_provider`, `embedding_model`, `embedding_dimensions`, `embedding_endpoint`, `embedding_api_key`, `graph_database_provider`, `graph_database_subprocess_enabled`, `kuzu_num_threads`, `kuzu_buffer_pool_size`, `kuzu_max_db_size`, `vector_db_provider`, `vector_db_subprocess_enabled`, `vector_db_url`, `vector_db_key`, `chunk_size`, `chunk_overlap`, `chunk_strategy`, `chunk_engine`, `classification_model`, `summarization_model`, `graph_model`, `recall_warmup_shortcircuit`, `recall_warmup_threshold`, `recall_warmup_cache_ttl`, `system_root_directory`, `data_root_directory`. `[SRC:cognee/api/v1/config/config.py:L834-L865]`

Provenance: `[SRC:cognee/api/v1/config/config.py:L955]`

## Generic getters

```python
cognee.config.get(key: str, reveal_secrets: bool = False)
cognee.config.get_all(reveal_secrets: bool = False) -> dict
```

`get` reads any key `set` accepts (`_getter_mapping` mirrors the dispatch table) and falls back to `EmbeddingConfig` attributes. Anything else raises `InvalidConfigAttributeError`. `get_all` returns every mapped key plus the remaining `EmbeddingConfig` fields. `[SRC:cognee/api/v1/config/config.py:L925-L936]` `[SRC:cognee/api/v1/config/config.py:L947-L952]`

Secrets (`llm_api_key`, `embedding_api_key`, `vector_db_key`) are masked unless `reveal_secrets=True`. A value of 8 characters or fewer becomes all `*`; a longer one keeps its first 3 and last 4 characters (`abc...wxyz`). `[SRC:cognee/api/v1/config/config.py:L907]` `[SRC:cognee/api/v1/config/config.py:L93-L99]`

Provenance: `[SRC:cognee/api/v1/config/config.py:L910]` `[SRC:cognee/api/v1/config/config.py:L939]`
