# Full API Reference — oms-cognee

Progressive-disclosure detail for every `cognee/__init__.py` public export plus the pipeline and type primitives. Companion to `SKILL.md`; Tier 1 summary tables there contain name/purpose/key-params only.

## Contents

- [Core workflow functions](#core-workflow-functions)
  - [cognee.add](#cogneeadd--ingest-data-into-a-dataset)
  - [cognee.cognify](#cogneecognify--build-the-knowledge-graph)
  - [cognee.search](#cogneesearch--query-the-knowledge-graph)
  - [cognee.memify](#cogneememify--enrich-an-existing-graph)
  - [cognee.update](#cogneeupdate--replace-data-inside-a-dataset)
- [Dataset management — cognee.datasets](#dataset-management--cogneedatasets)
- [Configuration — cognee.config](#configuration--cogneeconfig)
- [Pipelines primitives](#pipelines-primitives--cogneepipelines-and-cogneemodulespipelines)
- [Data primitives — cognee.low_level](#data-primitives--cogneelow_level)
- [Observability / Tracing](#observability--tracing--cogneeenable_tracing-and-friends)
- [Visualization](#visualization--cogneevisualize_graph)
- [Memory provenance visualization and schema inventory](#memory-provenance-visualization-and-schema-inventory)
- [Pruning](#pruning--cogneeprune)
- [Sessions](#sessions--cogneesession)
- [Conflicts](#conflicts--cogneelist_conflicts-and-cogneeresolve_conflict)
- [Migrations](#migrations--cogneerun_migrations)
- [Agents — cognee.agents](#agents--cogneeagents)
- [Memory export, push, validation and reports](#memory-export-push-validation-and-reports)
- [Tool connections — cognee.tools](#tool-connections--cogneetools)
- [Version — cognee.get_cognee_version](#version--cogneeget_cognee_version)
- [Full Type Definitions](#full-type-definitions)
  - [cognee.exceptions](#cogneeexceptions--error-hierarchy)
  - [Task](#cogneepipelinestask--detailed)
  - [PipelineRunInfo](#pipelineruninfo--pipeline-status)
  - [Memory entry types](#memory-entry-types--cogneememoryentry)
  - [Session lifecycle models](#session-lifecycle-models--cogneesessionrecord-and-cogneesessionmodelusage)
- [Full Integration Patterns](#full-integration-patterns)

## Core workflow functions

#### `cognee.add(...)` — ingest data into a dataset

```python
async def add(
    data: str | list[str] | UploadFile | list[UploadFile] | DataItem | list[DataItem] | Any,
    dataset_name: str = DEFAULT_DATASET_NAME,  # "main_dataset"
    user: User = None,
    node_set: list[str] | None = None,
    vector_db_config: dict | None = None,
    graph_db_config: dict | None = None,
    dataset_id: UUID | None = None,
    preferred_loaders: dict[str, dict[str, Any]]
    | list[str | dict[str, dict[str, Any]]]
    | None = None,
    dlt_config: dict | None = None,
    incremental_loading: bool = True,
    data_per_batch: int | None = 20,
    importance_weight: float | None = 0.5,
    run_in_background: bool = False,
    llm_config: LLMConfig | None = None,
    embedding_config: EmbeddingConfig | None = None,
    data_cache: bool = True,
    skip_connection_test: bool = False,
    codegraph_config: CodeGraphConfig | None = None,
    branch: str | None = None,
    reserved_run: ReservedPipelineRun | None = None,
    **kwargs,
)  # no return annotation; returns the dataset's PipelineRunInfo
```

**Accepted `data` forms:** raw text strings (any string that is not a path, URL or connection string), absolute file paths, `file://` URLs, `s3://` paths and folders (subfolders included), FastAPI `UploadFile` objects (what `POST /api/v1/add` hands in), web URLs, code repository URLs, database connection strings, lists of any of the above, or DLT `DataItem` objects. Plain open file objects (`open(path, "rb")`, `BytesIO`) are not accepted: pass the file's path instead. API requests refuse local paths unless `ACCEPT_LOCAL_FILE_PATH=true`; the SDK and CLI accept them by default. `[SRC:cognee/api/v1/add/add.py:L94-L96]` · `[SRC:cognee/api/v1/add/add.py:L126-L138]` · `[SRC:cognee/api/v1/add/add.py:L164]` A web page is fetched through Tavily when `TAVILY_API_KEY` is set, else Keenable when `KEENABLE_API_KEY` is set, else the built-in crawler. `[SRC:cognee/api/v1/add/add.py:L139-L143]` A GitHub/GitLab repository URL (or any URL ending in `.git`) is shallow-cloned and ingested as one code-repo item that cognify runs through the enola code graph pipeline, plus the repo's documents; this requires `git` on PATH, and `ALLOW_HTTP_REQUESTS=true` on the server for API calls. `[SRC:cognee/api/v1/add/add.py:L144-L150]` A database connection string (`postgresql://...`, `mysql://...`, `sqlite:///path/to/file.db`, ...) is read through dlt, with `dlt_config["query"]` as an optional single-table filter; the SDK, CLI and MCP server ingest a database by default, the API server refuses it unless `ALLOW_DATABASE_INGESTION=true`. `[SRC:cognee/api/v1/add/add.py:L151-L163]` Supported file formats: `.txt`, `.md`, CSV (read through dlt as table rows), `.pdf`, `.png/.jpg/.jpeg` (described by the configured LLM's vision model), `.mp3/.wav` (transcribed by the configured LLM provider), code files (`.py/.js/.ts/...`, stored as code, so cognify builds a code graph from them without an LLM), Office docs (`.docx/.pptx`, with the `docs` or `docling` extra). `[SRC:cognee/api/v1/add/add.py:L166-L174]`

**add() never updates a document:** a file already in the dataset (same path, or same filename for an upload) with different content raises `DocumentUpdateRequiredError`; replace it with `cognee.update(data_id=..., data=..., dataset_id=...)`. Re-adding identical content is a no-op. `[SRC:cognee/api/v1/add/add.py:L120-L124]`

**Parameter notes (20 params plus `**kwargs`):**

- `preferred_loaders` — loader names to try first, each optionally with its options: a dict `{"dlt_csv_loader": {...}}` or a list `["csv_loader"]` / `[{"dlt_csv_loader": {...}}]` (strings and dicts may be mixed; a loader named twice keeps its last options). `[SRC:cognee/api/v1/add/add.py:L214-L219]`
- `dlt_config` — options for dlt sources only (connection strings, dlt resources, CSV files): `primary_key`, `write_disposition`, `query`, `max_rows_per_table`, `column_value_columns`, `temporal_columns`. The same options are still accepted as bare keyword arguments; giving one both ways raises. `[SRC:cognee/api/v1/add/add.py:L220-L225]`
- `importance_weight` — 0 to 1 (default 0.5), stored on each document and carried to its chunks; the hybrid retriever scales a chunk's ranking score by a factor from 0.75 (weight 0) to 1.25 (weight 1). `[SRC:cognee/api/v1/add/add.py:L248-L251]`
- `run_in_background=True` starts ingestion and returns immediately; DLT orphan cleanup is skipped. `[SRC:cognee/api/v1/add/add.py:L226-L229]`
- `codegraph_config` — a `CodeGraphConfig` for code repositories: `repo_credentials` (a token to clone private GitHub/GitLab repository URLs), `include_documents` (default True; False indexes the code graph only) and `treat_as_repository` (default False; every item in `data` is a repository spec). `repo_credentials` or `include_documents=False` requires `data` to hold a repository, which is then cloned before add() returns. `[SRC:cognee/api/v1/add/add.py:L230-L247]`
- `branch` — the branch to clone for the repository URL(s) in `data` instead of the remote's default; a missing branch raises `CodeRepositoryError`. `[SRC:cognee/api/v1/add/add.py:L255-L260]`
- `reserved_run` — an add run recorded as started earlier (`reserve_pipeline_run`), which this call continues under the same run id and ownership lock; `remember()` reserves it. `[SRC:cognee/api/v1/add/add.py:L261-L266]`

**Env:** an LLM key is needed only for images, audio and video, whose loaders raise when none is configured; otherwise add() makes no LLM call and validates only the embedding side of the provider config `[SRC:cognee/api/v1/add/add.py:L106-L111]` · `[SRC:cognee/api/v1/add/add.py:L448]`; with no key, cognify's default `GRAPH_EXTRACTOR=auto` extracts with the local GLiNER demo model and embeds with the local fastembed model `[SRC:cognee/api/v1/cognify/cognify.py:L731-L733]`. The GLiNER runtime installs itself on first use unless `GLINER_AUTO_INSTALL=false` `[SRC:cognee/modules/cognify/config.py:L58-L63]`. Cognee uses the default user `default_user@example.com` when `user` is None (auto-created on first use) `[SRC:cognee/api/v1/add/add.py:L203]`. See `references/core-workflow.md` for full env-var list.

**Returns:** the single dataset's `PipelineRunInfo` (the executor's `{dataset_id: info}` map is unwrapped) `[SRC:cognee/api/v1/add/add.py:L593-L594]`; its `data_ids` holds the id of every data item the call stored or found already present (None with `run_in_background=True`). `[SRC:cognee/api/v1/add/add.py:L273-L279]` While connected through `serve()`, add() sends only `data`, `dataset_name` and the code-graph options and returns a `SimpleNamespace` of the remote response; `branch` or `reserved_run` raise `ValueError` there. Everything else is dropped without a warning: `node_set` tags are lost, and an add by `dataset_id` alone goes to the remote `main_dataset`. Remote `remember()` sends `dataset_id`, but for plain data drops `node_set`, `chunker`, `importance_weight` and `preferred_loaders`, among others. `[SRC:cognee/api/v1/serve/cloud_client.py:L198-L230]` `[SRC:cognee/api/v1/add/add.py:L369-L390]`

Provenance: `[AST:cognee/api/v1/add/add.py:L51]`

#### `cognee.cognify(...)` — build the knowledge graph

```python
async def cognify(
    datasets: str | list[str] | list[UUID] | None = None,
    user: User = None,
    graph_model: type[BaseModel] | dict[str, Any] | None = KnowledgeGraph,
    chunker=None,
    chunk_size: int | None = None,
    chunks_per_batch: int | None = None,
    config: Config = None,
    vector_db_config: dict | None = None,
    graph_db_config: dict | None = None,
    run_in_background: bool = False,
    incremental_loading: bool = True,
    custom_prompt: str | None = None,
    data_per_batch: int = 20,
    llm_config: LLMConfig | None = None,
    embedding_config: EmbeddingConfig | None = None,
    data_cache: bool = True,
    dry_run: bool = False,
    raise_on_error: bool = True,
    chunk_attachment: Literal["direct", "all"] | None = None,
    extractor: Literal["llm", "gliner_demo", "gliner"] | None = None,
    ontology_file_path: str | None = None,
    codegraph_config: CodeGraphConfig | None = None,
    summary_method: Literal["llm", "from_extraction"] | None = None,
    early_chunk_indexing: bool | None = None,
    data_item_executor: DataItemExecutor | None = None,
    data: list[Data | UUID] | None = None,
    reserved_run: ReservedPipelineRun | None = None,
    **kwargs,
)  # no return annotation; dict, or DryRunEstimate with dry_run=True
```

**Pipeline:** two pipeline runs per dataset, in order, so the data is searchable before its entities are extracted: `indexing_pipeline` (document classification → text chunking → chunk indexing, no LLM call; `CHUNKS`, `CHUNKS_LEXICAL`, `RAG_COMPLETION` and `HYBRID_COMPLETION` answer after it), then `cognify_pipeline` (entity extraction → relationship detection → graph construction with embeddings → content summarization). `early_chunk_indexing=False` leaves out the first run. `[SRC:cognee/api/v1/cognify/cognify.py:L472-L486]` Each data item is routed to the task list its kind needs (text documents, DLT sources, code files and repositories). `[SRC:cognee/api/v1/cognify/cognify.py:L451-L453]` Supports a custom `graph_model` (a Pydantic class, or the same model as a JSON schema dict) for domain schemas and `custom_prompt` for extraction guidance. `[SRC:cognee/api/v1/cognify/cognify.py:L508-L513]`

**Removed parameters:** `temporal_cognify` is deprecated and ignored: passing it emits a `DeprecationWarning` and runs the default pipeline (it will be removed in the next release); cognify() now extracts dates as Timestamp nodes by default, and `SearchType.TEMPORAL` reranks by them. `[SRC:cognee/api/v1/cognify/cognify.py:L72-L81]` · `[SRC:cognee/api/v1/cognify/cognify.py:L84-L97]` `functional_relationships` raises `TypeError`: improve() reviews conflicts by default. `[SRC:cognee/api/v1/cognify/cognify.py:L743-L748]`

**Parameter notes (27 params plus `**kwargs`):**

- `extractor` — `"llm"`, `"gliner_demo"` (`"gliner"` is an alias `[SRC:cognee/modules/cognify/config.py:L137]`) or None, which resolves to the `GRAPH_EXTRACTOR` setting (`"auto"`: `llm` with a usable LLM key, `gliner_demo` without) `[SRC:cognee/api/v1/cognify/cognify.py:L574-L585]`. `gliner_demo` raises with a custom `graph_model`, with extra `**kwargs` or with `dry_run=True`, and ignores `custom_prompt` with a warning. `[SRC:cognee/api/v1/cognify/cognify.py:L214-L230]` · `[SRC:cognee/api/v1/cognify/cognify.py:L782-L786]` While connected to a remote instance, any explicit `extractor` (including `"llm"`) raises. `[SRC:cognee/api/v1/cognify/cognify.py:L826-L832]`
- `chunk_attachment` — `"direct"` (same as None) or `"all"` (link each chunk to every stored node reachable from its extracted root). Requires a custom DataPoint `graph_model`; raises while connected to a remote instance. `[SRC:cognee/api/v1/cognify/cognify.py:L788-L799]` · `[SRC:cognee/api/v1/cognify/cognify.py:L816-L820]`
- `chunker` — None uses the chunker `DEFAULT_CHUNKER` names (`TextChunker` when unset). `[SRC:cognee/api/v1/cognify/cognify.py:L514-L518]`
- `summary_method` — `"llm"` (one LLM call per chunk) or `"from_extraction"` (joins the chunk's extracted types and relation texts, no LLM call); None resolves to the `SUMMARY_METHOD` setting (`"from_extraction"` by default). `[SRC:cognee/api/v1/cognify/cognify.py:L602-L607]`
- `early_chunk_indexing` — whether to run the `indexing_pipeline` first; None resolves to the `EARLY_CHUNK_INDEXING` setting (on by default). `[SRC:cognee/api/v1/cognify/cognify.py:L608-L616]`
- `codegraph_config` — a `CodeGraphConfig` for the code files and repositories the run builds: `batch_size` (nodes per snapshot batch and graph write, default 2000) and `index_vectors` (default False; True embeds the new or changed code facts so completion search types can reach the code). The keys add() reads are accepted and ignored. `[SRC:cognee/api/v1/cognify/cognify.py:L586-L601]`
- `data` — Data rows of one dataset, or their ids, to process instead of every row; pass that dataset alone in `datasets`. An empty list or an id that names no row raises. `[SRC:cognee/api/v1/cognify/cognify.py:L624-L629]` · `[SRC:cognee/api/v1/cognify/cognify.py:L762-L770]`
- `data_item_executor` — an executor that may run this call's data items in other processes (see `cognee.modules.pipelines.execution`), for this call only. `[SRC:cognee/api/v1/cognify/cognify.py:L617-L623]`
- `reserved_run` — a cognify run recorded as started earlier (`reserve_pipeline_run`), which the dataset's run continues; `remember()` reserves it. `[SRC:cognee/api/v1/cognify/cognify.py:L641-L647]`
- `dry_run` — return a stage-level estimate of LLM token usage and rough cost without LLM calls or graph writes; it raises with `data` or `reserved_run`. `[SRC:cognee/api/v1/cognify/cognify.py:L556-L558]` · `[SRC:cognee/api/v1/cognify/cognify.py:L769-L773]`
- `raise_on_error` — see Returns.
- `ontology_file_path` — a path, or comma-separated paths, to the ontology used for extraction schema planning and graph integration. `[SRC:cognee/api/v1/cognify/cognify.py:L519-L520]`
- `llm_config`, `embedding_config`, `data_cache` — forwarded to `run_pipeline`. `[SRC:cognee/api/v1/cognify/cognify.py:L1152-L1154]`
- `**kwargs` — forwarded to the extraction step of the `llm` extractor. `[SRC:cognee/api/v1/cognify/cognify.py:L648-L649]`
- While connected to a remote instance, `data`, `reserved_run`, `chunk_attachment`, `dry_run`, an explicit `extractor`, `summary_method`, `early_chunk_indexing`, `ontology_file_path` and `data_item_executor` each raise `ValueError`. `[SRC:cognee/api/v1/cognify/cognify.py:L804-L858]`

**Returns:** in blocking mode, a dict mapping `dataset_id →` the cognify run's final `PipelineRunInfo` `[SRC:cognee/modules/pipelines/layers/pipeline_execution_mode.py:L30-L69]`, whose `data_ingestion_info` has one entry per data item the run covered and `data_ids` their ids `[SRC:cognee/api/v1/cognify/cognify.py:L653-L663]`. An errored run raises `CognifyFailedError` by default (`raise_on_error=True`), and run-level exceptions are wrapped in it, except errors that are already `CogneeApiError` subclasses; pass `raise_on_error=False` to get the dict containing the `PipelineRunErrored` back (a run-level exception is then re-raised unwrapped, and by default so is [a failing data item's error](core-workflow.md#cogneecognify)). `[SRC:cognee/api/v1/cognify/cognify.py:L1188-L1199]` A failed step after a completed run (document structure pass, vector store compaction) raises `AfterRunHookError`, or with `raise_on_error=False` is reported as `after_run_error` on that run. `[SRC:cognee/api/v1/cognify/cognify.py:L664-L666]` · `[SRC:cognee/api/v1/cognify/cognify.py:L1166-L1175]` In background mode, a dict mapping `dataset_id → initial PipelineRunInfo` — use `pipeline_run_id` to track status `[SRC:cognee/modules/pipelines/layers/pipeline_execution_mode.py:L92]` · `[SRC:cognee/modules/pipelines/layers/pipeline_execution_mode.py:L153]`. With `dry_run=True`, a `DryRunEstimate` `[SRC:cognee/api/v1/cognify/cognify.py:L897]` · `[SRC:cognee/modules/cognify/estimator.py:L106-L116]`.

Provenance: `[AST:cognee/api/v1/cognify/cognify.py:L414]`

#### `cognee.search(...)` — query the knowledge graph

```python
async def search(
    query_text: str,
    query_type: SearchType = SearchType.HYBRID_COMPLETION,
    user: User | None = None,
    datasets: list[str] | str | None = None,
    dataset_ids: list[UUID] | UUID | None = None,
    system_prompt_path: str = "answer_simple_question.txt",
    system_prompt: str | None = None,
    top_k: int = 15,
    node_type: type | None = NodeSet,
    node_name: list[str] | None = None,
    node_name_filter_operator: str = "OR",
    only_context: bool = False,
    session_id: str | None = None,
    wide_search_top_k: int | None = None,
    triplet_distance_penalty: float | None = None,
    feedback_influence: float = get_base_config().default_feedback_influence,
    verbose: bool = False,
    retriever_specific_config: dict | None = None,
    neighborhood_depth: int | None = None,
    neighborhood_seed_top_k: int | None = None,
    skills: list[str | Skill] | None = None,
    tools: list[str] | None = None,
    max_iter: int | None = None,
    include_references: bool = False,
    llm_config: LLMConfig | None = None,
    embedding_config: EmbeddingConfig | None = None,
    code_query: dict[str, Any] | None = None,
    max_routed_datasets: int | None = None,
) -> list[SearchResult]
```

**Key behaviors:**

- **`query_type`** defaults to `SearchType.HYBRID_COMPLETION` `[SRC:cognee/api/v1/search/search.py:L47]` · `[SRC:cognee/modules/search/types/SearchType.py:L88]`. Hybrid defers to `GRAPH_COMPLETION` (logged as a warning `[SRC:cognee/modules/search/methods/get_retriever_output.py:L60-L67]`) for a custom `node_type` (neither `NodeSet` nor None), a set `neighborhood_depth`, `feedback_influence > 0`, or a dataset with neither a document-chunk nor a DLT-row vector collection `[SRC:cognee/modules/search/methods/hybrid_deferral.py:L28-L76]`; `HYBRID_COMPLETION_DECOMPOSITION` raises `QueryValidationError` instead of deferring. `[SRC:cognee/modules/search/methods/get_retriever_output.py:L50-L59]` `node_name` with `node_type=None` raises `QueryValidationError` on every type. `[SRC:cognee/api/v1/search/search.py:L118-L120]` Results do not name the type that ran, so pin `query_type` when the result shape matters. `[SRC:cognee/api/v1/search/search.py:L57-L59]`
- **`top_k`** defaults to 15, the maximum retrieved objects per dataset. `[SRC:cognee/api/v1/search/search.py:L210-L211]` `HYBRID_COMPLETION` feeds it to each lane (chunks, entities, facts) that `retriever_specific_config` does not size with `chunks_top_k`, `entities_top_k` or `facts_top_k`. `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L119-L123]` · `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L140]` A `top_k <= 0` raises `QueryValidationError`. `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L100-L102]`
- **`wide_search_top_k`** and **`triplet_distance_penalty`** default to None; the graph retrievers apply 100 and 6.5 internally `[SRC:cognee/modules/retrieval/graph_completion_retriever.py:L95-L96]`. Any explicit value with `HYBRID_COMPLETION` raises `CogneeValidationError(name="InvalidHybridSearchConfig")`, so set `query_type=SearchType.GRAPH_COMPLETION` when you use them. `[SRC:cognee/modules/search/methods/hybrid_deferral.py:L20-L25]`
- **`feedback_influence`** defaults to `get_base_config().default_feedback_influence`, read once at import time from env `DEFAULT_FEEDBACK_INFLUENCE` (default `"0.0"`) `[SRC:cognee/base_config.py:L40]`. Any value `> 0` makes `HYBRID_COMPLETION` defer to `GRAPH_COMPLETION`.
- **`node_name_filter_operator`** must be `"OR"` or `"AND"` (case-insensitive) — anything else raises `CogneeValidationError`. `[SRC:cognee/api/v1/search/search.py:L446-L452]`
- **`neighborhood_depth`** and **`neighborhood_seed_top_k`** must each be a positive integer when set (non-None) — anything else raises `CogneeValidationError` (`InvalidNeighborhoodDepth` / `InvalidNeighborhoodSeedTopK`). `[SRC:cognee/api/v1/search/search.py:L353-L366]`
- **`skills`** / **`tools`** (agentic retriever skill names and tool whitelist) require `query_type=SearchType.AGENTIC_COMPLETION`, otherwise `InvalidAgenticSearchConfig` `[SRC:cognee/api/v1/search/search.py:L438-L444]`. **`max_iter`** caps agentic tool-call iterations (default 6 in the retriever) and must be a positive integer (`InvalidMaxIter`). `[SRC:cognee/api/v1/search/search.py:L367-L371]` · `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L427]` `AGENTIC_COMPLETION` and `SKILLS` need exactly one explicit dataset (`InvalidAgenticDatasetScope` / `InvalidSkillsDatasetScope`). `[SRC:cognee/api/v1/search/search.py:L494-L507]`
- **`code_query`** carries the structured deterministic operation for `SearchType.CODE`; with any other type it raises `InvalidCodeSearchConfig`. `[SRC:cognee/api/v1/search/search.py:L374-L378]`
- **`include_references`** attaches structured `EvidenceReference` objects (edge evidence, source chunks) to completions that support them; **`llm_config`** / **`embedding_config`** are per-call provider overrides applied inside each dataset context. `[SRC:cognee/modules/search/methods/search.py:L140-L143]`
- **`only_context=True`** skips the final answer and returns the user prompt that the LLM would have received when the retriever built one, and the bare retrieved context otherwise (None for `CYPHER` and `NATURAL_LANGUAGE`). Nine types still call the LLM, to retrieve or to pick the type: `GRAPH_SUMMARY_COMPLETION`, `GRAPH_COMPLETION_COT`, `GRAPH_COMPLETION_CONTEXT_EXTENSION`, `GRAPH_COMPLETION_DECOMPOSITION`, `HYBRID_COMPLETION_DECOMPOSITION`, `TEMPORAL`, `NATURAL_LANGUAGE`, `BROAD` and `FEELING_LUCKY`. `[SRC:cognee/modules/retrieval/session_aware_completion.py:L451-L452]` · `[SRC:cognee/modules/search/models/SearchResultPayload.py:L141-L142]`
- **`session_id`** wires the search into a conversation session: its history feeds LLM answers and it receives the Q&A entry; `None` or a blank value uses the default session. `[SRC:cognee/api/v1/search/search.py:L237-L240]` It is passed to most retrievers, including `HYBRID_COMPLETION`, `RAG_COMPLETION`, `GRAPH_COMPLETION`, the `GRAPH_COMPLETION_*` variants, `TEMPORAL`, `SUMMARIES`, `BROAD`, `SKILLS`, `CYPHER`, `NATURAL_LANGUAGE` and `AGENTIC_COMPLETION`. `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L129]` · `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L149-L401]` · `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L443]`
- **`ENABLE_BACKEND_ACCESS_CONTROL` env var** changes the result shape. Unset or `"true"` turns access control on once the graph and vector dataset-database handlers are confirmed to support per-dataset databases, which the default ladybug + lancedb pair does; an unsupported backend raises `OSError` instead of silently sharing databases, and any other value turns it off. `[SRC:cognee/context_global_variables.py:L149-L170]` · `[SRC:cognee/infrastructure/databases/dataset_database_handler/supported_dataset_database_handlers.py:L50]` · `[SRC:cognee/infrastructure/databases/dataset_database_handler/supported_dataset_database_handlers.py:L73-L76]` Results are then wrapped per dataset with `dataset_id`, `dataset_name`, `dataset_tenant_id` and `search_result` fields `[SRC:cognee/modules/search/methods/search.py:L858-L865]`. A plain list (unwrapped) needs an explicit `ENABLE_BACKEND_ACCESS_CONTROL=false`.
- **Dataset routing:** with access control on, a query that names no dataset, with more than one readable, is routed to the readable datasets most likely to hold the answer and widened to the rest when those retrieve nothing (never for `CODE`). `[SRC:cognee/api/v1/search/search.py:L86-L90]` **`max_routed_datasets`** sets how many for one call (a positive integer; None uses `DATASET_ROUTING_TOP_K`, default 3); combining it with `datasets`/`dataset_ids` raises `CogneeValidationError`. `[SRC:cognee/api/v1/search/search.py:L306-L309]` · `[SRC:cognee/api/v1/search/search.py:L327-L329]` · `[SRC:cognee/api/v1/search/search.py:L373]`
- **`CHUNKS` result shape:** list of dicts holding each found chunk's payload (`id`, `text`, `chunk_index`, `document_id`, `document_name`, ...; no `chunk_size` or `cut_type`) and `score` (the raw backend distance, lower is a better match). `[SRC:cognee/modules/retrieval/chunks_retriever.py:L83-L92]` · `[SRC:cognee/infrastructure/databases/vector/lancedb/LanceDBAdapter.py:L2097-L2119]` `CHUNKS` honors `node_name` and `node_name_filter_operator`, and with a `node_type` other than `NodeSet` scores the chunks in the named nodes' graph projection. `[SRC:cognee/modules/retrieval/chunks_retriever.py:L139-L158]` **`SUMMARIES` result shape:** list of dicts with `id`, `text` and `score` (raw backend distance). `[SRC:cognee/modules/retrieval/summaries_retriever.py:L117-L125]`
- Setting `verbose=True` returns `{text_result, context_result, objects_result, user_prompt_result, system_prompt_result, evidence}` per dataset; the two prompt keys are None unless an `only_context` call built them. Under access control, a per-dataset entry gains an `error` key when that dataset could not be searched. `[SRC:cognee/modules/search/methods/search.py:L869-L885]` · `[SRC:cognee/modules/search/methods/search.py:L894-L903]`

Provenance: `[AST:cognee/api/v1/search/search.py:L45]`

#### `cognee.memify(...)` — enrich an existing graph

```python
async def memify(
    extraction_tasks: Sequence[Task | str] | None = None,
    enrichment_tasks: Sequence[Task | str] | None = None,
    data: Any | None = None,
    dataset: str | UUID = DEFAULT_DATASET_NAME,  # "main_dataset"
    user: User = None,
    node_type: type | None = NodeSet,
    node_name: list[str] | None = None,
    vector_db_config: dict | None = None,
    graph_db_config: dict | None = None,
    run_in_background: bool = False,
)  # no return annotation
```

**Deprecated:** every call emits a `FutureWarning`, and `cognee.memify()` will be removed in the next release. Use `cognee.improve()` to enrich a dataset, or `cognee.run_custom_pipeline()` to run your own tasks. `[AST:cognee/api/v1/memify/memify.py:L149]` · `[SRC:cognee/api/v1/memify/memify.py:L24-L30]` · `[SRC:cognee/api/v1/memify/memify.py:L171]` The old import path `cognee.modules.memify.memify` forwards to the same deprecated function with the same warning. `[AST:cognee/modules/memify/memify.py:L20-L35]`

Runs the given extraction tasks, then the enrichment tasks, over the dataset. A call without tasks runs nothing and returns `{}` with a logged warning: the default tasks built triplet embeddings, which were removed. It still runs setup, the migration gate and dataset resolution first, so even then an unknown or unauthorized `UUID` raises `PermissionDeniedError`, and an unknown name, also a UUID given as a string, creates an empty dataset. `[SRC:cognee/modules/data/methods/load_or_create_datasets.py:L29-L35]` `[SRC:cognee/api/v1/memify/memify.py:L214-L228]` Without `data`, the dataset's graph, filtered by `node_type` + `node_name`, is passed to the first task as one data item. `[SRC:cognee/api/v1/memify/memify.py:L230-L238]`

**Task names:** string entries in `extraction_tasks` and `enrichment_tasks` resolve through a registry of 14 named tasks: `extract_subgraph`, `extract_subgraph_chunks`, `extract_user_sessions`, `cognify_session`, `extract_agent_trace_feedbacks`, `cognify_agent_trace_feedback`, `apply_feedback_weights`, `detect_entity_duplicates`, `merge_entity_duplicates`, `index_data_points`, `extract_code_docs`, `cognify_code_doc_chunks`, `add_data_points`, `add_code_doc_edges`. The removed `get_triplet_datapoints`, an unknown name, or an entry that is neither a `Task` nor a string raises `CogneeValidationError`. `[SRC:cognee/api/v1/memify/memify.py:L72-L103]` · `[SRC:cognee/api/v1/memify/memify.py:L106-L146]` · `[SRC:cognee/api/v1/memify/memify.py:L203-L204]`

#### `cognee.update(...)` — replace data inside a dataset

```python
async def update(
    data_id: UUID,
    data: str | list[str] | UploadFile | list[UploadFile],
    dataset_id: UUID,
    user: User = None,
    node_set: list[str] | None = None,
    vector_db_config: dict | None = None,
    graph_db_config: dict | None = None,
    preferred_loaders: dict[str, dict[str, Any]] | None = None,
    incremental_loading: bool = True,
    data_cache: bool = True,
    chunk_level_diff: bool = True,
    graph_model: type[BaseModel] = KnowledgeGraph,
    custom_prompt: str | None = None,
    chunker: type[Chunker] | None = None,
    policy: ChunkPolicy = DEFAULT_CHUNK_POLICY,
    extractor: Literal["llm", "gliner_demo", "gliner"] | None = None,
) -> dict
```

Requires both `data_id` and `dataset_id`, and replaces exactly one document: a list that does not hold exactly one item raises `IngestionError` `[SRC:cognee/api/v1/update/update.py:L255-L260]`. Write permission on `dataset_id` is checked before the id is looked up `[SRC:cognee/api/v1/update/update.py:L267-L270]`. `data_id` is then resolved (exact, or the recorded pre-fork legacy id) and an id that matches nothing raises `UpdateTargetNotFoundError` — update() never creates documents `[SRC:cognee/api/v1/update/update.py:L279-L283]`. `chunk_level_diff` defaults to `True`, and with that default it diffs the new content against the stored text and replaces only the chunks the edit touched `[SRC:cognee/api/v1/update/update.py:L320]`. Otherwise, or when the chunk-level preconditions fail (first ingestion, non-text content, an unverified graph adapter, a code file or a DLT source manifest), it runs a full rebuild — `forget(memory_only=True)`, a re-add pinned to the same row, then `cognify` with the chunk token budget the stored chunks record — and the document keeps its `data_id` on every path `[SRC:cognee/api/v1/update/update.py:L155-L162]` · `[SRC:cognee/api/v1/update/update.py:L361-L430]`. A `node_set` (`[]` included), a `DataItem` that sets `label`, `external_metadata` or `node_set`, a non-default `graph_model` or `custom_prompt`, or a per-call `vector_db_config`/`graph_db_config` also forces the full rebuild `[SRC:cognee/api/v1/update/update.py:L470-L494]`. `chunker` (None resolves as in `cognify()`) and `extractor` (resolved as in `cognify()`) apply to both paths; `policy` applies to the chunk-level path only. `[SRC:cognee/api/v1/update/update.py:L163-L182]` While connected through `serve()`, the call is proxied to `PATCH /api/v1/update` with only `data`, `data_id`, `dataset_id`, `node_set` and `chunk_level_diff`, and a logged warning names the other non-default arguments except `user`, `incremental_loading` and `data_cache`. `[SRC:cognee/api/v1/update/update.py:L208-L238]`

**Returns:** one `UpdateResult` dict with `status` (`"incremental"`, `"unchanged"`, `"full_rebuild"` or `"failed"`), the chunk counters (None on a rebuild), `data_id`, `dataset_id`, `duration_seconds`, `pipeline_run_id`, `fallback` and `error`. A failed rebuild cognify [raises by default](core-workflow.md#cogneeupdate); a failed step after its completed run is reported in the result (`after_run_error`). `[SRC:cognee/api/v1/update/update.py:L184-L202]` · `[SRC:cognee/api/v1/update/update.py:L426-L445]` · `[AST:cognee/api/v1/update/update.py:L42]`

### Dataset management — `cognee.datasets`

Namespace class with static async methods. Use this instead of the deprecated top-level `cognee.delete`.

| Method | Signature | Purpose |
|---|---|---|
| `list_datasets` | `(user=None)` | Return all datasets the user can read in their current tenant |
| `discover_datasets` | `(directory_path)` (sync) | Scan a directory and return candidate dataset names; nothing is stored |
| `list_data` | `(dataset_id, user=None)` | Return all data items in a dataset, newest first |
| `sparql` | `(dataset_id, query, *, base_iri=None, limit=1000, user=None) -> dict` | Read-only SPARQL over one dataset's graph: `{variables, rows, row_count, truncated}` for SELECT, `{boolean}` for ASK, `{turtle}` for CONSTRUCT/DESCRIBE; update forms raise `SparqlUpdateNotAllowedError` |
| `find_data` | `(dataset_id, *, content=None, content_hash=None, user=None) -> list[Data]` | The caller's own data items with that content; pass exactly one of `content` (the literal text or bytes added) or `content_hash` |
| `has_data` | `(dataset_id, user=None) -> bool` | Check whether a dataset has any data |
| `lessons` | `(dataset_id, project_node_sets, *, query=None, checkout=None, git_branch=None, include_failed=False, projects="all", only_unstamped_from_other_projects=False, file=None, max_distance=None, limit=None, user=None) -> dict` | The coding lessons (stored by `DISTILLATION_MODE=coding` distillation) and open to-do items of one project of a dataset |
| `increase_lesson_use` | `(dataset_id, lesson_ids, user=None) -> dict` | Add one use to each named lesson; returns `{"increased": [...], "unknown": [...]}` |
| `get_status` | `(dataset_ids, pipeline_names=None) -> dict` | Pipeline status per dataset: the flat cognify status by default (or for one pipeline name), a nested `{dataset_id: {pipeline: status}}` map for several; `code_graph_pipeline` is a deprecated alias of `cognify_pipeline` |
| `get_progress` | `(dataset_ids, pipeline_names=None) -> dict` | Same flat-or-nested shapes as `get_status`, each value `{status, progress}` |
| `get_memory_status` | `(dataset_ids) -> dict` | One `MemoryStatus` per dataset (`state`, `search_level`, `searchable`, `graph_ready`, `message`, ...), folding its latest indexing and cognify runs; `empty` when nothing ran |
| `empty_dataset` | `(dataset_id, user=None)` | Deletes every user's search history on the dataset, its graph elements, its attributed session memory and the dataset record with its data rows — the dataset is not preserved |
| `delete_data` | `(dataset_id, data_id, user=None, mode="soft", delete_dataset_if_empty=False) -> dict` | Remove one item and return a receipt (`status` `"success"` or `"not_found"`, node/edge counts). If the item's edge evidence cannot be deleted, it raises before the graph and the data row are touched; repeat the call `[SRC:cognee/api/v1/datasets/datasets.py:L825-L831]`. Leave `mode` out: it is ignored, so `"hard"` deletes the same as `"soft"` `[SRC:cognee/api/v1/datasets/datasets.py:L849]`, and cognee's own comment calls `"hard"` dangerous `[SRC:cognee/api/v1/datasets/datasets.py:L703]` |
| `delete_all` | `(user=None)` | Runs `empty_dataset` on every dataset the user may delete |

Provenance: `[AST:cognee/api/v1/datasets/datasets.py:L272]` · `[SRC:cognee/api/v1/datasets/datasets.py:L55-L71]` · `[SRC:cognee/api/v1/datasets/datasets.py:L74-L118]` · `[SRC:cognee/api/v1/datasets/datasets.py:L366-L409]` · `[SRC:cognee/api/v1/datasets/datasets.py:L411-L486]` · `[SRC:cognee/api/v1/datasets/datasets.py:L501-L573]` · `[SRC:cognee/api/v1/datasets/datasets.py:L617-L629]` · `[SRC:cognee/api/v1/datasets/datasets.py:L631-L696]` · `[SRC:cognee/api/v1/datasets/datasets.py:L698-L746]` · `[SRC:cognee/api/v1/datasets/datasets.py:L899-L908]`

### Configuration — `cognee.config`

Namespace class with 45 static methods that mutate global Cognee runtime state. Call before `add`/`cognify`:

```python
cognee.config.set_llm_provider("openai")        # or "anthropic", "gemini", "ollama", "mistral", "bedrock"
cognee.config.set_llm_model("gpt-4o-mini")
cognee.config.set_llm_api_key("sk-...")
cognee.config.set_embedding_provider("fastembed")
cognee.config.set_embedding_model("BAAI/bge-small-en-v1.5")
cognee.config.set_embedding_dimensions(384)
cognee.config.set_vector_db_provider("lancedb")  # default; "pgvector" and "turso" need more than this setter: see config.md
cognee.config.set_graph_database_provider("ladybug")  # default ("kuzu" is an alias); "neo4j" needs more than this setter: see config.md
cognee.config.system_root_directory("/path/to/system")
```

**Providers:** the default graph provider is `ladybug` `[SRC:cognee/infrastructure/databases/graph/config.py:L47]`; `"kuzu"` is still accepted as an alias `[SRC:cognee/infrastructure/databases/graph/get_graph_engine.py:L448]`, and the graph DB runs in a subprocess by default `[SRC:cognee/infrastructure/databases/graph/config.py:L62]`. The built-in vector providers are `lancedb` (default, subprocess adapter by default), `pgvector` and `turso` `[SRC:cognee/infrastructure/databases/vector/config.py:L33]` · `[SRC:cognee/infrastructure/databases/vector/config.py:L38]` · `[SRC:cognee/infrastructure/databases/vector/create_vector_engine.py:L129-L132]`. ChromaDB, Qdrant and `neptune_analytics` (moved to cognee-community) need a registered community adapter; otherwise engine creation raises `OSError`, and the setter itself does not check the name. `[SRC:cognee/api/v1/config/config.py:L646-L649]` · `[SRC:cognee/infrastructure/databases/vector/create_vector_engine.py:L291-L296]`

**Bulk setters:** `set_llm_config(config_dict)`, `set_embedding_config(config_dict)`, `set_vector_db_config(config_dict)`, `set_graph_db_config(config_dict)`, `set_relational_db_config(config_dict)`, `set_migration_db_config(config_dict)`, `set_translation_config(config_dict)`, `set_recall_config(config_dict)`, each taking one `dict`. They route through `_update_config`, which coerces string values to the field's declared `bool`/`int`/`float` type and raises `InvalidConfigAttributeError` on unknown keys. `[SRC:cognee/api/v1/config/config.py:L424-L456]` · `[SRC:cognee/api/v1/config/config.py:L171-L176]`

**Generic setter:** `cognee.config.set(key, value, persist=False)` — maps to the right setter via the 30-key `_setter_mapping` table, which includes `graph_database_subprocess_enabled`, `kuzu_num_threads`, `kuzu_buffer_pool_size`, `kuzu_max_db_size`, `vector_db_subprocess_enabled`, `recall_warmup_shortcircuit`, `recall_warmup_threshold`, `recall_warmup_cache_ttl` `[SRC:cognee/api/v1/config/config.py:L834-L865]`. Useful for CLI-style config: unknown keys fall back to `set_embedding_config({key: value})` when the embedding config exposes that attribute; otherwise it raises `InvalidConfigAttributeError`. `persist=True` also writes the value into the `.env` this process loaded (else `.env` in the working directory) and returns `{path, created, env_var}`. `[SRC:cognee/api/v1/config/config.py:L988-L1011]` · `[SRC:cognee/api/v1/config/config.py:L116]` Read values back with `cognee.config.get(key, reveal_secrets=False)` / `get_all(reveal_secrets=False)`; secrets are masked unless revealed. `[SRC:cognee/api/v1/config/config.py:L907-L953]`

**Important:** `set_embedding_dimensions` coerces `str` → `int` and raises `ValueError` if the value is not a positive integer. `[SRC:cognee/api/v1/config/config.py:L496-L522]`

See `references/config.md` for the full method list. Provenance: `[AST:cognee/api/v1/config/config.py:L180]`

### Pipelines primitives — `cognee.pipelines` and `cognee.modules.pipelines`

The top-level `pipelines` name is bound by `from .modules import pipelines` `[SRC:cognee/__init__.py:L68]` to `cognee.modules.pipelines`, which exports `Task`, `run_tasks`, `run_tasks_parallel` and `run_pipeline` `[SRC:cognee/modules/pipelines/__init__.py:L82-L85]`. The import statement `from cognee.pipelines import ...` loads the separate `cognee/pipelines` package instead: there `Task`, `run_tasks` and `run_tasks_parallel` are lazy re-exports of the same objects, but `run_pipeline` is the lightweight `BoundTask` runner `(steps, *, data=None, user=None, dataset=None, pipeline_name="pipeline", context=None) -> list`, with no dataset locking or run records `[SRC:cognee/pipelines/__init__.py:L22-L28]` · `[AST:cognee/modules/pipelines/operations/run_pipeline.py:L37]`. For the dataset-aware orchestrator, import from `cognee.modules.pipelines`.

- `Task(executable, *args, task_config=None, batch_size=None, enriches=False, needs_llm=True, **kwargs)` — class wrapping any callable (sync fn, coroutine fn, generator, async generator). Auto-detects type via `inspect` and runs with the right execution path. `task_config={"batch_size": N}` (or `batch_size=N`) controls batching. `needs_llm=False` on tasks that never call the LLM lets `run_pipeline` skip the first-run LLM probe (`pipeline_needs_llm`); the flag is not forwarded to the executable. Pipeline data, when not None, arrives as the executable's first positional argument, and returning or yielding `Drop` removes that item from the stream. `[AST:cognee/modules/pipelines/tasks/task.py:L208]` · `[SRC:cognee/modules/pipelines/tasks/task.py:L258-L267]` · `[SRC:cognee/modules/pipelines/tasks/task.py:L180]` · `[SRC:cognee/modules/pipelines/tasks/task.py:L217-L227]`
- `run_tasks(tasks, dataset_id, data=None, user=None, pipeline_name="unknown_pipeline", incremental_loading=False, data_per_batch=20, extras=None, rollback_handler=None, llm_config=None, embedding_config=None, data_cache=False, after_run_completed=None, after_items_ran=None, data_item_executor=None, reserved_run=None)` — async generator over one dataset (16 params). `tasks` may be a list or a per-item resolver callable. Yields `PipelineRunStarted` → `PipelineRunCompleted`/`PipelineRunErrored`. It does not authorize the user or lock the dataset; callers normally go through `run_pipeline`. `after_run_completed` is awaited once the run is recorded complete (its failure raises `AfterRunHookError`, the run stays completed), and `after_items_ran` before it, also when items failed. `data_item_executor` may run the data items in other processes, and `reserved_run` continues a run recorded as started earlier (`reserve_pipeline_run`). `[AST:cognee/modules/pipelines/operations/run_tasks.py:L166]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L198-L206]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L232-L254]`
- `run_tasks_parallel(tasks: list[Task]) -> Callable[[Any], Generator[Any, Any, Any]]` — despite that annotation it returns a new `Task` that runs the given tasks concurrently via `asyncio.gather`, each on the same upstream input. The runner treats it as one coroutine task with `batch_size=1`, `enriches=False` and `needs_llm=True`, ignores the inner tasks' settings and injects no `ctx`; the inner executables must be `async def`. Returns the last result when more than one task ran, otherwise `[]`; the first inner exception fails the step without cancelling the others. `[AST:cognee/modules/pipelines/operations/run_parallel.py:L8]` · `[SRC:cognee/modules/pipelines/operations/run_parallel.py:L19-L45]`
- `run_pipeline(tasks=None, data=None, datasets=None, user=None, pipeline_name="custom_pipeline", vector_db_config=None, graph_db_config=None, incremental_loading=False, data_per_batch=20, rollback_handler=None, llm_config=None, embedding_config=None, data_cache=False, skip_connection_test=False, needs_llm=True, extras=None, after_run_completed=None, after_items_ran=None, before_run=None, data_item_executor=None, reserved_run=None)` — top-level async generator (21 params). `tasks=None` raises `ValueError`; `tasks` may be a per-item resolver callable (then pass `needs_llm` yourself). Internally calls `validate_pipeline_tasks`, `setup_and_check_environment`, then iterates `run_pipeline_per_dataset` for each authorized dataset under the per-dataset lock (`get_dataset_lock`). `datasets` takes names or ids (a new name creates the dataset; an unknown `UUID` raises `PermissionDeniedError` `[SRC:cognee/modules/users/permissions/methods/get_specific_user_permission_datasets.py:L35-L38]`); `data=[]` selects nothing but still records the run. `before_run` is awaited with each dataset's selected rows under its lock; when an after-run hook fails on a completed run, the remaining datasets still run and one `AfterRunHookError` is raised after them. `[AST:cognee/modules/pipelines/operations/pipeline.py:L77]` · `[SRC:cognee/modules/pipelines/operations/pipeline.py:L110-L125]` · `[SRC:cognee/modules/pipelines/operations/pipeline.py:L135-L139]` · `[SRC:cognee/modules/pipelines/operations/pipeline.py:L149-L163]`

**Pipeline naming:** run history does not gate runs — concurrent runs on one dataset are serialized by the per-dataset lock and already-processed documents are skipped by incremental loading `[SRC:cognee/modules/pipelines/operations/pipeline.py:L264-L266]`. That skipping is keyed by `pipeline_name`: with `incremental_loading` or `data_cache`, an item whose Data row records this pipeline name as completed in the dataset is skipped. `[SRC:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L65-L77]`

**Custom-pipeline entry point:** `cognee.run_custom_pipeline(tasks: list[Task] | list[str] | Callable[[Any], list[Task]] | None = None, data=None, dataset="main_dataset", user=None, vector_db_config=None, graph_db_config=None, incremental_loading=False, data_per_batch=20, run_in_background=False, pipeline_name="custom_pipeline", data_cache=False, skip_connection_test=False)` (12 params) — higher-level wrapper that hides the dataset-resolution and pipeline-executor selection from you. `tasks` is required (`None` raises `TypeError`) and may be a task resolver. In blocking mode it returns `{dataset_id: final PipelineRunInfo}` and raises a failing task's error after the run is recorded as errored; with `run_in_background=True` it returns the `PipelineRunStarted` info per dataset, and `dataset` must be a name or `[dataset_id]`, not a bare `UUID`. `[AST:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L15]` · `[SRC:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L46-L49]` · `[SRC:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L79-L87]`

### Data primitives — `cognee.low_level`

```python
from cognee.low_level import DataPoint, setup, Edge, FromIdentity
from cognee.low_level import EntitySpec, GraphSchemaSpec, graph_model_from_spec, graph_spec_to_json_schema
```

`cognee.low_level` exports exactly `DataPoint`, `Edge`, `FromIdentity`, `setup`, `EntitySpec`, `GraphSchemaSpec`, `graph_model_from_spec` and `graph_spec_to_json_schema`, plus `graph_schema_to_graph_model` and `graph_model_to_graph_schema`, which resolve lazily through a module `__getattr__`. `[SRC:cognee/low_level.py:L1-L21]`

- `DataPoint` — alias for `cognee.infrastructure.engine.ExtendableDataPoint`. Pydantic base class that becomes a graph node when added via `cognee.tasks.storage.add_data_points(...)`. Assigning another `DataPoint` to a field creates an edge labeled after the field name; for custom edge metadata assign `Edge(target=..., weight=..., relationship_type=...)` (also exported here) or a tuple `(Edge(weight=...), target)`: a bare `Edge` without a `target` is not stored `[SRC:cognee/modules/graph/utils/field_edges.py:L82-L83]`. Set `metadata: dict = {"index_fields": [...]}` (without the annotation the class definition fails) to control which fields are embedded into the vector store.
- `FromIdentity()` — field annotation marking a nested DataPoint field that the LLM answers by identity string (`is_a: Annotated[Role, FromIdentity()]`). `[SRC:cognee/infrastructure/engine/models/FieldAnnotations.py:L95-L102]`
- `EntitySpec` / `GraphSchemaSpec` — the graph-schema DSL; `graph_spec_to_json_schema(spec)` compiles a spec (model or plain dict) into a graph-model JSON Schema, and `graph_model_from_spec(spec)` validates, compiles and generates the DataPoint-derived model class. `[SRC:cognee/modules/graph_models/compiler.py:L116-L117]` · `[SRC:cognee/modules/graph_models/compiler.py:L132-L133]`
- `setup()` — initializes the relational database + tables, then the PGVector database + tables `[SRC:cognee/modules/engine/operations/setup.py:L9-L17]`. `add` and the deprecated `memify` call it internally `[SRC:cognee/api/v1/add/add.py:L450]` · `[SRC:cognee/api/v1/memify/memify.py:L218]`, and `run_pipeline` creates the same tables through `setup_and_check_environment` `[SRC:cognee/modules/pipelines/layers/setup_and_check_environment.py:L46-L48]`; custom code that inserts DataPoints outside a pipeline may need to call it explicitly.

Provenance: `[SRC:cognee/low_level.py:L1-L21]` · `[EXT:https://docs.cognee.ai/guides/custom-data-models]`

### Observability / Tracing — `cognee.enable_tracing` and friends

OpenTelemetry-based in-memory tracing. All sync functions.

```python
cognee.enable_tracing(console_output=False)   # TracerProvider + CogneeSpanExporter, MeterProvider, OTel log bridge
cognee.disable_tracing()                       # shuts down all three providers
trace = cognee.get_last_trace()                # CogneeTrace | None — most recent complete trace
traces = cognee.get_all_traces()               # list[CogneeTrace] — every trace in memory
cognee.clear_traces()                          # empties the in-memory buffer
```

- `enable_tracing()` also sets up a MeterProvider for metrics and an OTel log bridge, so all cognee loggers emit OTel log records; `disable_tracing()` shuts down all three. `[SRC:cognee/modules/observability/trace_context.py:L18-L59]`
- Module-level `_tracing_enabled` flag, also honored via `cognee_tracing_enabled` base-config field or `COGNEE_TRACING_ENABLED=true|1|yes` env var. Read the effective state with the sync `is_tracing_enabled()`, exported from `cognee.modules.observability` (not a top-level `cognee` name). `[AST:cognee/modules/observability/trace_context.py:L62]` · `[SRC:cognee/modules/observability/__init__.py:L6]`
- `COGNEE_TRACING_ENABLED=false|0|no` is an authoritative veto `[SRC:cognee/base_config.py:L16-L20]`. Setting both `LANGFUSE_PUBLIC_KEY` and `LANGFUSE_SECRET_KEY` points the OTLP exporter at Langfuse and turns tracing on unless vetoed; setting only one raises `ValueError`. `[SRC:cognee/base_config.py:L104-L131]`
- A direct `cognee.enable_tracing()` raises `ImportError` (`pip install cognee[tracing]`) when OpenTelemetry is missing `[SRC:cognee/modules/observability/tracing.py:L102-L107]`. Only the lazy env/config path in `is_tracing_enabled()` swallows that error and leaves spans as `_NullSpan` no-ops. `[SRC:cognee/modules/observability/trace_context.py:L90-L97]`
- Provenance: `[SRC:cognee/modules/observability/trace_context.py:L18]`

### Visualization — `cognee.visualize_graph`

```python
async def visualize_graph(
    destination_file_path: str | None = None,
    include_session_events: bool = True,
    session_ids: list | None = None,
    user: User | None = None,
    dataset: str | UUID | None = DEFAULT_DATASET_NAME,  # "main_dataset"
    *,
    full: bool = False,
    query: str | None = None,
    seed_node_ids: list[str] | None = None,
    recall_result: Any | None = None,
    neighborhood_depth: int = DEFAULT_NEIGHBORHOOD_DEPTH,  # 2
    neighborhood_seed_top_k: int = DEFAULT_SEED_TOP_K,  # 10
    max_nodes: int = DEFAULT_MAX_NODES,  # 500
) -> str
```

Renders a bounded subgraph of `dataset` around seed nodes rather than the whole graph: seeds come from `seed_node_ids`, then `recall_result` provenance, then `query` vector hits, then the highest-degree nodes; the subgraph is expanded `neighborhood_depth` hops and capped at `max_nodes`. `full=True` restores the legacy whole-graph render, and `dataset=None` renders the current context's graph. `[SRC:cognee/api/v1/visualize/visualize.py:L211-L242]` · `[SRC:cognee/modules/visualization/subgraph_data.py:L24-L26]` Returns the HTML string; also writes to `destination_file_path` when provided (otherwise saves `~/graph_visualization.html`). `[SRC:cognee/modules/visualization/cognee_network_visualization.py:L243-L244]` · `[AST:cognee/api/v1/visualize/visualize.py:L194]` `cognee.visualize` is an alias of this function. `[SRC:cognee/api/v1/__init__.py:L8]`

**Privacy:** with the default `include_session_events=True`, the HTML embeds the user's session search and feedback Q&A history on its Memory timeline; pass `include_session_events=False` before sharing the file. `[SRC:cognee/api/v1/visualize/visualize.py:L218-L223]`

Additional helper: `cognee.cognee_network_visualization(graph_data, destination_file_path=None, schema_data=None, search_events=None) -> str` (async) — same renderer, useful when you already have `(nodes, edges)` graph data. `schema_data` is an optional pre-built schema payload and `search_events` an optional list of Memory-tab events. It reads node embeddings from the vector store, best-effort, for a semantic map. `[AST:cognee/modules/visualization/cognee_network_visualization.py:L154]` · `[SRC:cognee/modules/visualization/cognee_network_visualization.py:L43-L68]`

Helpers that are not top-level `cognee` names (import them with `from cognee.api.v1.visualize import ...`) `[SRC:cognee/api/v1/visualize/__init__.py:L1-L10]`:

- `visualize_graph_json(include_session_events=True, session_ids=None, user=None, dataset="main_dataset", *, full=False, query=None, seed_node_ids=None, recall_result=None, neighborhood_depth=2, neighborhood_seed_top_k=10, max_nodes=500) -> dict` (async) — the same bounded subgraph that `visualize_graph` renders, as a JSON-safe dict without the semantic layout. `[AST:cognee/api/v1/visualize/visualize.py:L272]`
- `visualize_semantic_json(user=None, dataset="main_dataset", *, full=False, query=None, seed_node_ids=None, recall_result=None, neighborhood_depth=2, neighborhood_seed_top_k=10, max_nodes=500) -> dict` (async) — semantic positions and clusters for the same subgraph when given the same dataset/seed arguments as `visualize_graph_json`; the heavier embedding + PCA call. `[AST:cognee/api/v1/visualize/visualize.py:L318]`
- `visualize_multi_user_graph(user_dataset_pairs, destination_file_path=None) -> Any` (async) — HTML visualization combining the graphs of a list of `(User, Dataset)` tuples. `[AST:cognee/api/v1/visualize/visualize.py:L584]`

### Memory provenance visualization and schema inventory

#### `cognee.get_schema_inventory(...)` — summarize the graph by semantic type

```python
async def get_schema_inventory(
    dataset: str | UUID | None = None,
    samples_per_type: int = 5,
    sort: str = "count",
) -> list[dict[str, Any]]
```

Returns one dict per semantic type with `type`, `count`, `samples`, `sample_size` and `relationships` (each `{"to_type", "relation", "count"}`, incoming relations prefixed with `←`). An `Entity` node's type is resolved through its `is_a` edge to the `EntityType` name. `sort="count"` orders by descending count, `"none"` keeps discovery order; any other value, or a negative `samples_per_type`, raises `ValueError`. Pass the `UUID` of an existing dataset: nothing else scopes the graph databases. With anything else, and access control on (the default), the call reads the graph of the dataset last worked on by a blocking call such as `add`, `cognify`, `remember` or `export` in the current async context (`search` and `recall` do not count), or the global store, normally empty, if there was none. `[SRC:cognee/context_global_variables.py:L411-L418]` `[AST:cognee/api/v1/visualize/get_schema_inventory.py:L77]` · `[SRC:cognee/api/v1/visualize/get_schema_inventory.py:L8-L11]` · `[SRC:cognee/api/v1/visualize/get_schema_inventory.py:L82-L101]` · `[SRC:cognee/api/v1/visualize/get_schema_inventory.py:L118-L119]` · `[SRC:cognee/api/v1/visualize/get_schema_inventory.py:L171]`

#### `cognee.get_memory_provenance_graph(...)` / `cognee.visualize_memory_provenance(...)`

```python
async def get_memory_provenance_graph(
    include_memory: bool = False,
    scope_tenant_ids: list[Any] | None = None,
    scope_user_ids: list[Any] | None = None,
    scope_dataset_ids: list[Any] | None = None,
    visible_user_ids: list[Any] | None = None,
    grant_dataset_ids: list[Any] | None = None,
) -> tuple[list[Node], list[EdgeData]]

async def visualize_memory_provenance(
    destination_file_path: str | None = None,
    include_memory: bool = False,
    scope_tenant_ids: list[Any] | None = None,
    scope_user_ids: list[Any] | None = None,
    scope_dataset_ids: list[Any] | None = None,
    visible_user_ids: list[Any] | None = None,
    grant_dataset_ids: list[Any] | None = None,
) -> str
```

Projects the relational actor/ownership/session metadata (Tenant → User → Agent → Dataset → Data/file, plus agent access and agent-written sessions) into a `(nodes, edges)` graph in the `get_graph_data()` shape. Without `include_memory` it reads only the relational store and needs no graph backend; no call needs an LLM. `[SRC:cognee/api/v1/visualize/memory_provenance.py:L1-L13]` `include_memory=True` also folds in the extracted entities/relationships, from the graph when it stores its own provenance, else from the relational `nodes`/`edges` tables. With access control on (the default) that graph is the one that [`get_schema_inventory`](#cogneeget_schema_inventory--summarize-the-graph-by-semantic-type) reads without a `UUID`. `[SRC:cognee/api/v1/visualize/memory_provenance.py:L486-L489]` · `[SRC:cognee/api/v1/visualize/memory_provenance.py:L881-L884]` `visualize_memory_provenance` renders the same graph through `cognee_network_visualization` and returns the HTML. `[SRC:cognee/api/v1/visualize/memory_provenance.py:L922-L933]`

**Multi-tenant warning:** with no scope the read is global (the single-user OSS default). Multi-tenant deployments must pass `scope_tenant_ids` (or `scope_user_ids` without a tenant context), and `scope_dataset_ids` for callers who do not administer the tenant, to avoid leaking other tenants' and members' data; `scope_dataset_ids` given alone is the whole scope. `visible_user_ids` reads agent connections and sessions for those users only (the caller and their child agents), and `grant_dataset_ids` projects ACL grants and role membership only for those datasets (an empty list projects none). `[SRC:cognee/api/v1/visualize/memory_provenance.py:L658-L690]`

Provenance: `[AST:cognee/api/v1/visualize/memory_provenance.py:L645]` · `[AST:cognee/api/v1/visualize/memory_provenance.py:L899]`

### Pruning — `cognee.prune`

```python
await cognee.prune.prune_data()                                # wipes user data
await cognee.prune.prune_system(graph=True, vector=True,       # wipes backing stores
                                metadata=False, cache=True)
```

Use before running isolated tests or between example runs; both are irreversible and perform no permission checks. `prune_data()` deletes the raw files `add()` saved under the data root and leaves the graph, vector, relational and cache stores to `prune_system`. `[SRC:cognee/api/v1/prune/prune.py:L8-L23]` With access control on, `vector=True` also drops the dataset routing collection and the recorded embedding models. `[SRC:cognee/api/v1/prune/prune.py:L38-L40]` With the default `metadata=False` and access control off, `prune_system` re-raises `SharedDatabasePruneError` when PGVector shares the relational database; the vector prune runs before the graph prune, so nothing is deleted when it refuses. Pass `metadata=True` to skip the error. `[SRC:cognee/modules/data/deletion/prune_system.py:L72-L99]` · `[AST:cognee/api/v1/prune/prune.py:L5]`

### Sessions — `cognee.session`

`cognee.session` is a `types.SimpleNamespace` defined in `cognee/api/v1/session/__init__.py`, exposing five async functions; call `cognee.session.<fn>(...)`, because `import cognee.session` and `from cognee.session import ...` do not work. The same functions are importable from `cognee.api.v1.session`. `[SRC:cognee/api/v1/session/__init__.py:L8-L25]`

- `get_session(session_id: str | None = None, last_n: int | None = None, user: User | None = None) -> list[SessionQAEntry]` — load recent Q&A turns for a session. `session_id=None` (or an empty or blank value) resolves to the per-dataset default session (the active dataset, or `main_dataset` for a bare call) and raises `SessionPreconditionError` when no `main_dataset` exists; only the literal `"default_session"` still reads the legacy global session. `[AST:cognee/api/v1/session/session.py:L66]` · `[SRC:cognee/api/v1/session/session.py:L79-L89]`
- `add_feedback(session_id: str, qa_id: str, feedback_text: str | None = None, feedback_score: int | None = None, user: User | None = None) -> bool` — attach feedback to a cached Q&A entry. `[AST:cognee/api/v1/session/session.py:L131]`
- `delete_feedback(session_id: str, qa_id: str, user: User | None = None) -> bool` — clear feedback on a Q&A entry. `[AST:cognee/api/v1/session/session.py:L178]`
- `delete_session(session_id: str, user: User | None = None) -> bool` — delete one of the caller's sessions with its Q&A turns, agent-trace steps, session context, improve() watermarks, Q&A vectors and usage rows. Lessons already distilled from it stay (remove them with `forget(data_id=...)`). Returns `False` when nothing was stored under it; raises when session memory is disabled (`CACHING=false`). `[SRC:cognee/api/v1/session/session.py:L212-L240]`
- `distill_session(session_id: str, dataset: str | UUID, user: User | None = None, max_batches: int | None = None, gate: LessonGate | None = None) -> DistillationResult` — distill one finished session's distillable learnings into its dataset's knowledge graph, publishing accepted lessons with `add()` + `cognify()`. A per-(session, dataset) watermark records what a completed run covered, so a re-run with nothing new returns status `"no_new_entries"` with zero LLM calls. `max_batches` caps the curator batches of the run (0 = no cap; None reads `IMPROVE_DISTILL_MAX_BATCHES_PER_RUN`), and `gate` holds coding-mode lessons to a project checkout's quality gate. Failed curator/writer calls raise `DistillationCallsFailedError` after publishing what survived: entries of completed batches are sealed, failed curator batches stay pending for the next run, but a lesson lost to a failed writer call is not retried. `[SRC:cognee/modules/session_distillation/distill.py:L1336-L1372]` · `[SRC:cognee/modules/session_distillation/distill.py:L1460-L1493]` `DistillationResult` carries `session_id`, `dataset_id`, `status` (`completed`, `no_gated_entries`, `no_new_entries`, `no_proposed_lessons`, `no_accepted_lessons`), `documents`, `uncurated_entries`, and in coding mode `stored` and `rejected`. `[SRC:cognee/modules/session_distillation/models.py:L232-L250]`

`get_session`, `add_feedback`, `delete_feedback` and `delete_session` resolve the user via an internal `_resolve_user` that prefers an explicit `user`, falls back to the session context-var, then to `get_default_user()`. Any of those failing raises `CogneeValidationError(name="SessionPreconditionError")` with an actionable message. `[SRC:cognee/api/v1/session/session.py:L18-L39]` They do not catch SessionManager errors: an unreachable cache or misconfigured backend raises, and the feedback helpers return `False` only when the QA entry is missing or caching is disabled. `[SRC:cognee/api/v1/session/session.py:L159-L162]` · `[SRC:cognee/api/v1/session/session.py:L195-L198]` · `[SRC:cognee/api/v1/session/session.py:L169]`

### Conflicts — `cognee.list_conflicts` and `cognee.resolve_conflict`

Top-level names re-exported from `cognee/modules/conflicts` through `cognee.api.v1.conflicts`, with the `ConflictDetail` and `ConflictFact` result models. `[SRC:cognee/__init__.py:L65]` · `[SRC:cognee/api/v1/conflicts/__init__.py:L1-L4]` Both functions are async; once `cognee.serve()` is connected they go to the remote instance, where the API key identifies the caller (`user` is ignored) and HTTP errors surface as `RuntimeError` carrying the status. `[SRC:cognee/modules/conflicts/methods.py:L1-L7]`

```python
async def list_conflicts(
    dataset_id: UUID,
    *,
    status: Literal["resolved", "unresolved"] | None = None,
    user: User | None = None,
) -> list[ConflictDetail]

async def resolve_conflict(
    conflict_id: UUID,
    *,
    dataset_id: UUID,
    selected_fact_id: UUID | None = None,
    reason: str | None = None,
    explanation: str | None = None,
    fact_ids: list[UUID] | None = None,
    user: User | None = None,
) -> ConflictDetail
```

- `list_conflicts` — the dataset's conflicts (optionally only `"resolved"` or `"unresolved"` ones), sorted by id, each with its selectable fact ids and source evidence. Needs read permission (`PermissionDeniedError` otherwise; `user` defaults to the default user); any other `status` raises `CogneeValidationError` (422). `[AST:cognee/modules/conflicts/methods.py:L108]` · `[SRC:cognee/modules/conflicts/methods.py:L100-L105]` · `[SRC:cognee/modules/conflicts/methods.py:L114-L145]`
- `resolve_conflict` — needs write permission and runs under the dataset lock. Send exactly one of `selected_fact_id` (accept that fact: the conflict's other facts become `superseded` and stay as historical evidence; may carry a `reason`) or `explanation` with `fact_ids`; anything else raises `CogneeValidationError` (422) before any permission check. v1.6.16 refuses every `explanation` with `CogneeValidationError` (`ExplanationsNotEnabled`) because `EXPLANATIONS_WRITABLE` is `False`, so choose one of the listed facts `[SRC:cognee/modules/conflicts/methods.py:L181-L188]`. The source comment ("The next release writes them") and the error text ("It is written from the next release") name no version `[SRC:cognee/modules/conflicts/methods.py:L49]` · `[SRC:cognee/modules/conflicts/methods.py:L185]`. A `selected_fact_id` that is not one of the conflict's facts raises 422, and a conflict id not found in the dataset raises `EntityNotFoundError`. A decision is idempotent over the same facts, a new one revises it, and automatic improve preserves it while a fact it stands on exists; session answers that used the competing facts or the conflict are invalidated. `[AST:cognee/modules/conflicts/methods.py:L148]` · `[SRC:cognee/modules/conflicts/methods.py:L158-L204]` · `[SRC:cognee/modules/conflicts/methods.py:L46-L51]` · `[SRC:cognee/modules/conflicts/methods.py:L215-L248]` · `[SRC:cognee/modules/conflicts/methods.py:L279-L286]` · `[SRC:cognee/modules/conflicts/methods.py:L329-L339]`
- `ConflictDetail` (an `OutDTO`) — `id: UUID`, `dataset_id: UUID`, `about_id: str` (the entity the conflict is about), `attribute: str`, `kind: Literal["time_varying", "fixed"]`, `status: Literal["resolved", "unresolved"]`, `text: str`, `facts: list[ConflictFact]`, `resolution_source: Literal["review", "user"] = "review"`, `selected_fact_id: UUID | None`, `selected_fact: str | None`, `resolved_by: UUID | None`, `resolved_at: str | None`, `resolution_reason: str | None`, `kept_fact_ids: list[UUID]`, `write_pending: bool = False`. `[AST:cognee/modules/conflicts/models.py:L21]` · `[SRC:cognee/modules/conflicts/methods.py:L138-L142]`
- `ConflictFact` (an `OutDTO`) — `id: UUID`, `text: str`, `source_id: str`, `target_id: str`, `relationship: str`, `status: str` (this conflict's status on the fact, such as `"current"` or `"superseded"`), `sources: list[dict]`. `[AST:cognee/modules/conflicts/models.py:L11]` · `[SRC:cognee/modules/conflicts/methods.py:L64-L81]`

### Migrations — `cognee.run_migrations`

```python
async def run_migrations()  # shim has no return annotation; returns the orchestrator's list[str]
```

`cognee.run_migrations()` is the top-level async export `[SRC:cognee/__init__.py:L72]`, a lazy shim to `cognee.modules.migrations.startup.run_migrations` `[SRC:cognee/run_migrations.py:L18]`. It runs all migrations under one global migration lock: the relational schema first (for an existing database, Alembic in a worker thread, not a subprocess; a fresh database is built from the migration chain), then the graph and vector revision chains. `[SRC:cognee/modules/migrations/startup.py:L321-L335]` · `[SRC:cognee/modules/migrations/startup.py:L191-L198]` It runs once per process (a failed run is retried on the next call) and returns the ids of the databases whose migration failed — an empty list means everything is at head. A relational failure raises `MigrationError` `[SRC:cognee/modules/migrations/startup.py:L196-L198]`. `COGNEE_ALEMBIC_PATH` overrides the Alembic script location, and `ENABLE_AUTO_MIGRATIONS=false` turns the call into a logged no-op that returns `[]`. `[SRC:cognee/modules/migrations/startup.py:L398]` · `[SRC:cognee/modules/migrations/startup.py:L399-L455]` · `[SRC:cognee/modules/migrations/startup.py:L157-L160]` `add`, `cognify`, `remember`, `memify` and `improve` run it automatically before writing and abort the write if a database they target failed. `[SRC:cognee/api/v1/add/add.py:L457]` · `[SRC:cognee/api/v1/cognify/cognify.py:L887]` · `[SRC:cognee/api/v1/remember/remember.py:L2105]` · `[SRC:cognee/api/v1/memify/memify.py:L219]` · `[SRC:cognee/api/v1/improve/improve.py:L528]`

`cognee.run_startup_migrations` does not exist in v1.6.16 (it was already gone in v1.6.2) — use `cognee.run_migrations()`. `[SRC:cognee/__init__.py:L71-L72]` The relational stage alone is available as `from cognee.run_migrations import run_relational_migrations`. `[SRC:cognee/run_migrations.py:L11-L15]`

### Agents — `cognee.agents`

Namespace class with static async methods for creating and managing agents (each agent is a user with its own API key) and their connections. Every method defaults `user` to the default user. `[AST:cognee/api/v1/agents/agents.py:L40]`

| Method | Signature | Purpose |
|---|---|---|
| `create` | `(name: str, datasets: list[str \| UUID] \| None = None, user=None) -> dict` | Mint an agent user and API key, then grant it read + write on each dataset (name or UUID). Every dataset is authorized for the caller first: an unknown name raises `ValueError`, an unreadable one `PermissionDeniedError`. Returns `{agent_id, agent_email, agent_api_key}`. |
| `list` | `(user=None) -> list[dict]` | The caller's agents as `{agent_id, agent_email, api_key_label}` |
| `get` | `(agent_id: str \| UUID, user=None) -> dict` | One agent; `ValueError` when not found, `PermissionDeniedError` when not authorized |
| `delete` | `(agent_id: str \| UUID, user=None) -> None` | Delete an agent; same errors as `get` |
| `register` | `(agent_session_name: str, user=None, type="api", memory_mode="unknown", session_id=None, dataset_ids=None, dataset_names=None, source="api", origin_function=None, metadata=None) -> dict` | Register an agent connection. The caller needs read on every listed dataset (`PermissionDeniedError`). `memory_mode` is one of `session`, `cognee`, `hybrid`, `none`, `unknown`; `source` one of `agent_memory`, `session_trace`, `serve`, `api_key`, `mcp`, `api`. |
| `unregister` | `(agent_session_name: str, user=None) -> int` | Deactivate the caller's connection; returns how many of the caller's connections stay active |
| `list_connections` | `(user=None, agent_id=None, range_key="30d", status_filter=None, include_sources=True, active_only=True, limit=50, offset=0) -> dict` | Paginated connections of the user and of the agents that user created; another user's connection on a shared dataset is not listed. `range_key` has no effect: filter on `last_active_at` yourself. `[SRC:cognee/modules/agents/operations.py:L123-L148]` |
| `get_connection` | `(agent_id: str \| UUID, user=None, agent_session_name=None) -> dict \| None` | Connection detail, or None |

Provenance: `[SRC:cognee/api/v1/agents/agents.py:L63-L244]` · `[SRC:cognee/modules/agents/models.py:L31-L33]` · `[SRC:cognee/modules/agents/operations.py:L39]` · `[SRC:cognee/modules/agents/operations.py:L237-L265]` · `[SRC:cognee/modules/agents/agent_mode.py:L97-L133]`

### Memory export, push, validation and reports

#### `cognee.export(...)` — export a dataset's knowledge graph

```python
@overload
async def export(dataset: str | UUID = DEFAULT_DATASET_NAME, format: Literal["pydantic"] = "pydantic",
                 destination: str | Path | None = None, user=None,
                 link_relations: bool = False, include_permissions: bool = False) -> GraphSnapshot: ...
@overload
async def export(dataset: str | UUID, format: Literal["cogx", "json", "graphml", "cypher"],
                 destination: str | Path | None = None, user=None,
                 link_relations: bool = False, include_permissions: bool = False) -> ExportResult: ...
# (a third overload takes format= as keyword-only with the default dataset)

async def export(
    dataset: str | UUID = DEFAULT_DATASET_NAME,  # "main_dataset"
    format: str = "pydantic",
    destination: str | Path | None = None,
    user=None,
    link_relations: bool = False,
    include_permissions: bool = False,
) -> ExportResult | GraphSnapshot
```

Requires read permission on the dataset; `user` defaults to the default user. `format="pydantic"` returns a `GraphSnapshot` of typed DataPoint instances (losslessly serializable; `destination` also saves it as JSON), and `link_relations=True` re-attaches edges as object references on declared relation fields. `"cogx"` writes a re-importable archive directory (default `<dataset>_cogx`); `"json"`, `"graphml"` and `"cypher"` write a file (default `<dataset>_export.<ext>` in the working directory). Every format other than `"pydantic"` returns an `ExportResult`. `[SRC:cognee/api/v1/export/export.py:L57-L79]` · `[SRC:cognee/modules/migration/export.py:L581-L583]` `include_permissions=True` (cogx only) also writes the owner and ACL grants with user credentials into `permissions.json`, so the archive contains password hashes — treat it as a secret. An unknown format raises `ValueError`; a missing or unreadable dataset raises `DatasetNotFoundError`, or `PermissionDeniedError` when you pass its `UUID`. `[SRC:cognee/modules/migration/export.py:L526-L552]` · `[SRC:cognee/modules/users/permissions/methods/get_specific_user_permission_datasets.py:L35-L38]` · `[AST:cognee/api/v1/export/export.py:L16]` · `[SRC:cognee/api/v1/export/export.py:L49-L56]`

`ExportResult` is a dataclass with `format`, `destination`, `dataset_name`, `dataset_id`, `num_nodes`, `num_edges`. `[AST:cognee/modules/migration/export.py:L49]`

#### `cognee.push(...)` — upload a dataset's graph to Cognee Cloud

```python
async def push(
    dataset: str | UUID = DEFAULT_DATASET_NAME,  # "main_dataset"
    *,
    target_dataset: str | None = None,
    mode: str = "preserve",
    run_in_background: bool = False,
    url: str | None = None,
    api_key: str | None = None,
    user=None,
) -> PushResult
```

Exports the dataset with `export(format="cogx")`, packs it as a tarball and uploads it to the remote remember endpoint, which imports the graph instead of re-deriving it from raw files. `mode` is `"preserve"` (map the exported graph directly, zero LLM calls), `"hybrid"` (also cognify the raw content) or `"re-derive"` (rebuild from raw content); any other value raises `ValueError`. `target_dataset` defaults to the local dataset name. With `run_in_background=True` the call returns once the upload completes; poll the returned `pipeline_run_id`. `[SRC:cognee/api/v1/push/push.py:L107-L138]` The connection comes from `url`/`api_key`, else the live `serve()` connection, else `COGNEE_SERVICE_URL`/`COGNEE_API_KEY`, else the credentials saved by `cognee-cli serve`; with none it raises `RuntimeError`. `[SRC:cognee/api/v1/push/push.py:L47-L77]` It raises `ValueError` when the dataset exports 0 nodes and `RuntimeError` when the remote server did not run a COGX import (an older server version). `[SRC:cognee/api/v1/push/push.py:L154-L159]` · `[SRC:cognee/api/v1/push/push.py:L80-L94]` · `[AST:cognee/api/v1/push/push.py:L97]`

`PushResult` is a dataclass with `status`, `dataset_name`, `target_dataset`, `num_nodes`, `num_edges`, `remote_response` and `pipeline_run_id` (None unless the remote reports one). `[AST:cognee/api/v1/push/push.py:L26]`

#### `cognee.validate(...)` — graph/vector consistency check

```python
async def validate(
    dataset: str | list[str] | None = DEFAULT_DATASET_NAME,  # "main_dataset"
    user: User | None = None,
) -> ValidationReport
```

Read-only cross-check of a dataset's graph and vector stores through the standard adapter interfaces, so it works against every graph/vector backend. It reports orphaned edges (an endpoint id missing from the node set), identity-id mismatches (an `Entity`/`EntityType` node whose id differs from the id its identity fields derive) and missing vector entries (an `Entity`/`DocumentChunk` node with no point in its `{type}_{field}` collection). `[SRC:cognee/api/v1/validate/validate.py:L11-L30]` The first accessible dataset determines which graph is read; if any named dataset is not found or not readable it raises `DatasetNotFoundError`. `[SRC:cognee/api/v1/validate/validate.py:L220-L227]` · `[AST:cognee/api/v1/validate/validate.py:L198]`

- `ValidationReport` — `status: ValidationStatus`, `summary: dict[str, Any]` (`graph_nodes`, `graph_edges`, `node_type_distribution`), `issues: list[ValidationIssue]`. `[AST:cognee/api/v1/validate/validate.py:L105]` · `[SRC:cognee/api/v1/validate/validate.py:L106-L108]`
- `ValidationIssue` — `severity` (`error` or `warning`), `type` (`orphaned_edge`, `identity_id_mismatch`, `missing_vector_entry`), `detail: str`. `[AST:cognee/api/v1/validate/validate.py:L99]`
- `ValidationStatus` — `str` enum: `HEALTHY`, `DEGRADED` (warnings only), `UNHEALTHY` (any error). `[AST:cognee/api/v1/validate/validate.py:L93]` · `[SRC:cognee/api/v1/validate/validate.py:L248-L255]`

#### `cognee.report(...)` — graph insight report

```python
async def report(
    datasets: str | list[str] | None = DEFAULT_DATASET_NAME,  # "main_dataset"
    output_path: str | None = "graph_report.md",
    top_n: int = 10,
    user: User | None = None,
) -> str
```

Generates a Markdown Graph Insight Report — hub ("god") nodes, surprising cross-node_set connections, edge provenance and LLM-suggested questions — reading only via `get_graph_data()`, with no storage changes. The first accessible dataset determines which graph is read; `top_n` sets how many hub nodes and connections to surface. Writes the report to `output_path` (pass None to skip writing) and returns the Markdown string. `[AST:cognee/api/v1/report/report.py:L13]` · `[SRC:cognee/api/v1/report/report.py:L19-L34]`

### Tool connections — `cognee.tools`

`cognee.tools` is the module `cognee/api/v1/tools/tools.py` `[SRC:cognee/__init__.py:L115]` · `[SRC:cognee/api/v1/tools/__init__.py:L1]`. It manages authorized external SQL databases that become usable via `cognee.recall(query_text, scope=["tools"])` once `TOOL_CALLS_ENABLED=true`. `[SRC:cognee/api/v1/tools/tools.py:L1-L14]` It exports seven functions, all async, each defaulting `user` to the default user. `[SRC:cognee/api/v1/tools/__init__.py:L2-L21]` · `[SRC:cognee/api/v1/tools/tools.py:L19-L24]`

| Function | Signature | Purpose |
|---|---|---|
| `register_sql_connection` | `(name: str, connection_string: str, *, provider: str \| None = None, allowed_tables: list[str] \| None = None, max_rows: int \| None = None, description: str \| None = None, allow_writes: bool = False, user: object \| None = None) -> dict[str, Any]` | Register (or replace) a connection. The connection string is never returned and is encrypted at rest with `INTEGRATION_CREDENTIALS_KEY` (the base64 text of 32 random bytes) or a keyring in `INTEGRATION_CREDENTIALS_KEYS`: set one first, or the call raises `RuntimeError` `[SRC:cognee/modules/integrations/crypto.py:L49-L76]`; use a SELECT-only role. `allow_writes=True` opts into approval-gated write-back. `[AST:cognee/api/v1/tools/tools.py:L27]` |
| `list_sql_connections` | `(user: object \| None = None) -> list[dict[str, Any]]` | The user's connections plus deployment-level ones, without secrets `[AST:cognee/api/v1/tools/tools.py:L65]` |
| `remove_sql_connection` | `(name: str, user: object \| None = None) -> bool` | Remove a connection; `False` when nothing matched `[AST:cognee/api/v1/tools/tools.py:L73]` |
| `propose_sql_write` | `(connection: str, instruction: str, *, evidence: dict[str, Any] \| None = None, user: object \| None = None) -> dict[str, Any]` | Draft a correction UPDATE as a reviewable proposal with a dry-run affected-row estimate: the dry run executes the UPDATE on the source database and rolls it back `[SRC:cognee/modules/tools/text_to_sql/write_proposals.py:L84-L90]`. Needs `TOOL_CALLS_ENABLED=true`, `TOOL_WRITE_CALLS_ENABLED=true` and an `allow_writes=True` connection `[SRC:cognee/modules/tools/text_to_sql/write_proposals.py:L55-L65]`. `[AST:cognee/api/v1/tools/tools.py:L81]` |
| `list_write_proposals` | `(status: str \| None = None, user: object \| None = None) -> list[dict[str, Any]]` | The user's write proposals, optionally filtered by status `[AST:cognee/api/v1/tools/tools.py:L101]` |
| `apply_write_proposal` | `(proposal_id, user: object \| None = None) -> dict[str, Any]` | The only path that commits a write (needs the same two settings); rolls back (and marks the proposal failed) when the affected rowcount exceeds the cap or no longer matches the dry-run estimate `[AST:cognee/api/v1/tools/tools.py:L111]` |
| `reject_write_proposal` | `(proposal_id, user: object \| None = None) -> dict[str, Any]` | Mark a proposal rejected so it can never be applied `[AST:cognee/api/v1/tools/tools.py:L128]` |

### Version — `cognee.get_cognee_version`

```python
def get_cognee_version() -> str
```

Returns the `version` line of a nearby `pyproject.toml` with `-local` appended (a source checkout), else the installed `cognee` package version, else `"unknown"`. `cognee.__version__` is set from it at import time. `[AST:cognee/version.py:L7]` · `[SRC:cognee/version.py:L10-L26]` · `[SRC:cognee/__init__.py:L18]` · `[SRC:cognee/__init__.py:L22]`

## Full Type Definitions

### `cognee.exceptions` — error hierarchy

```python
class CogneeApiError(Exception):
    def __init__(self, message="Service is unavailable.", name="Cognee",
                 status_code=500, log=True, log_level="ERROR",
                 remediation: str | None = None): ...

class CogneeSystemError(CogneeApiError):          # status_code=500, name="CogneeSystemError"
class CogneeValidationError(CogneeApiError):      # status_code=422, name="CogneeValidationError"
class CogneeConfigurationError(CogneeApiError):   # status_code=500, name="CogneeConfigurationError"
class CogneeTransientError(CogneeApiError):       # status_code=503, name="CogneeTransientError"
```

Every subclass auto-logs on construction (level controlled by `log_level`) with the format `"%s raised (Status code: %s): %s"`. `__str__` formats as `"{name}: {message} (Status code: {status_code})"` and appends `" Fix: <remediation>"` (`REMEDIATION_MARKER`) when `remediation` is set. Imports `status` from `fastapi` so it pulls in the fastapi dependency transitively. `[AST:cognee/exceptions/exceptions.py:L10]` · `[SRC:cognee/exceptions/exceptions.py:L28-L66]` `cognee.exceptions` also exports `REMEDIATION_MARKER`, `find_remediation(message)` and `remediation_for(error)`. `[SRC:cognee/exceptions/__init__.py:L15]` · `[SRC:cognee/exceptions/remediation.py:L52]` · `[AST:cognee/exceptions/remediation.py:L131]` · `[AST:cognee/exceptions/remediation.py:L146]`

### `cognee.pipelines.Task` — detailed

Class attributes:

- `executable` — the wrapped callable (function / coroutine / generator / async-generator).
- `task_config: dict[str, Any] = {"batch_size": 1}` — default batch size 1 unless overridden at construction.
- `default_params: dict[str, Any]` — captured `*args` and `**kwargs` from construction.
- `task_type: str` — one of `"Function"`, `"Coroutine"`, `"Generator"`, `"Async Generator"`.
- `enriches: bool = False` — a task that mutates its input in place; when it returns None the runner passes the input through. `needs_llm: bool = True` — see the `Task` bullet above. `accepts_ctx` — whether the executable takes a `ctx` parameter (gets the `PipelineContext`). `[SRC:cognee/modules/pipelines/tasks/task.py:L249-L255]` · `[SRC:cognee/modules/pipelines/tasks/task.py:L295-L300]`

Methods:

- `run(*args, **kwargs)` — calls the executable with combined args/kwargs from construction and invocation: call-time positional args come before the bound ones (so pipeline data is first), and call-time kwargs override bound kwargs. `[SRC:cognee/modules/pipelines/tasks/task.py:L325-L334]`
- `with_config(**overrides) -> Task` — a new `Task` with overridden `batch_size`/`enriches`/`needs_llm`/kwargs. `[SRC:cognee/modules/pipelines/tasks/task.py:L305-L323]`
- `execute_async_generator` / `execute_generator` / `execute_coroutine` / `execute_function` — each `(self, args, kwargs, batch_size)`. `[SRC:cognee/modules/pipelines/tasks/task.py:L336-L387]`
- `execute(args, kwargs, next_batch_size=None)` — async generator that yields results; it hands `next_batch_size` (default 1) to the `execute_*` method as its local `batch_size`, so a task's `batch_size` batches the **previous** task's output. Generator tasks yield lists of up to that many items, function and coroutine tasks their single result, and `Drop` results are skipped. `[SRC:cognee/modules/pipelines/tasks/task.py:L389-L399]` · `[SRC:cognee/modules/pipelines/__init__.py:L54-L57]`

Construction rejects unsupported callables with `ValueError(f"Unsupported task type: {executable}")`.

`@task_summary("Classified {n} document(s)")` decorator sets `func.__task_summary__` for human-readable task run summaries. `[AST:cognee/modules/pipelines/tasks/task.py:L189]` · `[AST:cognee/modules/pipelines/tasks/task.py:L208]`

### `PipelineRunInfo` — pipeline status

Imported from `cognee.modules.pipelines.models.PipelineRunInfo`. Subclasses yielded by `run_tasks` / `run_pipeline`:

- `PipelineRunStarted(*, pipeline_run_id, dataset_id, dataset_name, payload)`
- `PipelineRunCompleted(*, pipeline_run_id, dataset_id, dataset_name, data_ingestion_info)` — `after_run_error` (PII-scrubbed, left out of the serialized run when unset) says the step after the completed run failed; the run's data is stored. `[SRC:cognee/modules/pipelines/models/PipelineRunInfo.py:L84-L90]`
- `PipelineRunErrored(*, pipeline_run_id, dataset_id, dataset_name, payload, data_ingestion_info, error_class, error_message)` — `error_message` is PII-scrubbed. `payload` and the error fields carry the first failing item's root exception, not the `PipelineRunFailedError` wrapper. `[SRC:cognee/modules/pipelines/models/PipelineRunInfo.py:L97-L105]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L578-L622]`

By default a failing data item raises its own error, which `run_tasks` re-raises after it yields `PipelineRunErrored`. When item failures arrive as reported results instead (incremental mode with `RAISE_INCREMENTAL_LOADING_ERRORS=false`, or items a `data_item_executor` ran in another process), it raises `PipelineRunFailedError` internally, yields `PipelineRunErrored`, and does not re-raise that wrapper. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L208-L215]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L485-L488]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L523-L531]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L624-L634]` `get_errored_run_info(result)` in the same module returns the first `PipelineRunErrored` in a `cognify()`/`run_pipeline` result, or None. `[AST:cognee/modules/pipelines/models/PipelineRunInfo.py:L118]` · `[AST:cognee/modules/pipelines/models/PipelineRunInfo.py:L35]`

### Memory entry types — `cognee.MemoryEntry`

Typed payloads for `cognee.remember()`, each with a literal `type` discriminator. `MemoryEntry` is the union `QAEntry | TraceEntry | FeedbackEntry | SkillRunEntry`; `SkillRunEntry` is not a top-level `cognee` name (import it from `cognee.memory`). `[SRC:cognee/memory/entries.py:L213]` · `[SRC:cognee/__init__.py:L91]`

- `QAEntry` — `type: Literal["qa"] = "qa"`, `question: str`, `answer: str`, `context: str = ""`, `feedback_text: str | None = None`, `feedback_score: int | None = None`, `used_graph_element_ids: dict | None = None`, optional `time` / `prompt_time` (ISO-8601 timestamps with a timezone), and the `node_set: list[str] | None` it inherits from `SessionNodeSetEntry` (pinned on the session by the first entry that carries one); only `question` and `answer` are required. A Q&A turn for the session cache. `[AST:cognee/memory/entries.py:L64]` · `[SRC:cognee/memory/entries.py:L73-L97]` · `[SRC:cognee/memory/entries.py:L30-L52]`
- `TraceEntry` — `type: Literal["trace"] = "trace"`, `origin_function: str`, `status: Literal["success", "error"] = "success"`, `method_params: dict | None = None`, `method_return_value: Any | None = None`, `memory_query: str = ""`, `memory_context: str = ""`, `error_message: str = ""`, `generate_feedback_with_llm: bool = False`, optional `time`, and the inherited `node_set`; only `origin_function` is required. One agent trace step. `[AST:cognee/memory/entries.py:L105]` · `[SRC:cognee/memory/entries.py:L114-L126]`
- `FeedbackEntry` — `type: Literal["feedback"] = "feedback"`, `qa_id: str` (the `entry_id` of a previous QA remember call), `feedback_text: str | None = None`, `feedback_score: int | None = None`; only `qa_id` is required. Feedback on an existing QA entry; a `qa_id` that is not in the session returns status `"errored"`. `[AST:cognee/memory/entries.py:L141]` · `[SRC:cognee/memory/entries.py:L151-L160]`

### Session lifecycle models — `cognee.SessionRecord` and `cognee.SessionModelUsage`

SQLAlchemy models exported at the top level. `[SRC:cognee/__init__.py:L118]`

- `SessionRecord` (table `session_records`) — one row per `(session_id, user_id)` with `dataset_id`, `agent_id`, `status` (stored `running`/`completed`/`failed`; `abandoned` is inferred at read time from `last_activity_at`), `started_at`, `last_activity_at`, `ended_at`, `tokens_in`, `tokens_out`, `cost_usd`, `error_count`, `last_model`, and `to_dict()`. `[AST:cognee/modules/session_lifecycle/models.py:L19]`
- `SessionModelUsage` (table `session_model_usage`) — per-`(session_id, user_id, model)` `tokens_in`, `tokens_out`, `cost_usd`, `updated_at`, and `to_dict()`. `[AST:cognee/modules/session_lifecycle/models.py:L125]`

## Full Integration Patterns

### Co-import patterns (detected in source)

- **`Task` + `run_pipeline`** — the standard custom-pipeline pair, imported from `cognee.modules.pipelines` (or `Task` from `cognee.modules.pipelines.tasks.task`). Seen in `cognee/api/v1/add/add.py:L20`, `cognee/modules/memify/run_memify_tasks.py:L7` / `L12`, and `cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L6` / `L8`; cognify imports `Task` (`cognee/api/v1/cognify/cognify.py:L49`) and drives `run_pipeline` through `cognee/modules/cognify/memory_pipelines.py:L66`.
- **`SearchType` + `search`** — co-imported whenever search is called with a non-default mode: `from cognee import SearchType` + `cognee.search(...)` (the function is also importable as `from cognee.api.v1.search import search`). The `cognify()` docstring example uses this pair. `[SRC:cognee/api/v1/cognify/cognify.py:L678-L690]`
- **`DataPoint` + `add_data_points`** — paired for direct graph insertion without cognify, as a task of `run_custom_pipeline`: `from cognee.infrastructure.engine import DataPoint` + `from cognee.tasks.storage import add_data_points`. See `[EXT:https://docs.cognee.ai/guides/custom-data-models]`. The `cognee.low_level` shortcut gives you `DataPoint`, `Edge` and `setup` in a single import. `[SRC:cognee/low_level.py:L1-L3]`
- **`LLMGateway.acreate_structured_output` + custom Task** — pattern for LLM-backed extraction tasks: `from cognee.infrastructure.llm.LLMGateway import LLMGateway; await LLMGateway.acreate_structured_output(text, system_prompt, PydanticModel)`. Backend is controlled by the `STRUCTURED_OUTPUT_FRAMEWORK` env var: default `litellm_native` (plain litellm with schema-native `response_format` or a prompted-JSON fallback, no instructor); set `instructor` or `baml` to opt back. `[SRC:cognee/infrastructure/llm/config.py:L103-L109]` · `[SRC:cognee/infrastructure/llm/LLMGateway.py:L195-L200]`

### Default backends (from `pyproject.toml`)

- **LLM:** `litellm>=1.102.2,<2.0.0` + `openai>=1.80.1`; `instructor>=1.9.1,<1.15.3` is no longer core: it is the `instructor` extra (the legacy structured-output framework). Provider routed via `cognee.config.set_llm_provider(...)`. `[SRC:pyproject.toml:L25]` · `[SRC:pyproject.toml:L50]` · `[SRC:pyproject.toml:L250-L252]`
- **Vector store:** `lancedb>=0.39.0,<0.40.0` + `pylance>=12.0.0,<12.1.0` (the same Lance release line). Alternatives via the `postgres` (pgvector) and `turso` extras. `[SRC:pyproject.toml:L81]` · `[SRC:pyproject.toml:L111]` · `[SRC:pyproject.toml:L172-L182]`
- **Graph store:** `ladybug==0.22.3` (pinned; `ladybug>=0.17.0,<0.18` on macOS 13/14) + `networkx>=3.4.2,<4`. Alternative via the `neo4j` extra. `[SRC:pyproject.toml:L132-L134]` · `[SRC:pyproject.toml:L171]`
- **Embeddings:** `fastembed>=0.9.1,<0.10` is a core dependency. With no LLM key and no `EMBEDDING_*` settings, embeddings use the local fastembed model `perplexity-ai/pplx-embed-v1-0.6b`, and `KeylessEmbedderNotInstalledError` is raised if fastembed is missing. `[SRC:pyproject.toml:L95]` · `[SRC:cognee/infrastructure/databases/vector/embeddings/config.py:L32-L33]` · `[SRC:cognee/infrastructure/databases/vector/embeddings/config.py:L326-L340]`
- **Also core:** `dlt[sqlalchemy]>=1.9.0,<1.31` (database, CSV and Google Drive/Gmail ingestion) and `enola-cli==0.5.4` (the deterministic code-graph route); the `fastembed`, `dlt` and `codegraph` extras are empty and kept only so those install names still work. `[SRC:pyproject.toml:L145-L149]` · `[SRC:pyproject.toml:L168-L169]` · `[SRC:pyproject.toml:L211-L212]` · `[SRC:pyproject.toml:L229-L230]`
- **Relational:** `sqlalchemy>=2.0.39` + `aiosqlite>=0.20.0` + `alembic>=1.13.3`. PostgreSQL via the `postgres` extra. `[SRC:pyproject.toml:L35-L36]` · `[SRC:pyproject.toml:L86]`
- **API server:** `fastapi>=0.116.2` + `uvicorn>=0.34.0` + `gunicorn` + `websockets`. Starts with `uv run python -m cognee.api.client`. `[SRC:CONTRIBUTING.md:L115]`
- **Auth:** `fastapi-users[sqlalchemy]>=15.0.2`.
- **Observability:** `structlog>=25.2.0`, plus OpenTelemetry-compatible tracing through `cognee.enable_tracing` (the `tracing` extra). `[SRC:pyproject.toml:L277-L282]`
- **Scraping (extra):** `tavily-python`, `beautifulsoup4`, `playwright`, `lxml`, `protego`, `APScheduler`. `[SRC:pyproject.toml:L157-L166]`
- **GLiNER (extra):** `gliner2[local]>=2.0.0,<3`, `torch>=2.1,<2.16`, `protobuf>=5.29.6`, `sentencepiece>=0.2.0` — the local demo extractor. Keep torch below 2.16: that release removed `torch.jit.script`, which transformers 4.x still calls when it imports the GLiNER model's DeBERTa-v2 encoder, so the model fails to load. `[SRC:pyproject.toml:L305-L310]`

Provenance: `[SRC:pyproject.toml:L24]` · `[SRC:CONTRIBUTING.md:L115]`

### Related out-of-scope interfaces

- `cognee-mcp/` — Model Context Protocol server exposing cognee tools over stdio/SSE/HTTP.
- `cognee-frontend/` — Next.js UI that the `cognee.start_ui` function can launch. Its `start_mcp=True` also runs the `cognee-mcp` server in a Docker container published on `127.0.0.1` only; a busy port, no Docker daemon or a failed image pull skips it with a logged message. `[SRC:cognee/api/v1/ui/ui.py:L619-L673]` With `start_backend=True` it uses that backend, and clients send one of its API keys. Without it, it reads `.env` in the working directory, which must exist and let somebody sign in: set `DEFAULT_USER_PASSWORD` to a password of your own. Else the MCP server does not start, but `start_ui()` still returns the frontend process. `[SRC:cognee/api/v1/ui/ui.py:L679-L702]` · `[SRC:cognee-mcp/src/server.py:L502-L509]`
- `cognee-cli` — terminal CLI (`add/cognify/search/-ui`).
- `cognee.api.client:app` — FastAPI application for HTTP REST access.
- Top-level bootstrap names not covered here: `load_env_file` and `describe_resolution` `[SRC:cognee/__init__.py:L27]`, `setup_logging` `[SRC:cognee/__init__.py:L32]`. The `logger` it binds `[SRC:cognee/__init__.py:L34]` and the `cognee.migration` module `[SRC:cognee/__init__.py:L100]` are summarized in SKILL.md's Key API Summary, and `wait_for_background_tasks` `[SRC:cognee/__init__.py:L96]` is named there at `RememberResult`: await it before a script that started a background `remember` or `improve` exits. It does not wait for a background `add`, `cognify` or `run_custom_pipeline` `[SRC:cognee/infrastructure/background_tasks.py:L3-L11]`.

This skill only covers the Python API — use the upstream docs for those other surfaces.
