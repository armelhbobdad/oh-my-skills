# Core Workflow: add → cognify → search

Full reference for cognee's three primary async functions plus environment variable requirements.

## Contents

- [Prerequisites](#prerequisites)
- [cognee.add](#cogneeadd)
- [cognee.cognify](#cogneecognify)
- [cognee.search](#cogneesearch)
- [cognee.update](#cogneeupdate)
- [Environment variables](#environment-variables)

## Prerequisites

1. **LLM API key (optional)**: `LLM_API_KEY` is no longer required. `add()` validates only the embedding side of the provider config, with or without a key. With a usable key, cognify extracts the graph with the LLM. Without one (and with no embedding settings configured), cognify (`GRAPH_EXTRACTOR=auto`) extracts with the local GLiNER demo model and embeds with the local fastembed model. `[SRC:cognee/api/v1/cognify/cognify.py:L730-L733]` `[SRC:cognee/api/v1/add/add.py:L438-L448]` `[SRC:cognee/modules/cognify/config.py:L52-L57]` The GLiNER runtime (CPU torch plus the `gliner` extra) installs itself on first use unless `GLINER_AUTO_INSTALL=false`, which raises `KeylessExtractorNotInstalledError` instead. `[SRC:cognee/modules/cognify/config.py:L58-L63]` LLM-backed search types still need a key, and so does `add()` for images, audio and video, whose loaders call the LLM. `[SRC:cognee/api/v1/search/search.py:L107-L110]` `[SRC:cognee/api/v1/add/add.py:L106-L111]`
2. **Settings file**: importing cognee loads a single `.env`: the file named by `COGNEE_ENV_FILE` if set (an exact file; a path that is not a file is an error), else `.env` in the working directory or its parents up to the project root (`.git` or `pyproject.toml`), else the cognee package tree. Its values override variables already set in the shell, and the chosen path is logged. `[SRC:cognee/__init__.py:L27-L35]` `[SRC:cognee/shared/env_file.py:L13-L29]` `[SRC:cognee/shared/env_file.py:L112-L124]`
3. **Database setup**: relational and vector databases must be reachable.
4. **User**: Cognee uses a default user (`default_user@example.com`) created automatically on first use when `user` is None. `[SRC:cognee/modules/users/methods/create_default_user.py:L5]`

Full env matrix: `[SRC:cognee/api/v1/add/add.py:L346-L359]`

## cognee.add

### Signature

```python
async def add(
    data: str | list[str] | UploadFile | list[UploadFile] | DataItem | list[DataItem] | Any,
    dataset_name: str = DEFAULT_DATASET_NAME,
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
)
```

Provenance: `[AST:cognee/api/v1/add/add.py:L51]`

### Parameters

| Param | Type | Default | Required | Description |
|---|---|---|---|---|
| `data` | str \| list[str] \| UploadFile \| list[UploadFile] \| DataItem \| list[DataItem] \| Any | — | yes | Content to ingest. See "Accepted data types" below. |
| `dataset_name` | str | `DEFAULT_DATASET_NAME` (`"main_dataset"`) | no | Logical dataset for organization. `[SRC:cognee/modules/data/constants.py:L8]` |
| `user` | User | None | no | Auth context. Uses default user if None. |
| `node_set` | list[str] \| None | None | no | NodeSet names to tag these documents with: cognify links their documents and chunks to those NodeSet nodes, so `search(query_text, node_name=...)` / `recall(query_text, node_name=...)` can scope retrieval to them. Not access control. `[SRC:cognee/api/v1/add/add.py:L204-L207]` Re-adding a document keeps its stored tags, even with a new list or `[]`, because the default incremental add skips it: change or clear tags with `update(data_id, data, dataset_id, node_set=...)`. `[SRC:cognee/modules/pipelines/operations/run_tasks_data_item.py:L205-L222]` |
| `vector_db_config` | dict \| None | None | no | Per-call vector DB override. |
| `graph_db_config` | dict \| None | None | no | Per-call graph DB override. |
| `dataset_id` | UUID \| None | None | no | Specific dataset UUID (overrides `dataset_name`); the way to write to a dataset another user shared with you. `[SRC:cognee/api/v1/add/add.py:L211-L212]` An id that matches no dataset, or one you may not write to, raises `PermissionDeniedError`. `[SRC:cognee/modules/users/permissions/methods/get_specific_user_permission_datasets.py:L35-L38]` |
| `preferred_loaders` | dict[str, dict[str, Any]] \| list[str \| dict[str, dict[str, Any]]] \| None | None | no | Loaders to try first, each optionally with its options: one `{loader: config}` dict, or a list mixing loader names and `{loader: config}` dicts (a loader named twice keeps its last options), merged into one mapping. Web-page extraction rules go here too (`{"beautiful_soup_loader": {"extraction_rules": ...}}`, `scraping` extra). `[SRC:cognee/api/v1/add/add.py:L214-L219]` `[SRC:cognee/api/v1/add/add.py:L419-L430]` |
| `dlt_config` | dict \| None | None | no | Options for dlt sources only (connection strings, dlt resources, CSV files): `primary_key`, `write_disposition`, `query`, `max_rows_per_table`, `column_value_columns`, `temporal_columns`. Also accepted as bare keyword arguments; giving one both ways raises `ValueError`. `[SRC:cognee/api/v1/add/add.py:L220-L225]` `[SRC:cognee/tasks/ingestion/dlt_config.py:L60-L76]` |
| `incremental_loading` | bool | True | no | Skip items the pipeline already processed (`[SRC:cognee/modules/pipelines/operations/run_tasks_data_item.py:L155]`). `add()` never updates a document: a file already in the dataset (same path, or same upload filename) with different content raises `DocumentUpdateRequiredError` for the whole request before anything is written — change it with `cognee.update()`. Re-adding identical content does nothing. `[SRC:cognee/api/v1/add/add.py:L120-L124]` `[SRC:cognee/api/v1/add/add.py:L550-L553]` |
| `data_per_batch` | int \| None | 20 | no | Data items per parallel batch. |
| `importance_weight` | float \| None | 0.5 | no | The documents' importance, 0 to 1, stored on each document and carried to its chunks; the hybrid retriever (the default search type) scales a chunk's ranking score by a factor from 0.75 (weight 0) to 1.25 (weight 1). `[SRC:cognee/api/v1/add/add.py:L248-L251]` |
| `run_in_background` | bool | False | no | Start ingestion and return immediately. Stream inputs are first buffered in memory, and DLT orphan cleanup is skipped (upstream deletions need a successful foreground run). `[SRC:cognee/api/v1/add/add.py:L226-L229]` `[SRC:cognee/api/v1/add/add.py:L555-L567]` |
| `llm_config` | LLMConfig \| None | None | no | Per-call LLM provider override, applied inside the pipeline's dataset context. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L317-L324]` |
| `embedding_config` | EmbeddingConfig \| None | None | no | Per-call embedding provider override, applied the same way. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L317-L324]` |
| `data_cache` | bool | True | no | Route items through the incremental (cached) per-item path; either this or `incremental_loading` enables it, so both must be False to force full reprocessing. `[SRC:cognee/modules/pipelines/operations/run_tasks_data_item.py:L507]` `[SRC:cognee/modules/pipelines/operations/run_tasks_data_item.py:L521]` |
| `skip_connection_test` | bool | False | no | Skip the first-use LLM/embedding connection probes for this pipeline only (nothing is marked as checked). `COGNEE_SKIP_CONNECTION_TEST` is the process-wide switch. `[SRC:cognee/modules/pipelines/layers/setup_and_check_environment.py:L57-L78]` |
| `codegraph_config` | CodeGraphConfig \| None | None | no | Options for code repositories: `repo_credentials` (a token to clone private GitHub/GitLab URLs, passed to git only through environment config), `include_documents` (default True; False indexes the code graph only), `treat_as_repository` (default False; every item is a repository spec, e.g. a Bitbucket URL, an ssh remote or a source tree with no manifest). Any of the three resolves the repositories before `add()` returns and raises `CogneeValidationError` when `data` holds none. The keys `cognify()` reads are accepted and ignored. `[SRC:cognee/api/v1/add/add.py:L230-L247]` `[SRC:cognee/api/v1/add/add.py:L500-L530]` |
| `branch` | str \| None | None | no | Branch to clone for the GitHub/GitLab repository URL(s) in `data` instead of the remote's default; each branch gets its own clone. A missing branch raises `CodeRepositoryError`; raises `ValueError` while connected to a remote instance. `[SRC:cognee/api/v1/add/add.py:L255-L260]` `[SRC:cognee/api/v1/add/add.py:L374-L380]` |
| `reserved_run` | ReservedPipelineRun \| None | None | no | An add run recorded as started before this call (`reserve_pipeline_run`), which this call continues under the same run id and ownership lock (`remember()` uses it). It must be reserved for the dataset this call writes; raises `ValueError` while connected to a remote instance. `[SRC:cognee/api/v1/add/add.py:L261-L266]` `[SRC:cognee/api/v1/add/add.py:L369-L373]` |
| `**kwargs` | — | — | — | DLT options as bare keyword arguments (the `dlt_config` keys), handed to `resolve_dlt_sources`; any other key, such as `extraction_rules`, `tavily_config` or `soup_crawler_config`, is accepted and ignored (pass extraction rules through `preferred_loaders`). `[SRC:cognee/api/v1/add/add.py:L252-L254]` `[SRC:cognee/api/v1/add/add.py:L435]` `[SRC:cognee/tasks/ingestion/dlt_config.py:L68]` `[SRC:cognee/api/v1/add/add.py:L542-L548]` |

### Accepted data types

- **Text strings** — any string that is not a path, URL or connection string is stored as a text document. `[SRC:cognee/api/v1/add/add.py:L127-L128]`
- **Absolute file paths** — e.g., `"/path/to/document.pdf"`; folders are expanded, subfolders included. Paths are read with the server's own access, so API requests refuse them unless `ACCEPT_LOCAL_FILE_PATH=true`; the SDK and CLI accept them by default. `[SRC:cognee/api/v1/add/add.py:L94-L96]` `[SRC:cognee/api/v1/add/add.py:L129-L134]`
- **File URLs** — `"file:///absolute/path"`. `"file://relative/path"` is read as `/path`, so give a relative path without the scheme (one that names no existing file is stored as text). `[SRC:cognee/tasks/ingestion/save_data_item_to_storage.py:L161-L172]`
- **S3 paths** — `"s3://bucket-name/path/to/file.pdf"`.
- **HTTP(S) URLs** — fetched and ingested as a page. Every fetch passes an SSRF guard: `ALLOW_HTTP_REQUESTS` must allow outbound requests (unset, API requests are refused and SDK/CLI/MCP calls allowed; the refusal comes before any work starts, also with `run_in_background=True`), only `http`/`https` are accepted, and a host that resolves to a loopback, private, link-local (e.g. cloud metadata), reserved, multicast or unspecified address is refused with `SSRFProtectionError`. The scraping backend is Tavily (`TAVILY_API_KEY`), else Keenable (`KEENABLE_API_KEY`), else the built-in BeautifulSoup crawler (extraction rules). `[SRC:cognee/api/v1/add/add.py:L139-L143]` `[SRC:cognee/tasks/web_scraper/ssrf_protection.py:L13-L22]` `[SRC:cognee/tasks/web_scraper/ssrf_protection.py:L53]` `[SRC:cognee/tasks/web_scraper/utils.py:L57-L63]`
- **Code repository URLs** — `https://github.com/<owner>/<repo>`, a gitlab.com project, or any URL ending in `.git` is shallow-cloned and ingested as one code-repo item (plus the repo's documents) that cognify runs through the code graph pipeline. Needs `git` on PATH, and `ALLOW_HTTP_REQUESTS=true` on the server for API calls; `branch` clones a branch other than the remote's default. `[SRC:cognee/api/v1/add/add.py:L144-L150]`
- **File uploads** — FastAPI `UploadFile` objects (what `POST /api/v1/add` hands in), each stored under its upload filename. Plain open file objects (`open(path, "rb")`, `BytesIO`) are not accepted: pass the file's path instead. `[SRC:cognee/api/v1/add/add.py:L135-L138]`
- **Database connection strings** — `"postgresql://..."`, `"mysql://..."`, `"sqlite:///path/to/file.db"` and the other schemes in `create_dlt_source.DB_CONNECTION_PATTERNS` are read through dlt (`dlt_config["query"]` filters one table). The SDK, CLI and MCP server ingest a database by default; the API server refuses it (422 `DatabaseIngestionDisabled`) unless `ALLOW_DATABASE_INGESTION=true`, and `false` refuses it everywhere. `[SRC:cognee/api/v1/add/add.py:L151-L163]`
- **DLT DataItems** — from `cognee.tasks.ingestion.data_item.DataItem`, including dlt resources that are automatically expanded by `resolve_dlt_sources`.
- **Lists** — any mix of the above.

### Supported file formats (auto-detected)

| Type | Extensions | Processing |
|---|---|---|
| Text | `.txt`, `.md` | direct read |
| CSV | `.csv` | read through dlt as table rows |
| PDFs | `.pdf` | pypdf |
| Images | `.png`, `.jpg`, `.jpeg` | described by the configured LLM's vision model |
| Audio | `.mp3`, `.wav` | transcribed by the configured LLM provider |
| Source code | `.py`, `.js`, `.ts`, etc. | stored as code; cognify builds a code graph from it without an LLM (`preferred_loaders=["text_loader"]` treats one as a plain document) |
| Office docs | `.docx`, `.pptx` | with the `docs` or `docling` extra |

`[SRC:cognee/api/v1/add/add.py:L166-L174]` `[SRC:cognee/infrastructure/loaders/external/pypdf_loader.py:L12]`

### Return value

A single `PipelineRunInfo` (`status`, `pipeline_run_id`, `dataset_id`, `dataset_name`, `payload`, `data_ingestion_info`, plus the computed `data_ids`: the id of every item this call stored or found already present, `None` with `run_in_background=True`; the `PipelineRunErrored` subclass adds `error_class` and `error_message`). The executor's one-entry `{dataset_id: PipelineRunInfo}` dict is unwrapped because `add` always processes one dataset; in background mode this is the initial run info. While connected to a remote instance via `serve()`, `add` sends only `data`, `dataset_name` and the code-graph options, and returns the server's response wrapped in a `SimpleNamespace`. `[AST:cognee/modules/pipelines/models/PipelineRunInfo.py:L35]` `[SRC:cognee/modules/pipelines/models/PipelineRunInfo.py:L56-L73]` `[SRC:cognee/modules/pipelines/models/PipelineRunInfo.py:L97-L105]` `[SRC:cognee/api/v1/add/add.py:L273-L279]` `[SRC:cognee/api/v1/add/add.py:L591-L594]` `[SRC:cognee/api/v1/add/add.py:L362-L390]`

### Internal flow

1. Validate `codegraph_config`, then route to the remote instance when connected via `serve()` (`get_remote_client`); `reserved_run` and `branch` raise there.
2. Check the `branch` name before anything is written (`check_branch_name`).
3. Refuse URLs up front when outbound HTTP is disabled (`require_http_requests_allowed_for`).
4. Screen caller strings that name server paths (`screen_server_paths`), or, with `treat_as_repository`, check access to the declared repositories.
5. Merge `preferred_loaders` into one mapping and fold the DLT options into the CSV loader's entry (`resolve_dlt_options`, `with_csv_loader_options`).
6. Validate the provider config for the embedding side only (`validate_provider_config(needs_llm=False)`).
7. Setup databases (`setup()`).
8. Bring an existing database to the current migration head (`run_migrations_and_block`).
9. Resolve authorized dataset for the user (`resolve_authorized_user_dataset`).
10. When a `codegraph_config` option asks for it, resolve the repositories now (`resolve_data_directories` with the options), raising `CogneeValidationError` if `data` holds none.
11. Expand DLT resources and connection strings (CSV files wait for their loader in step 14) into standard DataItems (`resolve_dlt_sources`, which also returns a deferred `orphan_cleanup`).
12. Refuse the whole request if any input changes a document the dataset already holds (`refuse_changed_existing_documents` → `DocumentUpdateRequiredError`).
13. When `run_in_background=True`, drop the DLT orphan cleanup and buffer stream inputs in memory.
14. Run the `add_pipeline` with tasks: `resolve_data_directories` (with `branch`) → `ingest_data`.
15. After a successful foreground run only, run the DLT orphan cleanup.

Provenance: `[SRC:cognee/api/v1/add/add.py:L362-L613]` `[AST:cognee/api/v1/exceptions/exceptions.py:L97]`

## cognee.cognify

### Signature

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
)
```

Provenance: `[AST:cognee/api/v1/cognify/cognify.py:L414]`

### Key parameters

| Param | Type | Default | Description |
|---|---|---|---|
| `datasets` | str \| list[str] \| list[UUID] \| None | None | Datasets to process, each in its own run. `None` → every dataset the user may write to. `[SRC:cognee/api/v1/cognify/cognify.py:L499-L502]` |
| `user` | User | None | Auth context. Uses default user if None. |
| `graph_model` | type[BaseModel] \| dict[str, Any] \| None | `KnowledgeGraph` | Custom graph schema (domain-specific models, e.g., `ScientificPaper`); `None` also means `KnowledgeGraph`. A JSON schema dict (the form `POST /cognify` takes) is built into a class before anything runs; one that cannot be built raises `CogneeValidationError`. `[SRC:cognee/api/v1/cognify/cognify.py:L508-L513]` `[SRC:cognee/api/v1/cognify/cognify.py:L758-L760]` |
| `chunker` | Class \| None | None (→ `DEFAULT_CHUNKER`, `TextChunker` when unset) | Chunking strategy. `TextChunker` is paragraph-based (default). `LangchainChunker` is recursive character splitter. `[SRC:cognee/api/v1/cognify/cognify.py:L514-L518]` `[SRC:cognee/modules/chunking/chunker_registry.py:L120-L136]` |
| `chunk_size` | int \| None | None | Max tokens per chunk. Auto-calculated if None (roughly `min(embedding max tokens, llm_max_completion_tokens // 2)`). An explicit value above the embedding model's input limit (or `EMBEDDING_MAX_COMPLETION_TOKENS` when lower) is lowered to that limit with a warning; a negative value raises `ValueError`. `[SRC:cognee/infrastructure/llm/utils.py:L38-L41]` `[SRC:cognee/infrastructure/llm/utils.py:L51-L74]` |
| `chunks_per_batch` | int \| None | None (→ configured `chunks_per_batch` (`CHUNKS_PER_BATCH`), else 2000; 100 on the DLT route) | Chunks per processing batch. `[SRC:cognee/modules/cognify/chunking_tasks.py:L15-L24]` `[SRC:cognee/api/v1/cognify/cognify.py:L1356-L1362]` |
| `config` | Config | None | Ontology config: `{"ontology_config": {"ontology_resolver": ..., "ontology_mode": ..., "authoritative_sources": ...}}`; None uses the ontology the environment configures. See "Ontology config" below. `[SRC:cognee/api/v1/cognify/cognify.py:L504-L507]` `[SRC:cognee/modules/ontology/get_default_ontology_resolver.py:L38-L42]` `[SRC:cognee/modules/ontology/get_default_ontology_resolver.py:L65-L68]` |
| `vector_db_config` | dict \| None | None | Per-call vector DB override. |
| `graph_db_config` | dict \| None | None | Per-call graph DB override. |
| `run_in_background` | bool | False | Start the runs and return at once; track each by its `pipeline_run_id`. A failure after a run has started lands on its run record instead of raising; setup failures (e.g. no write permission on a named dataset) still raise. `[SRC:cognee/api/v1/cognify/cognify.py:L529-L535]` |
| `incremental_loading` | bool | True | Skip data items the pipeline already processed. `[SRC:cognee/modules/pipelines/operations/run_tasks_data_item.py:L155]` |
| `custom_prompt` | str \| None | None | Overrides default extraction prompts. Ignored (with a warning) by the `gliner_demo` extractor. `[SRC:cognee/api/v1/cognify/cognify.py:L225-L226]` |
| `data_per_batch` | int | 20 | How many data items run concurrently in this process. `[SRC:cognee/api/v1/cognify/cognify.py:L540]` |
| `llm_config` | LLMConfig \| None | None | Per-call LLM provider override, applied inside the pipeline's dataset context. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L317-L324]` |
| `embedding_config` | EmbeddingConfig \| None | None | Per-call embedding provider override. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L317-L324]` |
| `data_cache` | bool | True | Incremental (cached) per-item processing; either this or `incremental_loading` enables it. `[SRC:cognee/modules/pipelines/operations/run_tasks_data_item.py:L521]` |
| `dry_run` | bool | False | Return a `DryRunEstimate` (stage-level LLM token and rough cost estimate over all data in the selected datasets) without LLM calls or graph writes. Not supported with the `gliner_demo` extractor, `data`, `reserved_run`, or a remote instance. `[SRC:cognee/api/v1/cognify/cognify.py:L556-L558]` `[SRC:cognee/api/v1/cognify/cognify.py:L769-L773]` `[SRC:cognee/api/v1/cognify/cognify.py:L782-L786]` `[SRC:cognee/api/v1/cognify/cognify.py:L821-L825]` `[SRC:cognee/api/v1/cognify/cognify.py:L894-L905]` |
| `raise_on_error` | bool | True | Raise `CognifyFailedError` when a foreground run errors, and `AfterRunHookError` when the step after a completed run fails (see "Return value"). `[SRC:cognee/api/v1/cognify/cognify.py:L545-L551]` |
| `chunk_attachment` | Literal["direct", "all"] \| None | None (same as `"direct"`) | How widely each chunk links into the graph extracted from it; `"all"` links the chunk to every stored node reachable from the extracted root. Requires a custom `DataPoint` `graph_model`; raises `ValueError` with `KnowledgeGraph` (or any non-`DataPoint` model) or on a remote instance; permitted with `dry_run=True`. `[SRC:cognee/api/v1/cognify/cognify.py:L559-L573]` `[SRC:cognee/api/v1/cognify/cognify.py:L788-L799]` `[SRC:cognee/api/v1/cognify/cognify.py:L816-L820]` |
| `extractor` | Literal["llm", "gliner_demo", "gliner"] \| None | None (→ `GRAPH_EXTRACTOR`, default `"auto"`) | Which implementation fills the extract-and-summarize step. `"auto"` picks `"llm"` with a usable LLM key and `"gliner_demo"` without; `"gliner"` is an alias of `"gliner_demo"`. `gliner_demo` builds the generic `KnowledgeGraph` with the local GLiNER demo model (no LLM call for extraction or summaries) and raises `ValueError` with a custom `graph_model`, `dry_run=True` or extra `**kwargs`; any explicit `extractor` raises on a remote instance. `[SRC:cognee/api/v1/cognify/cognify.py:L574-L585]` `[SRC:cognee/api/v1/cognify/cognify.py:L826-L832]` `[SRC:cognee/modules/cognify/config.py:L135-L137]` `[SRC:cognee/api/v1/cognify/cognify.py:L782-L786]` `[SRC:cognee/api/v1/cognify/cognify.py:L214-L230]` |
| `ontology_file_path` | str \| None | None | Path, or comma-separated paths, to the ontology used for extraction schema planning and graph integration. Wins over `config` and the environment; raises on a remote instance. `[SRC:cognee/api/v1/cognify/cognify.py:L519-L520]` `[SRC:cognee/modules/ontology/get_default_ontology_resolver.py:L31-L37]` `[SRC:cognee/api/v1/cognify/cognify.py:L845-L851]` |
| `codegraph_config` | CodeGraphConfig \| None | None | Options for the CODE and CODE_REPO routes: `batch_size` (nodes per snapshot batch and per graph write, default 2000) and `index_vectors` (default False; True embeds the code facts the run writes so completion search types can reach the code; only new or changed facts get vectors). The keys `add()` reads are accepted and ignored. `[SRC:cognee/api/v1/cognify/cognify.py:L586-L601]` `[SRC:cognee/api/v1/cognify/cognify.py:L750-L752]` |
| `summary_method` | Literal["llm", "from_extraction"] \| None | None (→ `SUMMARY_METHOD`, default `"from_extraction"`) | How each chunk's summary is written: `"llm"` makes one LLM call per chunk; `"from_extraction"` joins the chunk's extracted types and relation texts with no LLM call (a chunk with no relations gets no summary). Raises on a remote instance. `[SRC:cognee/api/v1/cognify/cognify.py:L602-L607]` `[SRC:cognee/modules/cognify/config.py:L18-L22]` |
| `early_chunk_indexing` | bool \| None | None (→ `EARLY_CHUNK_INDEXING`, on by default) | Run the `indexing_pipeline` (chunk, store and embed the chunks, no LLM call) before the cognify pipeline, so chunk-based searches answer while entities are still being extracted; the cognify run then does not embed those chunks again. Raises on a remote instance. `[SRC:cognee/api/v1/cognify/cognify.py:L608-L616]` `[SRC:cognee/modules/cognify/config.py:L33-L38]` |
| `data_item_executor` | DataItemExecutor \| None | None | An executor that may run this call's data items in other processes, for this call only (it comes before one registered with `set_data_item_executor`); each process applies `data_per_batch`. Raises on a remote instance. `[SRC:cognee/api/v1/cognify/cognify.py:L617-L623]` |
| `data` | list[Data \| UUID] \| None | None | Data rows of one dataset, or their ids, to process instead of every row in it; `datasets` must name that one dataset (else `ValueError`). An empty list raises `ValueError`, an id naming no row of the dataset raises `CogneeValidationError`, and `dry_run=True` or a remote instance raises. `[SRC:cognee/api/v1/cognify/cognify.py:L624-L640]` `[SRC:cognee/api/v1/cognify/cognify.py:L762-L770]` |
| `reserved_run` | ReservedPipelineRun \| None | None | A cognify run recorded as started before this call (`reserve_pipeline_run`), which the dataset's run continues under the same run id and ownership lock (`remember()` uses it). Pass that run's dataset alone in `datasets`; raises with `dry_run=True` or on a remote instance. `[SRC:cognee/api/v1/cognify/cognify.py:L641-L647]` `[SRC:cognee/api/v1/cognify/cognify.py:L772-L773]` |
| `**kwargs` | — | — | Forwarded to the `extract_graph_and_summarize` task on the LLM route; `extractor="gliner_demo"` rejects any. `[SRC:cognee/api/v1/cognify/cognify.py:L270-L282]` `[SRC:cognee/api/v1/cognify/cognify.py:L1254-L1263]` `[SRC:cognee/api/v1/cognify/cognify.py:L648-L649]` |

**Removed parameters**: `functional_relationships` is gone (passing it raises `TypeError`; `improve()` reviews conflicts by default), and `temporal_cognify` is deprecated and ignored: it is dropped from `**kwargs` with a `DeprecationWarning` and the default pipeline runs (see "Temporal pipeline" below). `[SRC:cognee/api/v1/cognify/cognify.py:L740-L748]` `[SRC:cognee/api/v1/cognify/cognify.py:L84-L97]`

### Default tasks

Built by the async `get_default_tasks(user=..., graph_model=..., chunker=..., chunk_size=..., config=..., custom_prompt=..., chunks_per_batch=..., chunk_attachment=..., summary_method=..., early_chunk_indexing=..., **kwargs) -> list[Task]` (await it). `cognee/api/v1/cognify/__init__.py` re-exports only `cognify`, so import it with `from cognee.api.v1.cognify.cognify import get_default_tasks` to compose a custom cognify pipeline. `[AST:cognee/api/v1/cognify/cognify.py:L1214]` `[SRC:cognee/api/v1/cognify/__init__.py:L1]` `[SRC:examples/demos/custom_pipelines/custom_cognify_pipeline_example.py:L66-L68]`

Each step is a `Task`: its keyword arguments other than the `Task` options (`task_config`, `batch_size`, `enriches`, `needs_llm`) are bound to the task function, and the runner passes the previous step's output (the input data, for the first step) as the function's first argument (`data_documents`, `documents`, `data_chunks`, `data_points`).

1. `Task(classify_documents, needs_llm=False)`
2. `Task(extract_chunks_from_documents, max_chunk_size=max_chunk_size, chunker=chunker, temporal_hints=True, needs_llm=False)` — steps 1 and 2 come from `build_chunking_tasks`, which the indexing pipeline shares, so both runs cut the same chunks
3. `Task(find_indexed_chunks, task_config={"batch_size": chunks_per_batch}, needs_llm=False)` — only with `early_chunk_indexing` (on by default): finds the chunks the indexing run already stored, so they are not embedded again
4. `Task(extract_graph_and_summarize, graph_model=graph_model, config=config, custom_prompt=custom_prompt, chunk_attachment=chunk_attachment, summary_method=summary_method, task_config={"batch_size": chunks_per_batch}, **kwargs)` — graph extraction and per-chunk summaries in one step
5. `Task(add_data_points, task_config={"batch_size": chunks_per_batch}, needs_llm=False)`

The provenance ledger (`PROVENANCE_TRACKING`, off by default) is no longer a task: `add_data_points` records it at the storage seam. Contradiction detection is no longer part of the list either (a set `CONTRADICTION_DETECTION` is ignored with a warning; `improve()` reviews conflicts), and neither is `resolve_temporal_contradictions`.

Provenance: `[SRC:cognee/api/v1/cognify/cognify.py:L1214-L1274]` `[SRC:cognee/modules/cognify/chunking_tasks.py:L27-L48]` `[SRC:cognee/modules/cognify/config.py:L39-L41]` `[SRC:cognee/modules/cognify/config.py:L89-L99]` `[SRC:cognee/modules/pipelines/tasks/task.py:L258-L271]` `[SRC:cognee/modules/pipelines/tasks/task.py:L325-L334]` `[SRC:cognee/modules/pipelines/operations/run_tasks_base.py:L295]` `[SRC:cognee/tasks/documents/classify_documents.py:L135]` `[SRC:cognee/tasks/documents/extract_chunks_from_documents.py:L38-L43]` `[SRC:cognee/tasks/storage/find_indexed_chunks.py:L132]` `[SRC:cognee/tasks/graph/extract_graph_and_summarize.py:L15-L25]` `[SRC:cognee/tasks/storage/add_data_points.py:L91-L101]` `[SRC:cognee/tasks/storage/add_data_points.py:L472-L476]`

**Indexing run first**: unless `early_chunk_indexing` is off, each dataset first runs `indexing_pipeline` with `get_indexing_tasks` (classify → chunk → `index_chunks_for_search`, no LLM), so `CHUNKS`, `CHUNKS_LEXICAL`, `RAG_COMPLETION` and `HYBRID_COMPLETION` answer before entities are extracted. Only standard-routed items go through it. `[SRC:cognee/api/v1/cognify/cognify.py:L472-L480]` `[SRC:cognee/api/v1/cognify/cognify.py:L988-L997]` `[SRC:cognee/api/v1/cognify/cognify.py:L1277-L1302]`

With `extractor="gliner_demo"`, `get_gliner_demo_tasks` builds the standard-route list instead: a GLiNER schema step is added after classification and the GLiNER demo extraction task takes the place of step 4. `[SRC:cognee/api/v1/cognify/cognify.py:L255-L268]` `[SRC:cognee/tasks/graph/gliner_demo/tasks.py:L437-L456]`

**Per-item routing**: each data item runs the task list of its route — `STANDARD` (the list above), `DLT_SOURCE` (`get_dlt_tasks`: `classify_documents` → `purge_stale_dlt_source_artifacts` → `extract_chunks_from_documents` → `add_data_points` → `extract_dlt_source_edges`, no LLM), `CODE` (`get_code_file_tasks(...)`) and `CODE_REPO` (`get_code_repo_tasks(...)`), the last two given `codegraph_config`'s `batch_size` and `index_vectors`. `[SRC:cognee/api/v1/cognify/cognify.py:L971-L983]` `[AST:cognee/api/v1/cognify/cognify.py:L1305]` `[SRC:cognee/api/v1/cognify/cognify.py:L1325-L1353]` `[SRC:cognee/modules/cognify/routing.py:L23-L29]`

### Temporal pipeline (when `temporal_cognify=True`)

Removed: `temporal_cognify` is deprecated and ignored (1.6.2 was the last release in which it built the event graph). Any value runs the default pipeline and emits a `DeprecationWarning`. cognify now extracts dates as `Timestamp` nodes by default, and `SearchType.TEMPORAL` reranks by them. A dataset built with `temporal_cognify=True` holds `Event` nodes that current code no longer indexes; rebuild it with `forget(dataset=..., memory_only=True)`, which also deletes the dataset's sessions `[SRC:cognee/api/v1/forget/forget.py:L474-L476]`, and then `cognify()`. If that `forget()` raises, repeat it before `cognify()`: it deletes the graph first and clears the completed status last, and while that status stands `cognify()` skips the documents. `[SRC:cognee/api/v1/forget/forget.py:L518-L571]`

Provenance: `[SRC:cognee/api/v1/cognify/cognify.py:L72-L97]` `[SRC:cognee/api/v1/cognify/cognify.py:L748]`

### Ontology config

The resolver is chosen in this order: an explicit `ontology_file_path` (rdflib resolver, fuzzy matching); else, when `config` is given, its `ontology_config["ontology_resolver"]` (None if absent); else the environment, when `ontology_file_path`, `ontology_resolver` and `matching_strategy` are all set (the last two default to `rdflib` / `fuzzy`). With nothing configured the resolver is None — there is no `get_default_ontology_resolver()` fallback. The ontology mode (`ONTOLOGY_MODE`: `annotate` by default, or `strict`) is applied, a per-call `ontology_mode` in `config` winning; strict mode fails before any pipeline work when the environment's ontology is empty. The authoritative-source map is resolved the same way: a per-call `authoritative_sources` key first (`{}` means none), else the environment.

Provenance: `[SRC:cognee/api/v1/cognify/cognify.py:L285-L298]` `[SRC:cognee/modules/ontology/get_default_ontology_resolver.py:L21-L87]` `[SRC:cognee/modules/ontology/ontology_env_config.py:L12-L13]` `[SRC:cognee/modules/ontology/ontology_env_config.py:L94-L97]`

### Return value

- **Blocking mode**: `dict` mapping `dataset_id → PipelineRunInfo` of the cognify run (`data_ingestion_info` holds one entry per data item the run covered, `data_ids` their ids). With `raise_on_error=True` (default), an errored run raises `CognifyFailedError` (checked by `raise_if_cognify_errored(result)`), a run-level exception is wrapped in `CognifyFailedError` too (typed cognee API errors such as `PermissionDeniedError` pass through unchanged), and a failed step after a completed run (document structure pass, vector store compaction) raises `AfterRunHookError`. Pass `raise_on_error=False` to get back the dict containing `PipelineRunErrored`, or the completed run with `after_run_error` set (and the raw exception on the run-level path). A failing data item takes that path too: its own error is raised, unless `RAISE_INCREMENTAL_LOADING_ERRORS=false` is set and `incremental_loading` or `data_cache` is on (the default). `[SRC:cognee/modules/pipelines/operations/run_tasks_data_item.py:L300-L301]` `[SRC:cognee/modules/pipelines/layers/pipeline_execution_mode.py:L30-L69]` `[SRC:cognee/api/v1/cognify/cognify.py:L1166-L1199]` `[SRC:cognee/api/v1/cognify/cognify.py:L651-L666]` `[AST:cognee/api/v1/cognify/cognify.py:L121]` `[AST:cognee/modules/pipelines/exceptions/exceptions.py:L23]` `[SRC:cognee/modules/pipelines/exceptions/exceptions.py:L101]` `[SRC:cognee/modules/pipelines/models/PipelineRunInfo.py:L84-L90]`
- **Background mode**: `dict` mapping `dataset_id → initial PipelineRunInfo` (payload stripped) — track via `pipeline_run_id`. Errors are not raised; they land on the run record. With `datasets=None` and no dataset the user may write to, the dict is empty. `[SRC:cognee/api/v1/cognify/cognify.py:L1192-L1199]` `[SRC:cognee/modules/pipelines/layers/pipeline_execution_mode.py:L72-L93]` `[SRC:cognee/modules/pipelines/layers/pipeline_execution_mode.py:L134-L146]` `[SRC:cognee/api/v1/cognify/cognify.py:L529-L535]`
- **`dry_run=True`**: a `DryRunEstimate`. `[SRC:cognee/modules/cognify/estimator.py:L107]`

## cognee.search

### Signature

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
    # only_context / verbose inspect retriever-specific shapes. Pin query_type:
    # unspecified hybrid may defer to GRAPH_COMPLETION, and this return value
    # does not include the effective type.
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

Provenance: `[AST:cognee/api/v1/search/search.py:L45]`

### Key parameters

| Param | Type | Default | Description |
|---|---|---|---|
| `query_text` | str | — | The natural-language question or query. Required. |
| `query_type` | SearchType | `HYBRID_COMPLETION` | See Key Types in SKILL.md for full list. Hybrid (document passages plus entity neighbourhoods, then LLM completion) defers to `GRAPH_COMPLETION`, with only a logged warning, for a custom `node_type`, `neighborhood_depth`, `feedback_influence > 0`, or when neither the `DocumentChunk_text` nor the `DltRow_text` collection exists; `node_name` with `node_type=None` raises `QueryValidationError` on every type. Results do not name the type that ran, so pin `query_type` when the result shape matters. The deprecated `TRIPLET_COMPLETION` runs as `GRAPH_COMPLETION` with a `FutureWarning`. `[SRC:cognee/api/v1/search/search.py:L115-L120]` `[SRC:cognee/modules/search/methods/hybrid_deferral.py:L28-L76]` `[SRC:cognee/modules/search/methods/get_retriever_output.py:L60-L67]` `[SRC:cognee/api/v1/search/search.py:L57-L59]` `[SRC:cognee/api/v1/search/search.py:L192-L193]` |
| `user` | User \| None | None | Auth context. Uses the default user if None. `[SRC:cognee/api/v1/search/search.py:L454-L456]` |
| `datasets` | list[str] \| str \| None | None | Dataset names to search. `None` searches every readable dataset (routed, see "ENABLE_BACKEND_ACCESS_CONTROL behavior"). `[SRC:cognee/api/v1/search/search.py:L197-L200]` |
| `dataset_ids` | list[UUID] \| UUID \| None | None | Same but with UUIDs. Takes precedence over `datasets`; an id the user cannot read raises `PermissionDeniedError`. `[SRC:cognee/api/v1/search/search.py:L202-L203]` |
| `system_prompt_path` | str | `"answer_simple_question.txt"` | Prompt template file for completion types. |
| `system_prompt` | str \| None | None | Inline system prompt; overrides `system_prompt_path`. `[SRC:cognee/modules/search/methods/search.py:L107-L108]` |
| `top_k` | int | 15 | Max results, applied per dataset. `HYBRID_COMPLETION` gives `top_k` to each of its lanes (chunks, entities, facts) unless the `chunks_top_k`, `entities_top_k` or `facts_top_k` key in `retriever_specific_config` sizes that lane. `top_k <= 0` raises `QueryValidationError`. `[SRC:cognee/api/v1/search/search.py:L342-L345]` `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L119-L123]` `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L140]` `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L100-L102]` |
| `node_type` | type \| None | NodeSet | What the names in `node_name` are: `NodeSet` (the default) means node-set tags; any other graph node type means the named nodes of that type and their one-hop neighbours. `[SRC:cognee/api/v1/search/search.py:L213-L215]` |
| `node_name` | list[str] \| None | None | Names of nodes/node_sets to include. A search type that cannot apply the scope raises `QueryValidationError`, and so does `node_name` with `node_type=None`. `[SRC:cognee/api/v1/search/search.py:L217-L225]` `[SRC:cognee/modules/search/methods/node_name_scope.py:L58-L68]` `[SRC:cognee/modules/search/methods/node_name_scope.py:L86-L102]` |
| `node_name_filter_operator` | str | `"OR"` | `"OR"` or `"AND"` (case-insensitive) — otherwise raises `CogneeValidationError`. `[SRC:cognee/api/v1/search/search.py:L446-L452]` |
| `only_context` | bool | False | Skip the final LLM answer; some types still call the LLM before it ([which](full-api-reference.md#cogneesearch--query-the-knowledge-graph)). For completion types the result is the user prompt the LLM would receive (conversation history, then the question plus context through the retriever's template, then session guidance); the system prompt comes back as `system_prompt_result` under `verbose=True`. Raw context is returned only when no prompt was built. `[SRC:cognee/modules/search/methods/search.py:L117-L124]` `[SRC:cognee/modules/search/models/SearchResultPayload.py:L141-L142]` |
| `session_id` | str \| None | None | Conversation session whose history is added to the completion context and that receives the QA entry; `None` uses the default session, and an empty or blank value means `None`. Passed to most completion retrievers, including `HYBRID_COMPLETION`, `GRAPH_COMPLETION_COT`, `TEMPORAL`, `SUMMARIES`, `CYPHER` and `AGENTIC_COMPLETION`. `[SRC:cognee/api/v1/search/search.py:L237-L240]` `[SRC:cognee/modules/search/methods/search.py:L125-L127]` `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L121-L401]` `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L443]` |
| `wide_search_top_k` | int \| None | None | Initial candidate pool before ranking for graph-completion retrievers; the graph retriever applies 100 when None. Any explicit value with `HYBRID_COMPLETION` raises `CogneeValidationError(name="InvalidHybridSearchConfig")` — set `query_type=GRAPH_COMPLETION` to use it. `[SRC:cognee/modules/retrieval/graph_completion_retriever.py:L111]` `[SRC:cognee/modules/search/methods/hybrid_deferral.py:L14-L25]` |
| `triplet_distance_penalty` | float \| None | None | Graph retrieval ranking penalty; the graph retriever applies 6.5 when None. Rejected on `HYBRID_COMPLETION` like `wide_search_top_k`. `[SRC:cognee/modules/retrieval/graph_completion_retriever.py:L115-L117]` |
| `feedback_influence` | float | `get_base_config().default_feedback_influence` | Weight of feedback signals in ranking. The default comes from env `DEFAULT_FEEDBACK_INFLUENCE` (default `"0.0"`), read once at import. Any value > 0 makes `HYBRID_COMPLETION` defer to `GRAPH_COMPLETION`. `[SRC:cognee/base_config.py:L40]` `[SRC:cognee/modules/search/methods/hybrid_deferral.py:L47-L48]` |
| `verbose` | bool | False | Return `{text_result, context_result, objects_result, user_prompt_result, system_prompt_result, evidence}` per entry instead of the raw answer. A per-dataset entry gains an `error` key when that dataset could not be searched. `[SRC:cognee/modules/search/methods/search.py:L867-L885]` `[SRC:cognee/modules/search/methods/search.py:L891-L905]` |
| `retriever_specific_config` | dict \| None | None | Per-retriever options (e.g., `response_model` for typed output, `max_iter` for COT, `context_extension_rounds` for context extension, hybrid lane `top_k` keys). |
| `neighborhood_depth` | int \| None | None | Graph neighbourhood expansion depth; must be a positive int (`InvalidNeighborhoodDepth`). Setting it defers hybrid to `GRAPH_COMPLETION`. `[SRC:cognee/api/v1/search/search.py:L353-L359]` `[SRC:cognee/modules/search/methods/hybrid_deferral.py:L44-L45]` |
| `neighborhood_seed_top_k` | int \| None | None | Seeds for neighbourhood expansion; must be a positive int (`InvalidNeighborhoodSeedTopK`). `[SRC:cognee/api/v1/search/search.py:L360-L366]` |
| `skills` | list[str \| Skill] \| None | None | Skill names or `Skill` objects to load into the agentic retriever; `AGENTIC_COMPLETION` only. `[SRC:cognee/api/v1/search/search.py:L300]` |
| `tools` | list[str] \| None | None | Whitelist of tool names for the agentic retriever; `AGENTIC_COMPLETION` only. `[SRC:cognee/api/v1/search/search.py:L301-L302]` |
| `max_iter` | int \| None | None | Max agentic tool-call iterations before a final answer (`AGENTIC_COMPLETION`; retriever default 6); must be a positive int. It is merged into `retriever_specific_config["max_iter"]`, which `GRAPH_COMPLETION_COT` also reads. `[SRC:cognee/api/v1/search/search.py:L367-L371]` `[SRC:cognee/api/v1/search/search.py:L509-L513]` `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L427]` `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L284]` |
| `include_references` | bool | False | Attach structured `EvidenceReference` objects (edge evidence, source chunks) to completions that support them. `[SRC:cognee/modules/search/methods/search.py:L140-L141]` |
| `llm_config` | LLMConfig \| None | None | Per-call LLM provider override applied inside each dataset context. `[SRC:cognee/modules/search/methods/search.py:L142-L143]` |
| `embedding_config` | EmbeddingConfig \| None | None | Per-call embedding provider override, same scope. |
| `code_query` | dict[str, Any] \| None | None | Structured deterministic `CODE` operation and arguments (`query_facts`, `explore` (default), `traverse`, `find_path`, `impact_analysis`, `insights`, `architecture`, `delta`, and the agent navigation operations `capabilities`, `search`, `neighbors`, `subgraph`, `flows`, `hubs`, `ask`; add `"diagram": "mermaid"` or `"dot"`, except for `search`, `ask`, `flows`, `hubs` and `capabilities`); requires `query_type=SearchType.CODE`. Rejections raise `CodeSearchValidationError`. `[SRC:cognee/api/v1/search/search.py:L279-L298]` `[SRC:cognee/modules/retrieval/code_retriever.py:L90-L108]` `[SRC:cognee/modules/retrieval/code_retriever.py:L1423]` |
| `max_routed_datasets` | int \| None | None | How many datasets a search that names no dataset is routed to, for this call only (positive integer, else `CogneeValidationError`); `None` uses `DATASET_ROUTING_TOP_K` (default 3). Raises together with `datasets` / `dataset_ids`; no effect where routing does not run (`CODE`, access control off, a single readable dataset). `[SRC:cognee/api/v1/search/search.py:L306-L309]` `[SRC:cognee/modules/search/dataset_routing/config.py:L68-L89]` `[SRC:cognee/modules/search/dataset_routing/config.py:L25]` |

### Result shapes by search type

Shapes below are for `verbose=False`. "LLM answer" is a one-element list that holds the answer: `str`, or the `response_model` type, which `GRAPH_SUMMARY_COMPLETION` and `AGENTIC_COMPLETION` ignore (`BROAD` can too). When retrieval finds nothing, no answer is written (`AGENTIC_COMPLETION` answers anyway): `GRAPH_COMPLETION` then returns `[]`, and the default `HYBRID_COMPLETION` a dict of empty lanes. `[SRC:cognee/modules/retrieval/graph_completion_retriever.py:L473]` `[SRC:cognee/modules/retrieval/graph_completion_retriever.py:L516-L522]` `[SRC:cognee/modules/search/models/SearchResultPayload.py:L141-L148]` Under `only_context=True`, completion types return the rendered user prompt instead (see above).

| SearchType | Return shape |
|---|---|
| `HYBRID_COMPLETION` (default) | LLM answer from document passages plus entity neighbourhoods (or the `GRAPH_COMPLETION` shape when it defers). `[SRC:cognee/api/v1/search/search.py:L115-L120]` |
| `HYBRID_COMPLETION_DECOMPOSITION` | LLM answer after hybrid retrieval of the sub-queries an LLM splits the question into; it never defers, so a request hybrid cannot serve raises `QueryValidationError`. `[SRC:cognee/modules/search/types/SearchType.py:L31-L34]` `[SRC:cognee/modules/search/methods/get_retriever_output.py:L50-L59]` |
| `GRAPH_COMPLETION` | LLM answer from graph context. `[SRC:cognee/modules/retrieval/graph_completion_retriever.py:L473]` |
| `RAG_COMPLETION` | LLM answer from document chunks, without graph structure. `[SRC:cognee/api/v1/search/search.py:L130-L134]` |
| `TRIPLET_COMPLETION` | Deprecated: triplet embeddings were removed, so it runs as `GRAPH_COMPLETION` (same shape) with a `FutureWarning`. `[SRC:cognee/modules/search/types/SearchType.py:L106-L114]` `[SRC:cognee/api/v1/search/search.py:L192-L193]` |
| `GRAPH_COMPLETION_COT` | LLM answer after chain-of-thought validation/follow-up rounds (`max_iter`, default 4). `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L284]` |
| `GRAPH_COMPLETION_CONTEXT_EXTENSION` | LLM answer after context-extension rounds (`context_extension_rounds`, default 4). `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L316-L318]` |
| `GRAPH_COMPLETION_DECOMPOSITION` | LLM answer over decomposed sub-queries (`decomposition_mode`, default `"answer_per_subquery"`). `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L266-L268]` |
| `GRAPH_SUMMARY_COMPLETION` | LLM answer over summarized graph context. `[SRC:cognee/modules/retrieval/graph_summary_completion_retriever.py:L7-L13]` |
| `CHUNKS` | list of dicts: the chunk payload in the vector store (`id`, `text`, `chunk_index`, `document_id`, `document_name`, ...; no `chunk_size` or `cut_type`, which the `CHUNKS_LEXICAL` payloads have) plus `score` (raw backend distance, lower is better). Honors `node_name` and `node_name_filter_operator`. `[SRC:cognee/infrastructure/databases/vector/lancedb/LanceDBAdapter.py:L2097-L2119]` `[SRC:cognee/infrastructure/databases/vector/lancedb/LanceDBAdapter.py:L737-L740]` `[SRC:cognee/modules/retrieval/chunks_retriever.py:L83-L93]` `[SRC:cognee/modules/retrieval/chunks_retriever.py:L140-L158]` |
| `SUMMARIES` | list of dicts: the stored summary payload (`id`, `text`, ...) plus `score` (raw vector-backend distance, lower is a better match). `[SRC:cognee/tasks/summarization/models.py:L35]` `[SRC:cognee/modules/retrieval/summaries_retriever.py:L117-L126]` |
| `CHUNKS_LEXICAL` | ranked text chunk payloads (dicts without a `score` key). `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L395]` `[SRC:cognee/modules/retrieval/lexical_retriever.py:L192-L194]` |
| `CYPHER` | raw graph query results (`query_text` is the Cypher query). `[SRC:cognee/modules/retrieval/cypher_search_retriever.py:L44-L70]` |
| `NATURAL_LANGUAGE` | results of an LLM-generated Cypher query. `[SRC:cognee/modules/retrieval/natural_language_retriever.py:L170-L191]` |
| `TEMPORAL` | LLM answer from hybrid retrieval reranked by time: an LLM extracts the question's time window and chunks anchored to `Timestamp` nodes inside it move to the front; with no window or no match, plain hybrid results. `[SRC:cognee/modules/search/types/SearchType.py:L44-L46]` `[SRC:cognee/modules/retrieval/temporal_hybrid_retriever.py:L51-L63]` |
| `BROAD` | LLM answer over a whole dataset (counts, totals, lists): from a record store of the dataset, in one prompt when it fits, else through an LLM-written SQL query over the store (or the passages most similar to the question); no `top_k`. `[SRC:cognee/modules/search/types/SearchType.py:L47-L50]` `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L174-L190]` |
| `CODING_RULES` | rule texts from the node set(s) named by `node_name` (default `coding_agent_rules`). `[SRC:cognee/modules/retrieval/coding_rules_retriever.py:L15-L33]` |
| `FEELING_LUCKY` | the shape of the type an LLM selects (never `CODE`, and only types that apply a given `node_name`; `HYBRID_COMPLETION` on an empty graph). `[SRC:cognee/modules/search/methods/get_retriever_output.py:L37-L46]` `[SRC:cognee/modules/search/types/SearchType.py:L71-L72]` |
| `AGENTIC_COMPLETION` | LLM answer after a tool-calling loop over the loaded skills and tools. `[SRC:cognee/modules/retrieval/agentic_retriever.py:L226]` |
| `CODE` | dict result of the selected code-graph operation (facts, nodes, edges, paths, traversal statistics; `diagram` when requested), no LLM. `[SRC:cognee/api/v1/search/search.py:L163-L168]` `[SRC:cognee/modules/retrieval/code_retriever.py:L1494-L1510]` |
| `GRAPH_REPORT` | one-element list: a graph report followed by LLM-suggested questions (`top_k` sets the report's `top_n`). `[SRC:cognee/modules/retrieval/graph_report_retriever.py:L182-L190]` `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L396]` |
| `SKILLS` | list of skill metadata dicts plus `score`; no LLM completion. `[SRC:cognee/modules/retrieval/skills_retriever.py:L155-L175]` |

`[AST:cognee/modules/search/types/SearchType.py:L16]`

### ENABLE_BACKEND_ACCESS_CONTROL behavior

- **Unset**: access control is on whenever the configured graph and vector backends support multi-user mode, which includes the default ladybug + lancedb. Results are then wrapped per dataset. An unsupported dataset-handler/provider pairing does not switch it off: the support check raises `OSError` (set `ENABLE_BACKEND_ACCESS_CONTROL=false` to opt out). `[SRC:cognee/context_global_variables.py:L162-L170]` `[SRC:cognee/context_global_variables.py:L109-L144]` `[SRC:cognee/infrastructure/databases/graph/config.py:L61]` `[SRC:cognee/infrastructure/databases/vector/config.py:L34]` `[SRC:cognee/infrastructure/databases/dataset_database_handler/supported_dataset_database_handlers.py:L50]` `[SRC:cognee/infrastructure/databases/dataset_database_handler/supported_dataset_database_handlers.py:L73-L80]`
- **On (`=true`, or unset as above)**: results wrapped per-dataset with `dataset_id`, `dataset_name`, `dataset_tenant_id`, `search_result` (plus `error` when that dataset could not be searched). Multiple datasets searched concurrently via `asyncio.gather()`. Raises `PermissionDeniedError` if the user lacks read access to any explicitly requested dataset. With no dataset named and more than one readable, the query is first routed to the readable datasets most likely to hold the answer (`DATASET_ROUTING_TOP_K`, default 3, or `max_routed_datasets`) and widened to the rest when those retrieve nothing; `CODE` is never routed. `[SRC:cognee/modules/search/methods/search.py:L858-L888]` `[SRC:cognee/modules/search/methods/search.py:L583-L608]` `[SRC:cognee/modules/search/methods/search.py:L685-L686]` `[SRC:cognee/modules/search/methods/search.py:L286-L328]` `[SRC:cognee/modules/search/methods/search.py:L360-L369]` `[SRC:cognee/modules/users/permissions/methods/get_specific_user_permission_datasets.py:L35-L36]`
- **`=false`**: all datasets share one context and the search runs once, so dataset scoping is lost. Results come back as a plain list; a single list result is unwrapped one level for backwards compatibility. A plain list therefore needs an explicit `ENABLE_BACKEND_ACCESS_CONTROL=false`. `[SRC:cognee/modules/search/methods/search.py:L88-L92]` `[SRC:cognee/modules/search/methods/search.py:L155-L157]` `[SRC:cognee/modules/search/methods/search.py:L906-L917]`

### Error handling

- `CogneeValidationError("Invalid node_name_filter_operator: ...")` — invalid filter operator. `[SRC:cognee/api/v1/search/search.py:L446-L452]`
- `CogneeValidationError(name="SearchPreconditionError")` — wraps `DatabaseNotCreatedError` / `UserNotFoundError` with an actionable message telling the caller to initialize via `add` + `cognify` first. `[SRC:cognee/api/v1/search/search.py:L454-L466]`
- `DatasetNotFoundError` — raised when any requested dataset name does not resolve; the message lists the missing names. Names resolve only among datasets the caller owns in the current tenant, so pass shared datasets via `dataset_ids`. `recall` applies the same rule. `[SRC:cognee/api/v1/search/search.py:L473-L482]` `[SRC:cognee/modules/data/methods/get_dataset_ids.py:L35-L50]` `[SRC:cognee/api/v1/recall/recall.py:L1115-L1124]`
- `NoDataError` — raised only when every searched dataset lacks searchable memory; it names each dataset and what it lacks. Otherwise a dataset with no data returns empty results plus an `error` reason and the other datasets still answer. Any other exception fails the whole search. `[SRC:cognee/modules/search/methods/search.py:L778-L820]` `[SRC:cognee/modules/search/methods/search.py:L823-L846]`
- `CogneeValidationError` argument checks: `InvalidNeighborhoodDepth`, `InvalidNeighborhoodSeedTopK`, `InvalidMaxIter` (non-positive values), `InvalidCodeSearchConfig` (`code_query` without `CODE`), `InvalidAgenticSearchConfig` (`skills`/`tools` without `AGENTIC_COMPLETION`), `InvalidAgenticDatasetScope` / `InvalidSkillsDatasetScope` (`AGENTIC_COMPLETION` / `SKILLS` without exactly one explicit dataset), `InvalidHybridSearchConfig` (`wide_search_top_k` / `triplet_distance_penalty` on hybrid), `InvalidMaxRoutedDatasets` (non-positive `max_routed_datasets`, or one given with `datasets` / `dataset_ids`), `RemoteSearchResponseModelUnsupported` (a `response_model` in `retriever_specific_config` while connected to a remote instance). `[SRC:cognee/api/v1/search/search.py:L353-L378]` `[SRC:cognee/modules/search/dataset_routing/config.py:L68-L89]` `[SRC:cognee/api/v1/search/search.py:L395-L403]` `[SRC:cognee/api/v1/search/search.py:L438-L444]` `[SRC:cognee/api/v1/search/search.py:L494-L507]` `[SRC:cognee/modules/search/methods/hybrid_deferral.py:L20-L25]`
- `QueryValidationError` — `top_k <= 0`; a `node_name` scope the chosen type cannot apply, or `node_name` with `node_type=None`; `HYBRID_COMPLETION_DECOMPOSITION` on a request hybrid cannot serve. `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L100-L102]` `[SRC:cognee/modules/search/methods/node_name_scope.py:L58-L68]` `[SRC:cognee/modules/search/methods/node_name_scope.py:L86-L102]` `[SRC:cognee/modules/search/methods/get_retriever_output.py:L53-L59]`
- `SearchTypeDisabledError` — `CYPHER` / `NATURAL_LANGUAGE` unless `ALLOW_CYPHER_QUERY` is `true` (or `1`, `yes`); they are disabled by default. `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L457-L464]` `[SRC:cognee/modules/search/search_type_policy.py:L10-L12]`

## cognee.update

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

| Param | Type | Default | Description |
|---|---|---|---|
| `data_id` | UUID | — | Document to replace (its current id or recorded pre-fork id). `[SRC:cognee/api/v1/update/update.py:L110]` |
| `data` | str \| list[str] \| UploadFile \| list[UploadFile] | — | Exactly one replacement document (a list must hold one item); a list of any other length raises `IngestionError`. Plain open file objects are not accepted: pass the file's path or an `UploadFile`. `[SRC:cognee/api/v1/update/update.py:L96-L99]` `[SRC:cognee/api/v1/update/update.py:L255-L260]` |
| `dataset_id` | UUID | — | Dataset holding the document. Required. `[SRC:cognee/api/v1/update/update.py:L120]` |
| `user` | User | None | Auth context. Uses the default user if None. `[SRC:cognee/api/v1/update/update.py:L241-L242]` |
| `node_set` | list[str] \| None | None | Tags forwarded to the rebuild's `add`; any value, `[]` included (it clears the stored tags), forces the full rebuild, as does a DataItem's own label, external metadata or node set. `[SRC:cognee/api/v1/update/update.py:L124-L132]` `[SRC:cognee/api/v1/update/update.py:L401]` `[SRC:cognee/api/v1/update/update.py:L473-L481]` |
| `vector_db_config` | dict \| None | None | Per-call vector DB override for the rebuild's `add` and `cognify`; any value forces the full rebuild. `[SRC:cognee/api/v1/update/update.py:L402]` `[SRC:cognee/api/v1/update/update.py:L417]` `[SRC:cognee/api/v1/update/update.py:L487-L494]` |
| `graph_db_config` | dict \| None | None | Per-call graph DB override, handled like `vector_db_config`. `[SRC:cognee/api/v1/update/update.py:L403]` `[SRC:cognee/api/v1/update/update.py:L418]` `[SRC:cognee/api/v1/update/update.py:L487-L494]` |
| `preferred_loaders` | dict[str, dict[str, Any]] \| None | None | Loader settings for the chunk-level path and the rebuild's `add`. `[SRC:cognee/api/v1/update/update.py:L326]` `[SRC:cognee/api/v1/update/update.py:L404]` |
| `incremental_loading` | bool | True | Forwarded to the rebuild's `add` and `cognify`. The rebuild's cognify runs over the whole dataset, so `False` (with `data_cache=False`) re-extracts every document in it. `[SRC:cognee/api/v1/update/update.py:L143-L146]` `[SRC:cognee/api/v1/update/update.py:L405]` `[SRC:cognee/api/v1/update/update.py:L419]` |
| `data_cache` | bool | True | Forwarded to the rebuild's `add` and `cognify`. `[SRC:cognee/api/v1/update/update.py:L406]` `[SRC:cognee/api/v1/update/update.py:L420]` |
| `chunk_level_diff` | bool | True | Diff the new content against the stored text and replace only the chunks the edit touched; falls back to the full rebuild when its preconditions fail. `[SRC:cognee/api/v1/update/update.py:L155-L162]` |
| `graph_model` | type[BaseModel] | `KnowledgeGraph` | Extraction model for the rebuild; a non-default value forces the full rebuild. `[SRC:cognee/api/v1/update/update.py:L482-L486]` |
| `custom_prompt` | str \| None | None | Extraction prompt for the rebuild; any value forces the full rebuild. `[SRC:cognee/api/v1/update/update.py:L482-L486]` |
| `chunker` | type[Chunker] \| None | None (→ `DEFAULT_CHUNKER`, `TextChunker` when unset) | Chunker for both paths. The chunk-level path needs the chunker that built the stored chunks: a mismatch is refused (`unsupported_chunker`) and the document is rebuilt with this one. `[SRC:cognee/api/v1/update/update.py:L163-L172]` `[SRC:cognee/api/v1/update/update.py:L307-L310]` |
| `policy` | ChunkPolicy | `DEFAULT_CHUNK_POLICY` | Decides which chunks exist after the edit (chunk-level path only). `[SRC:cognee/api/v1/update/update.py:L173-L175]` |
| `extractor` | Literal["llm", "gliner_demo", "gliner"] \| None | None (→ `GRAPH_EXTRACTOR`) | Graph extractor for both paths, resolved as `cognify()` resolves it (its runtime installed first when needed); use the one the document was ingested with. `[SRC:cognee/api/v1/update/update.py:L176-L182]` `[SRC:cognee/api/v1/update/update.py:L301-L305]` |

Internal flow:

1. Route to the remote instance when connected via `serve()`: only `data`, `data_id`, `dataset_id`, `node_set` and `chunk_level_diff` are sent, and a logged warning names the other non-default arguments, but not `user`, `incremental_loading` or `data_cache`, which are dropped silently. `[SRC:cognee/api/v1/update/update.py:L212-L238]`
2. Resolve user (default user if None).
3. Reject a list that does not hold exactly one item (`IngestionError`), and screen a caller string that names a server path (`screen_server_paths`).
4. Check write permission on `dataset_id` (`PermissionDeniedError`) before the id is looked up.
5. Resolve `data_id` (exact, or the recorded pre-fork `legacy_id`); an id that matches nothing raises `UpdateTargetNotFoundError` — `update()` never creates documents.
6. Run the full rebuild instead of the chunk-level path when `chunk_level_diff=False`, a `node_set` or DataItem metadata is given, a custom `graph_model` / `custom_prompt` is given, or a per-call `vector_db_config` / `graph_db_config` is given.
7. Resolve the extractor and the chunker once, for both paths.
8. Otherwise try the chunk-level incremental update, which replaces only the touched chunks in place; if the engine refuses (first ingestion, non-text content, chunker mismatch, ...), fall back to the full rebuild.
9. Full rebuild: keep the chunk token budget the stored chunks record and refuse a DLT replacement the re-add would refuse; then `forget(data_id=..., memory_only=True)` drops the document's graph and vectors but keeps the row, a re-add pinned to the same `data_id` refreshes it, and `cognify(datasets=[dataset_id], ..., raise_on_error=False)` rebuilds the graph with the resolved extractor and chunker. If the document's edge evidence cannot be deleted, `forget()` and so `update()` raise before its graph is touched: repeat the update. `[SRC:cognee/api/v1/forget/forget.py:L621-L624]` The `data_id` is kept on every path.

Return value: one `UpdateResult` dict — `status` (`"incremental"`, `"unchanged"`, `"full_rebuild"` or `"failed"`), the chunk counters (`regions`, `deleted_chunks`, `added_chunks`, `reused_chunks`, `redated_chunks`, `kept_chunks`, `reindexed_chunks`, `total_chunks`; None on a rebuild), `data_id`, `dataset_id`, `duration_seconds`, `pipeline_run_id`, `fallback` (`reason`, `detail`; set on every rebuild), `error` (`error_class`, `message`) and `after_run_error` (a failed step after the rebuild's completed cognify run). When the rebuild's cognify fails, `update()` raises the document's own error; with `RAISE_INCREMENTAL_LOADING_ERRORS=false` it returns `status="failed"` instead, unless `incremental_loading` and `data_cache` are both off. `[SRC:cognee/modules/pipelines/operations/run_tasks_data_item.py:L300-L301]` Either way the old graph data is gone and the row holds the new content: call `update()` or `cognify()` again. `UpdateResult` is importable from `cognee.api.v1.update`. `[AST:cognee/api/v1/update/result.py:L37]` `[SRC:cognee/api/v1/update/result.py:L62-L77]` `[SRC:cognee/api/v1/update/update.py:L432-L445]` `[SRC:cognee/api/v1/update/__init__.py:L1]`

Provenance: `[AST:cognee/api/v1/update/update.py:L42]` `[SRC:cognee/api/v1/update/update.py:L204-L445]` `[SRC:cognee/api/v1/update/update.py:L448-L495]` `[AST:cognee/api/v1/exceptions/exceptions.py:L74]`

## Environment variables

### LLM key

- `LLM_API_KEY` — API key for the LLM provider. Optional: without it cognify runs on local models (GLiNER extraction, fastembed embeddings), and `add()` needs it only for images, audio and video; search types where an LLM answers or selects (the completion types, `TEMPORAL`, `BROAD`, `NATURAL_LANGUAGE`, `GRAPH_REPORT`, `FEELING_LUCKY`) still need it. `[SRC:cognee/api/v1/cognify/cognify.py:L730-L733]` `[SRC:cognee/api/v1/add/add.py:L346-L349]` `[SRC:cognee/api/v1/search/search.py:L107-L110]`

### Optional LLM

- `LLM_PROVIDER` — `"openai"` (default), `"anthropic"`, `"gemini"`, `"ollama"`, `"mistral"`, `"bedrock"`, `"azure"`, `"custom"`, `"llama_cpp"`, `"mcp-sampling"`. `[SRC:cognee/infrastructure/llm/config.py:L21-L34]` `[SRC:cognee/infrastructure/llm/config.py:L111]` `[SRC:cognee/api/v1/add/add.py:L352]`
- `LLM_MODEL` — Model identifier (default: `"openai/gpt-6-luna"`). `[SRC:cognee/infrastructure/llm/config.py:L112]`
- `LLM_RATE_LIMIT_ENABLED` — Enable rate limiting (default: False). `[SRC:cognee/infrastructure/llm/config.py:L176]`
- `LLM_RATE_LIMIT_REQUESTS` — Max requests per interval (default: 60; local inference providers such as ollama get 10 when it is not set). `[SRC:cognee/infrastructure/llm/config.py:L177-L179]` `[SRC:cognee/infrastructure/llm/config.py:L42-L47]`

### Cognify extraction

- `GRAPH_EXTRACTOR` — `"auto"` (default: LLM with a usable key, GLiNER demo without), `"llm"` or `"gliner_demo"`; the `extractor=` argument wins. `[SRC:cognee/modules/cognify/config.py:L52-L57]`
- `GLINER_AUTO_INSTALL` — `false` raises `KeylessExtractorNotInstalledError` instead of installing the GLiNER runtime on first use (default true). `[SRC:cognee/modules/cognify/config.py:L58-L63]`
- `EMBEDDING_MAX_COMPLETION_TOKENS` — lowers the cap applied to an explicit `chunk_size`. `[SRC:cognee/infrastructure/llm/utils.py:L54-L59]`
- `SUMMARY_METHOD` — how each chunk's summary is written: `"from_extraction"` (default, no LLM call) or `"llm"`; the `summary_method=` argument wins. `[SRC:cognee/modules/cognify/config.py:L18-L22]` `[SRC:cognee/modules/cognify/config.py:L122-L129]`
- `EARLY_CHUNK_INDEXING` — run the indexing pipeline before extraction (default true); the `early_chunk_indexing=` argument wins. `[SRC:cognee/modules/cognify/config.py:L33-L38]`
- `DEFAULT_CHUNKER` — the chunker every call that names none uses (default `TextChunker`). `[SRC:cognee/modules/cognify/config.py:L24-L27]`

### Optional databases

- `VECTOR_DB_PROVIDER` — built-ins: `"lancedb"` (default, subprocess adapter), `"pgvector"`, `"turso"`. ChromaDB, Qdrant and other providers need a registered community adapter; otherwise engine creation raises `OSError`. `[SRC:cognee/infrastructure/databases/vector/config.py:L33]` `[SRC:cognee/infrastructure/databases/vector/config.py:L38]` `[SRC:cognee/infrastructure/databases/vector/create_vector_engine.py:L129-L132]` `[SRC:cognee/infrastructure/databases/vector/create_vector_engine.py:L291-L296]`
- `GRAPH_DATABASE_PROVIDER` — `"ladybug"` (default; `"kuzu"` still accepted as an alias; runs in a subprocess by default), `"neo4j"`. `[SRC:cognee/infrastructure/databases/graph/config.py:L47]` `[SRC:cognee/infrastructure/databases/graph/config.py:L62]` `[SRC:cognee/infrastructure/databases/graph/get_graph_engine.py:L448]`

### User

- `DEFAULT_USER_EMAIL` — Custom default user email (default: `"default_user@example.com"`). `[SRC:cognee/base_config.py:L141]` `[SRC:cognee/modules/users/methods/create_default_user.py:L36]`
- `DEFAULT_USER_PASSWORD` — Custom default user password. `[SRC:cognee/base_config.py:L142]`

### Settings file

- `COGNEE_ENV_FILE` — exact `.env` file to load at import (no search; error if not a file). `[SRC:cognee/shared/env_file.py:L76-L84]`

### Scraping (when add receives URLs)

- `TAVILY_API_KEY` — enables Tavily as an add-data ingestion method (takes precedence over Keenable). `[SRC:cognee/tasks/web_scraper/utils.py:L57-L63]`
- `KEENABLE_API_KEY` — enables Keenable when no Tavily key is set. `[SRC:cognee/tasks/web_scraper/utils.py:L57-L63]`
- `ALLOW_HTTP_REQUESTS` — unset or blank, API requests refuse remote URL ingestion and repository cloning while SDK/CLI/MCP calls allow them; a set value applies on every surface, and only `true`, `1`, `yes` or `on` enable them. `[SRC:cognee/tasks/web_scraper/ssrf_protection.py:L13-L16]` `[SRC:cognee/tasks/web_scraper/ssrf_protection.py:L65-L79]`

### Search defaults

- `DEFAULT_FEEDBACK_INFLUENCE` — default `feedback_influence` (default `"0.0"`, read once at import); a value > 0 defers every hybrid search to graph completion. `[SRC:cognee/base_config.py:L40]` `[SRC:cognee/base_config.py:L133-L137]`
- `ALLOW_CYPHER_QUERY` — `true` (or `1`, `yes`) enables `CYPHER` and `NATURAL_LANGUAGE`; by default (`false`) they raise `SearchTypeDisabledError`. `[SRC:cognee/modules/search/search_type_policy.py:L10-L12]` `[SRC:cognee/modules/search/methods/get_search_type_retriever_instance.py:L457-L464]`
- `DATASET_ROUTING_TOP_K` — how many best-scoring datasets a search that names no dataset is routed to (default 3); `max_routed_datasets=` replaces it for one call. `[SRC:cognee/modules/search/dataset_routing/config.py:L1-L7]` `[SRC:cognee/modules/search/dataset_routing/config.py:L25]`

### Tracing / observability

- `COGNEE_TRACING_ENABLED` — `"true"` / `"1"` / `"yes"` enables OpenTelemetry tracing at runtime; `"false"` / `"0"` / `"no"` is an authoritative veto. `[SRC:cognee/base_config.py:L16-L20]` `[SRC:cognee/modules/observability/trace_context.py:L62-L78]`
- Base config field: `cognee_tracing_enabled`. `[SRC:cognee/base_config.py:L145-L149]`
- `LANGFUSE_PUBLIC_KEY` + `LANGFUSE_SECRET_KEY` (both required together) — auto-enable tracing with OTLP pointed at Langfuse (`LANGFUSE_HOST`, then `LANGFUSE_BASE_URL`, else Langfuse cloud), unless vetoed. `[SRC:cognee/base_config.py:L104-L131]`
- `enable_tracing()` also sets up a MeterProvider and an OTel log bridge, so all cognee loggers emit OTel logs; `disable_tracing()` shuts down all three. `[SRC:cognee/modules/observability/trace_context.py:L18-L59]`

### Access control

- `ENABLE_BACKEND_ACCESS_CONTROL` — `"true"` enables per-user dataset access filtering and the wrapped result shape described above; when unset it is on whenever the backends support multi-user mode (including the defaults), and any other set value (e.g. `"false"`) turns it off. `[SRC:cognee/context_global_variables.py:L162-L170]`

### Structured output (custom pipeline authors)

- `STRUCTURED_OUTPUT_FRAMEWORK` — selects the backend for `LLMGateway.acreate_structured_output`: default `litellm_native` (plain litellm with schema-native `response_format`, or a prompted-JSON fallback, no instructor); set `instructor` or `baml` to opt back. `[SRC:cognee/infrastructure/llm/config.py:L103-L109]` `[SRC:cognee/infrastructure/llm/LLMGateway.py:L247-L283]`

Provenance for env-var list: `[SRC:cognee/api/v1/add/add.py:L346-L359]` (Add) and `[SRC:cognee/api/v1/cognify/cognify.py:L730-L738]` (Cognify), plus the config sources cited above.
