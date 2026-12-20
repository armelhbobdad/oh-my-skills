# Pipelines, Tasks, and DataPoints — Full Reference

Primitives for building custom Cognee workflows beyond `add → cognify → search`.

## Contents

- [Why custom pipelines](#why-custom-pipelines)
- [Import paths](#import-paths)
- [Task class](#task-class)
- [run_pipeline](#run_pipeline)
- [run_tasks](#run_tasks)
- [run_tasks_parallel](#run_tasks_parallel)
- [run_custom_pipeline](#run_custom_pipeline)
- [DataPoint and add_data_points](#datapoint-and-add_data_points)
- [LLMGateway for structured extraction](#llmgateway-for-structured-extraction)
- [Pipeline naming rules](#pipeline-naming-rules)

## Why custom pipelines

Use custom tasks and pipelines when you need to:

- Extract structured data from text with a domain-specific schema.
- Combine LLM extraction with programmatic data insertion.
- Chain multiple processing steps with custom logic between them.
- Insert structured DataPoints without the full cognify entity-extraction flow.

`[EXT:https://docs.cognee.ai/guides/custom-tasks-pipelines]`

## Import paths

| Import from | Names | Source |
|---|---|---|
| `cognee` (top level) | `run_custom_pipeline`, `Drop`, `pipelines` | `[SRC:cognee/__init__.py:L44]` · `[SRC:cognee/__init__.py:L68-L69]` |
| `cognee.modules.pipelines` | `Task`, `run_tasks`, `run_tasks_parallel`, `run_pipeline` (the orchestrator) | `[SRC:cognee/modules/pipelines/__init__.py:L82-L85]` |
| `cognee.pipelines` | `Drop` (eager); `Task`, `task`, `run_tasks`, `run_tasks_parallel`, `run_pipeline` (lazy re-exports; this `run_pipeline` is the lightweight runner) | `[SRC:cognee/pipelines/__init__.py:L17-L48]` |
| `cognee.modules.pipelines.tasks.task` | `Task`, `task`, `TaskSpec`, `BoundTask`, `task_summary`, `pipeline_needs_llm` | `[AST:cognee/modules/pipelines/tasks/task.py:L208]` · `[AST:cognee/modules/pipelines/tasks/task.py:L132]` · `[AST:cognee/modules/pipelines/tasks/task.py:L37]` · `[AST:cognee/modules/pipelines/tasks/task.py:L8]` · `[AST:cognee/modules/pipelines/tasks/task.py:L189]` · `[AST:cognee/modules/pipelines/tasks/task.py:L180]` |

- `cognee.modules.pipelines` does not export `task`; import it from `cognee.pipelines` or `cognee.modules.pipelines.tasks.task`. `[SRC:cognee/modules/pipelines/__init__.py:L82-L85]` · `[SRC:cognee/pipelines/__init__.py:L22-L28]`
- The top-level `cognee.pipelines` attribute is bound by `from .modules import pipelines`, while the statement `from cognee.pipelines import …` loads the separate `cognee/pipelines/` package. Import explicitly from the module you mean. `[SRC:cognee/__init__.py:L68]`

## Task class

Import: `from cognee.modules.pipelines import Task`.

### Signature

```python
class Task:
    executable: (
        Callable[..., Any]
        | Callable[..., Coroutine[Any, Any, Any]]
        | Generator[Any, Any, Any]
        | AsyncGenerator[Any, Any]
    )
    task_config: dict[str, Any] = {"batch_size": 1}
    default_params: dict[str, Any] = {}
    task_type: str = None
    enriches: bool = False
    needs_llm: bool = True
    _execute_method: Callable = None

    def __init__(self, executable, *args, task_config=None, batch_size=None,
                 enriches=False, needs_llm=True, **kwargs): ...
    def with_config(self, **overrides) -> "Task": ...
    def run(self, *args, **kwargs): ...
    async def execute_async_generator(self, args, kwargs, batch_size): ...
    async def execute_generator(self, args, kwargs, batch_size): ...
    async def execute_coroutine(self, args, kwargs, batch_size): ...
    async def execute_function(self, args, kwargs, batch_size): ...
    async def execute(self, args, kwargs, next_batch_size=None): ...
```

Provenance: `[AST:cognee/modules/pipelines/tasks/task.py:L208]`

### Task type detection

`Task.__init__` inspects the `executable` to set `task_type` and `_execute_method`:

- `inspect.isasyncgenfunction(executable)` → `"Async Generator"` → `execute_async_generator`
- `inspect.isgeneratorfunction(executable)` → `"Generator"` → `execute_generator`
- `inspect.iscoroutinefunction(executable)` → `"Coroutine"` → `execute_coroutine`
- `inspect.isfunction(executable)` → `"Function"` → `execute_function`
- Otherwise raises `ValueError(f"Unsupported task type: {executable}")`

`[SRC:cognee/modules/pipelines/tasks/task.py:L273-L286]`

### Task config

```python
Task(my_fn, task_config={"batch_size": 100})
Task(my_fn, batch_size=100)          # keyword form; overrides task_config["batch_size"]
Task(build_nodes, needs_llm=False)   # task never calls the LLM
```

- `batch_size` defaults to `1`; the `batch_size=` keyword overrides the value from `task_config`. `[SRC:cognee/modules/pipelines/tasks/task.py:L288-L303]`
- `execute(args, kwargs, next_batch_size=N)` hands N to the `execute_*` method as a local `batch_size` `[SRC:cognee/modules/pipelines/tasks/task.py:L389-L399]`, and the runner passes the *next* task's `task_config["batch_size"]` `[SRC:cognee/modules/pipelines/operations/run_tasks_base.py:L300]` — so a task's `batch_size` batches the PREVIOUS task's output. Generator and async-generator tasks yield lists of that size; coroutine and function tasks yield their single return value regardless. `[SRC:cognee/modules/pipelines/__init__.py:L54-L57]` · `[SRC:cognee/modules/pipelines/tasks/task.py:L336-L387]`
- `enriches=True` marks a task that mutates its input in place: when a coroutine or function task returns `None`, the runner passes the input on unchanged. `[SRC:cognee/modules/pipelines/tasks/task.py:L369-L387]`
- `needs_llm=False` on tasks that never call the LLM lets `run_pipeline` skip the first-run LLM connection probe: the pipeline's need is the union over its tasks (`pipeline_needs_llm`), and embeddings are always probed. The flag is a named `__init__` parameter, so it is not forwarded to the executable. `[AST:cognee/modules/pipelines/tasks/task.py:L180]` · `[SRC:cognee/modules/pipelines/operations/pipeline.py:L127-L133]` · `[SRC:cognee/modules/pipelines/operations/pipeline.py:L153-L155]` · `[SRC:cognee/modules/pipelines/tasks/task.py:L258-L271]`
- A task whose signature has a parameter literally named `ctx` receives the run's `PipelineContext` (`user`, `data_item`, `dataset`, `pipeline_run_id`, `pipeline_name`, `extras`). `[SRC:cognee/modules/pipelines/tasks/task.py:L295-L300]` · `[SRC:cognee/modules/pipelines/operations/run_tasks_base.py:L177-L181]` · `[SRC:cognee/modules/pipelines/models/PipelineContext.py:L23-L28]`
- Pipeline data, when not `None`, arrives as the executable's first positional argument, ahead of the positional args bound at construction; call-time kwargs override bound kwargs. `[SRC:cognee/modules/pipelines/tasks/task.py:L224-L228]` · `[SRC:cognee/modules/pipelines/tasks/task.py:L325-L334]` · `[SRC:cognee/modules/pipelines/operations/run_tasks_base.py:L295]`
- `with_config(**overrides)` returns a new `Task` with `batch_size`, `enriches`, `needs_llm` or bound kwargs overridden. `[SRC:cognee/modules/pipelines/tasks/task.py:L305-L323]`

### @task_summary decorator

```python
from cognee.modules.pipelines.tasks.task import task_summary

@task_summary("Classified {n} document(s)")
async def classify_documents(data_documents):
    ...
```

Attaches a human-readable summary template to the task function via the `__task_summary__` attribute. Used for log/telemetry output.

Provenance: `[AST:cognee/modules/pipelines/tasks/task.py:L189]`

### task() deferred-call sugar (TaskSpec / BoundTask)

```python
from cognee.pipelines import task

@task(batch_size=20)                       # decorator, with or without arguments
async def extract(chunks, graph_model=None): ...

classify = task(classify_documents)        # functional wrapper for functions you don't own

step = extract(graph_model=KnowledgeGraph) # BoundTask: kwargs captured, nothing runs yet
```

- `task(fn=None, *, batch_size=None, enriches=False, needs_llm=True, **default_params)` returns a `TaskSpec`. `[AST:cognee/modules/pipelines/tasks/task.py:L132]`
- Calling a `TaskSpec` does not execute the function: it returns a `BoundTask` holding the kwargs for later. `batch_size`, `enriches` and `needs_llm` passed at call time override that step's config (`None` keeps the `TaskSpec`'s value); other kwargs override same-named defaults given to `task()`. `[AST:cognee/modules/pipelines/tasks/task.py:L37]` · `[SRC:cognee/modules/pipelines/tasks/task.py:L88-L112]`
- `spec.direct(*args, **kwargs)` calls the underlying function directly (for tests); `spec.task` returns the pre-built `Task`. `[SRC:cognee/modules/pipelines/tasks/task.py:L114-L125]`
- `BoundTask` steps are run by the lightweight `cognee.pipelines.run_pipeline` (see [run_pipeline](#run_pipeline)), which supplies the pipeline data as the first positional argument. `[AST:cognee/modules/pipelines/tasks/task.py:L8]`

### Drop: filtering items out of the stream

```python
from cognee.pipelines import Drop   # also cognee.Drop

async def filter_short(data):
    # The orchestrator hands its first task `[item]`, and a generator hands the next task a list of up
    # to `batch_size` items (1 by default); other tasks get the returned value. Check each item of a longer list
    text = data[0] if isinstance(data, list) else data
    if len(text) < 10:
        return Drop  # this item is removed from the pipeline
    return text
```

`Drop` is a falsy singleton sentinel `[SRC:cognee/pipelines/types.py:L9-L48]`. Every `execute_*` method discards a returned or yielded `Drop` instead of passing it downstream. `[SRC:cognee/modules/pipelines/tasks/task.py:L336-L387]`

## run_pipeline

Two functions share this name `[SRC:cognee/modules/pipelines/__init__.py:L23-L43]`:

- `cognee.modules.pipelines.run_pipeline` (`operations/pipeline.py`) — the full orchestrator: resolves the user and authorized datasets, takes the per-dataset lock, records `PipelineRun` rows and yields `PipelineRunInfo` events. `cognify`, `improve` and `run_custom_pipeline` call it.
- `cognee.pipelines.run_pipeline` (`operations/run_pipeline.py`) — the lightweight runner over `BoundTask` steps; returns the final step's results as a list, with no dataset locking and no run records. See the last subsection below.

```python
async def run_pipeline(
    tasks: list[Task] | Callable[[Any], list[Task]] | None = None,
    data=None,
    datasets: str | list[str] | list[UUID] | None = None,
    user: User | None = None,
    pipeline_name: str = "custom_pipeline",
    vector_db_config: dict | None = None,
    graph_db_config: dict | None = None,
    incremental_loading: bool = False,
    data_per_batch: int = 20,
    rollback_handler: Callable[..., Awaitable[None]] | None = None,
    llm_config: LLMConfig | None = None,
    embedding_config: EmbeddingConfig | None = None,
    data_cache: bool = False,
    skip_connection_test: bool = False,
    needs_llm: bool = True,
    extras: dict | None = None,
    after_run_completed: Callable[[], Awaitable[Any]] | None = None,
    after_items_ran: Callable[[], Awaitable[Any]] | None = None,
    before_run: Callable[[list, Dataset], Awaitable[None]] | None = None,
    data_item_executor: DataItemExecutor | None = None,
    reserved_run: ReservedPipelineRun | None = None,
)
```

21 params. `tasks` is either the task list every data item runs, or a callable mapping one item to its task list (a task resolver). For a task list, `needs_llm` is derived from the tasks; the parameter applies only to a resolver. `[SRC:cognee/modules/pipelines/operations/pipeline.py:L118-L120]` · `[SRC:cognee/modules/pipelines/operations/pipeline.py:L127-L133]`

- `datasets` takes names or ids; omitted, the run covers every dataset the user may write to. A name the user has no dataset for creates it; an unknown `UUID` raises `PermissionDeniedError` `[SRC:cognee/modules/users/permissions/methods/get_specific_user_permission_datasets.py:L35-L38]`, and no dataset at all `DatasetNotFoundError`. `[SRC:cognee/modules/pipelines/operations/pipeline.py:L110-L113]`
- `data=None` runs the whole dataset (only its pending rows with `incremental_loading` or `data_cache`); `data=[]` selects nothing: no task runs, but the run is still recorded and its hooks fire. `[SRC:cognee/modules/pipelines/operations/pipeline.py:L113-L115]` · `[SRC:cognee/modules/pipelines/operations/pipeline.py:L122-L123]`
- `extras` carries caller-resolved context into each item's `PipelineContext`. `before_run` is awaited with each dataset's selected rows and the dataset, under that dataset's lock, before its tasks run. `[SRC:cognee/modules/pipelines/operations/pipeline.py:L121-L125]`
- `after_run_completed` is awaited after each dataset's run completes, and `after_items_ran` also when items in the run failed, both inside that dataset's database context. `[SRC:cognee/modules/pipelines/operations/pipeline.py:L135-L139]`
- `data_item_executor` may run this call's data items in other processes; it applies to this call only and comes before an executor registered for the process. `[SRC:cognee/modules/pipelines/operations/pipeline.py:L141-L143]`
- `reserved_run` is a run recorded as started before this call (`reserve_pipeline_run`), which the dataset's run continues instead of starting its own; the call must cover that run's dataset and no other, or it raises `ValueError` before any dataset runs. `[SRC:cognee/modules/pipelines/operations/pipeline.py:L145-L148]` · `[SRC:cognee/modules/pipelines/operations/pipeline.py:L164-L165]`

Top-level async generator. Internally:

1. Raises `ValueError` if `tasks` is `None`. For a task list, `validate_pipeline_tasks(tasks)` checks it is a list of `Task` instances (else `WrongTaskTypeError`) and `needs_llm` becomes `pipeline_needs_llm(tasks)`. `[SRC:cognee/modules/pipelines/operations/pipeline.py:L149-L155]` · `[SRC:cognee/modules/pipelines/layers/validate_pipeline_tasks.py:L13-L20]`
2. `setup_and_check_environment(vector_db_config, graph_db_config, skip_connection_test=..., needs_llm=...)` — creates the relational tables (and, for a `pgvector` provider with backend access control off, the `vector` extension), then runs the first-use connection probes (LLM only when needed, embeddings always). `skip_connection_test=True` skips them for this call; `COGNEE_SKIP_CONNECTION_TEST=true` skips them process-wide. `[SRC:cognee/modules/pipelines/operations/pipeline.py:L156-L161]` · `[SRC:cognee/modules/pipelines/layers/setup_and_check_environment.py:L41-L94]` · `[SRC:cognee/infrastructure/databases/vector/pgvector/create_db_and_tables.py:L13-L15]`
3. `resolve_authorized_user_datasets(datasets, user)` — resolves user + authorized datasets. `[SRC:cognee/modules/pipelines/operations/pipeline.py:L163]`
4. For each authorized dataset, in sequence: yields from `run_pipeline_per_dataset` which `[SRC:cognee/modules/pipelines/operations/pipeline.py:L167-L195]`:
   - Reads the data once the lock is held: `Data` rows and ids passed in `data` are re-read with `get_selected_dataset_data`; with `data=None` it loads the dataset's rows, only those this pipeline has not completed when `incremental_loading` or `data_cache` is set. Then awaits `before_run`, if given. `[SRC:cognee/modules/pipelines/operations/pipeline.py:L250-L262]`
   - Serializes on the per-dataset lock (`get_dataset_lock`): a run on the same dataset waits for the in-flight one, separate runs on different datasets still proceed in parallel, and a nested run on a dataset its ancestor already holds proceeds without re-locking. The outermost run also preflights the dataset's storage. `[SRC:cognee/modules/pipelines/operations/pipeline.py:L47-L50]` · `[SRC:cognee/modules/pipelines/operations/pipeline.py:L290-L309]`
   - Always runs: run history does not gate the run; already-processed items are skipped per item by incremental loading (only when `incremental_loading` or `data_cache` is set). `[SRC:cognee/modules/pipelines/operations/pipeline.py:L264-L266]` · `[SRC:cognee/modules/pipelines/operations/run_tasks_data_item.py:L521]`
   - Delegates to `run_tasks`. `[SRC:cognee/modules/pipelines/operations/pipeline.py:L267-L284]`
5. An `AfterRunHookError` from a dataset whose run completed does not stop the loop: the remaining datasets still run, and one `AfterRunHookError` naming every failed dataset is raised after them. `[SRC:cognee/modules/pipelines/operations/pipeline.py:L190-L207]`

Provenance: `[AST:cognee/modules/pipelines/operations/pipeline.py:L77]`

### Usage pattern

```python
from cognee.modules.pipelines import Task, run_pipeline

tasks = [
    Task(extract_people),
    Task(add_data_points),
]

async for run_info in run_pipeline(tasks=tasks, data=text, datasets=["people_demo"]):
    print(run_info)
```

`async for` iteration is important — `run_pipeline` yields `PipelineRunStarted`, then `PipelineRunCompleted`/`PipelineRunErrored` per dataset (classes in `cognee.modules.pipelines.models.PipelineRunInfo`). `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L306-L311]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L551-L556]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L612-L622]` · `[SRC:cognee/modules/pipelines/models/PipelineRunInfo.py:L76-L105]`

### Lightweight runner: cognee.pipelines.run_pipeline

```python
async def run_pipeline(
    steps: list[BoundTask],
    *,
    data: Any = None,
    user: User | None = None,
    dataset: str | None = None,
    pipeline_name: str = "pipeline",
    context: dict | None = None,
) -> list
```

`[AST:cognee/modules/pipelines/operations/run_pipeline.py:L37]`

```python
from cognee.pipelines import task, run_pipeline   # lightweight runner, not the orchestrator

classify = task(classify_documents)
extract = task(extract_graph, batch_size=20)

results = await run_pipeline(
    [classify(), extract(graph_model=KnowledgeGraph)],
    data=raw_input,
)
```

- Each step receives the previous step's output as its first positional argument; the return value is the list of the final step's results. `[SRC:cognee/modules/pipelines/operations/run_pipeline.py:L46-L61]`
- Empty `steps` returns `[data]` (or `[]`); a step that is not a `BoundTask` raises `TypeError` ("Did you forget to call the task?"). `[SRC:cognee/modules/pipelines/operations/run_pipeline.py:L63-L72]`
- `context` becomes `PipelineContext.extras`; the steps run through `run_tasks_base` directly. `[SRC:cognee/modules/pipelines/operations/run_pipeline.py:L86-L100]`

Provenance: `[AST:cognee/modules/pipelines/operations/run_pipeline.py:L37]`

## run_tasks

Import: `from cognee.modules.pipelines import run_tasks`.

```python
async def run_tasks(
    tasks: list[Task] | Callable[[Any], list[Task]],
    dataset_id: UUID,
    data: list[Any] | None = None,
    user: User | None = None,
    pipeline_name: str = "unknown_pipeline",
    incremental_loading: bool = False,
    data_per_batch: int = 20,
    extras: dict | None = None,
    rollback_handler: Callable[..., Awaitable[None]] | None = None,
    llm_config: LLMConfig | None = None,
    embedding_config: EmbeddingConfig | None = None,
    data_cache: bool = False,
    after_run_completed: Callable[[], Awaitable[Any]] | None = None,
    after_items_ran: Callable[[], Awaitable[Any]] | None = None,
    data_item_executor: DataItemExecutor | None = None,
    reserved_run: ReservedPipelineRun | None = None,
)
```

16 params. Runs a pipeline over one dataset as one logical run. `tasks` is a task list or a per-item task resolver; items resolved to different lists still share one run record, one database context, one rollback and one terminal status. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L217-L222]` There is no `context` parameter: pass `extras`, which each item receives as a copied `PipelineContext.extras`. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L138-L147]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L422]` It does not authorize the user or lock the dataset; callers normally go through `run_pipeline`, which does both. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L198-L199]`

- `after_run_completed` is awaited once the run is recorded and reported complete, inside the dataset's database context; `after_items_ran` is awaited before it, and also when items of the run failed. On a completed run an error in either propagates as `AfterRunHookError` and the run stays recorded as completed. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L232-L244]`
- `data_item_executor` may run the run's data items in other processes when the run can leave this one; it comes before an executor registered for the process. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L246-L249]`
- `reserved_run` continues a run of this pipeline on this dataset recorded as started before the call (`reserve_pipeline_run`), under its id; one reserved for another pipeline, dataset or user raises `ValueError`. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L251-L254]`

### Internal flow

1. Resolve default user if `user is None`. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L256-L258]`
2. Load the dataset object via SQLAlchemy async session. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L260-L263]`
3. Generate pipeline id via `generate_pipeline_id(user.id, dataset.id, pipeline_name)`; with `reserved_run`, check the reserved run belongs to this pipeline id. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L265-L268]`
4. Log pipeline start (under the reserved run's id when one is given) and yield `PipelineRunStarted`. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L274-L287]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L306-L311]`
5. Set the database global context variables for the dataset (with `llm_config`/`embedding_config`). With `data_cache` or `incremental_loading`, resolve data directories and read the run's pinned data items (`find_pinned_data`). `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L317-L337]`
6. Pair each data item with its task list (each distinct resolver list is validated once), then schedule every item at once (one `asyncio.create_task` per item); a semaphore caps concurrency at `data_per_batch`, and each item runs `run_tasks_data_item`. A data item executor (the call's, else one registered for the process) may run the items in other processes instead. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L77-L88]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L339-L346]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L124-L163]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L431-L468]`
7. Check for any `PipelineRunErrored` item results → raises `PipelineRunFailedError` carrying the first root error. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L490-L531]` An item that raises never reaches this check: `run_all_or_cancel` gathers without `return_exceptions`, cancels and awaits the other items, then re-raises, so the error goes straight to step 9. That is the default path: regular mode does not catch task errors, and incremental mode re-raises while `RAISE_INCREMENTAL_LOADING_ERRORS` keeps its default `true`. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L91-L100]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L469-L488]` · `[SRC:cognee/modules/pipelines/operations/run_tasks_data_item.py:L406-L474]` · `[SRC:cognee/modules/pipelines/operations/run_tasks_data_item.py:L275-L301]`
8. Log complete → yield `PipelineRunCompleted`. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L533-L556]`
9. On any `Exception`, `asyncio.CancelledError` or `GeneratorExit` before completion: call `rollback_handler` if given and the dataset's database context had opened (its own errors are only logged), log the root error, yield `PipelineRunErrored` (a run closed by its caller is only recorded), and re-raise unless it was already `PipelineRunFailedError`. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L558-L634]`
10. After the completed run's event is consumed, await `after_items_ran`, then `after_run_completed`; an error in either raises `AfterRunHookError`. When items failed, `after_items_ran` is still awaited. `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L624-L655]`

Provenance: `[AST:cognee/modules/pipelines/operations/run_tasks.py:L166]`

## run_tasks_parallel

```python
def run_tasks_parallel(tasks: list[Task]) -> Callable[[Any], Generator[Any, Any, Any]]  # declared annotation: Callable[[Any], Generator[Any, Any, Any]]; the body returns Task(parallel_run)
```

Wraps a list of tasks in a new `Task` that runs all of them concurrently via `asyncio.gather`. Returns the last task's result if multiple tasks are supplied; returns `[]` if only one task. Each task's `run()` result goes to `asyncio.create_task`, so the wrapped executables must be coroutine functions. `[SRC:cognee/modules/pipelines/operations/run_parallel.py:L39-L45]` The runner sees only the combined step, a coroutine task with the defaults `batch_size=1`, `enriches=False` and `needs_llm=True`: the inner tasks' `batch_size`, `enriches` and `needs_llm` are not used, and `ctx` is not injected. The first exception an inner task raises fails the step; the other inner tasks are not cancelled. `[SRC:cognee/modules/pipelines/operations/run_parallel.py:L19-L22]` · `[SRC:cognee/modules/pipelines/operations/run_parallel.py:L34-L36]`

```python
from cognee.modules.pipelines import Task, run_tasks_parallel

parallel_task = run_tasks_parallel([
    Task(fetch_vendor_a),
    Task(fetch_vendor_b),
    Task(fetch_vendor_c),
])
```

Provenance: `[AST:cognee/modules/pipelines/operations/run_parallel.py:L8]`

## run_custom_pipeline

Convenience wrapper exposed as `cognee.run_custom_pipeline(...)`:

```python
async def run_custom_pipeline(
    tasks: list[Task] | list[str] | Callable[[Any], list[Task]] | None = None,
    data: Any = None,
    dataset: str | UUID = DEFAULT_DATASET_NAME,  # "main_dataset"
    user: User = None,
    vector_db_config: dict | None = None,
    graph_db_config: dict | None = None,
    incremental_loading: bool = False,
    data_per_batch: int = 20,
    run_in_background: bool = False,
    pipeline_name: str = "custom_pipeline",
    data_cache: bool = False,            # same skipping behavior as incremental_loading
    skip_connection_test: bool = False,  # skip the first-run LLM/embedding connection checks
)
```

12 params. `[SRC:cognee/modules/data/constants.py:L8]` · `[SRC:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L77]` · `[SRC:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L88-L94]`

Internally picks the blocking or background executor via `get_pipeline_executor(run_in_background=...)` and delegates to `run_pipeline`, passing `needs_llm` from the task resolver when it carries one (registered tasks do). Use this when you want a single async call rather than iterating the `run_pipeline` generator yourself. `[SRC:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L98-L119]` Pass `Task` instances: despite the `list[str]` annotation, `run_pipeline` validates the list and rejects non-`Task` items. `[SRC:cognee/modules/pipelines/layers/validate_pipeline_tasks.py:L16-L20]`

- `tasks` is required (`None` raises `TypeError`): the list of `Task` objects every data item runs, or a task resolver that picks each item's list. `[SRC:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L46-L49]` · `[SRC:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L98]`
- Each data item runs through the task chain on its own: the first task receives a one-element list holding the item. `[SRC:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L42-L43]`
- `data` omitted → the run covers every `Data` row in the dataset (with `incremental_loading` or `data_cache`, only the rows this `pipeline_name` has not completed). `Data` rows, or their ids as `UUID`, are read again under the dataset lock; an id that names no row of the dataset, or a row of another dataset, raises `CogneeValidationError`. `[SRC:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L50-L60]`
- `incremental_loading` (or `data_cache`): an item whose `Data` row records this `pipeline_name` as completed in the dataset is skipped. Items that are not `Data` rows are first saved to cognee's storage to hash them, so they must be text, a path or URL, a file or a `DataItem`; any other type raises `IngestionError`. `[SRC:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L65-L77]`
- `run_in_background=False` waits and returns a mapping of `dataset_id` to the final `PipelineRunInfo`; a failing task's error is raised after the run is recorded as errored (with `incremental_loading` or `data_cache`, only while `RAISE_INCREMENTAL_LOADING_ERRORS` is `"true"`, the default). `run_in_background=True` returns a mapping of `dataset_id` to the `PipelineRunStarted` info and continues in the background; `dataset` must then be a name or a list such as `[dataset_id]`, because a bare `UUID` raises `TypeError`. `[SRC:cognee/modules/pipelines/layers/pipeline_execution_mode.py:L104-L134]` `[SRC:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L79-L87]`

Provenance: `[AST:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L15]`

## DataPoint and add_data_points

### Imports

```python
# Primary path
from cognee.infrastructure.engine import DataPoint, Edge   # or: from cognee.infrastructure.engine.models.Edge import Edge
from cognee.tasks.storage import add_data_points

# Shortcut module (DataPoint here is ExtendableDataPoint)
from cognee.low_level import DataPoint, Edge, setup
```

- `cognee.infrastructure.engine` provides `DataPoint`, `Edge`, `ExtendableDataPoint`, `InternalDataPoint`, `INTERNAL_PROPERTY`, `is_internal_node`, and the field markers `Embeddable`, `Dedup`, `LLMContext` and `FromIdentity`. `[SRC:cognee/infrastructure/engine/__init__.py:L1-L5]`
- `cognee.low_level` provides `DataPoint` (an alias for `cognee.infrastructure.engine.ExtendableDataPoint`, a `DataPoint` subclass that adds nothing), `Edge`, `FromIdentity`, `setup`, `EntitySpec`, `GraphSchemaSpec`, `graph_model_from_spec` and `graph_spec_to_json_schema`, plus the lazily resolved `graph_schema_to_graph_model` and `graph_model_to_graph_schema`. `[SRC:cognee/low_level.py:L1-L21]` · `[SRC:cognee/infrastructure/engine/models/ExtendableDataPoint.py:L4-L7]`

### DataPoint pattern

```python
from typing import Any

from cognee.low_level import DataPoint
from pydantic import SkipValidation

class Person(DataPoint):
    name: str
    knows: SkipValidation[Any] = None   # single Person or list[Person]
    metadata: dict = {"index_fields": ["name"], "identity_fields": ["name"]}
```

Key rules:

- Inherit from `DataPoint`.
- Use `SkipValidation[Any]` for fields that hold other DataPoints (avoids forward-reference issues during Pydantic validation).
- Set `metadata: dict = {"index_fields": [...]}` to mark which fields should be embedded in the vector store (or mark fields `Annotated[str, Embeddable()]` and leave `metadata` undeclared). `[SRC:cognee/infrastructure/engine/models/DataPoint.py:L48-L51]` · `[SRC:cognee/infrastructure/engine/models/DataPoint.py:L61-L62]`
- Set `metadata["identity_fields"]` (or mark fields `Annotated[str, Dedup()]`) on any model whose nodes should merge: the id is then derived with `uuid5` from the class name and those values, and `Model.id_for(...)` recomputes it. A model without identity fields (and no explicit `id`) gets a random `uuid4` id and never merges across runs. `[SRC:cognee/infrastructure/engine/models/DataPoint.py:L52-L57]` · `[SRC:cognee/infrastructure/engine/models/DataPoint.py:L89-L95]` · `[SRC:cognee/infrastructure/engine/models/DataPoint.py:L230-L247]`
- Assigning another DataPoint instance (or list of DataPoints) to a field creates an edge; the field name becomes the relationship label. `[SRC:cognee/infrastructure/engine/models/DataPoint.py:L40-L42]`

### Edge customization

```python
from cognee.low_level import DataPoint, Edge

class Person(DataPoint):
    name: str
    # Edge owned by the node: same-type endpoints are spelled as strings
    reports_to: list[Edge["Person", "Person"]] = []
    metadata: dict = {"index_fields": ["name"], "identity_fields": ["name"]}

class SocialGraph(DataPoint):
    # Typed edge on a container; the relationship is named after the field
    friends_with: list[Edge[Person, Person]] = []

graph = SocialGraph(friends_with=[Edge(source=bob, target=charlie, weight=0.9)])
```

- Inside a class body, endpoints of the class's own type are spelled as strings (`Edge["Person", "Person"]`) because the class is not bound yet. `[SRC:examples/guides/custom_graph_model.py:L33-L36]`
- `Edge` is `Generic[Source, Target, RelationshipType]` with `source`, `target`, `relationship_type`, `weight`, `weights`, `properties` and `edge_text` fields. `[SRC:cognee/infrastructure/engine/models/Edge.py:L13]` · `[SRC:cognee/infrastructure/engine/models/Edge.py:L49-L56]`
- On a custom graph model, `list[Edge[Source, Target]]` asks the LLM for flat relationship rows that cognee resolves into edges. The third generic sets the name: omitted → the field name; `Literal["a", "b"]` → the LLM picks one; `str` → free-form. `[SRC:cognee/infrastructure/engine/models/Edge.py:L16-L20]` Endpoint models need exactly one identity field. `[SRC:cognee/infrastructure/engine/models/DataPoint.py:L56-L57]`
- A hand-built `Edge` may omit `source`: `fill_endpoints()` fills it from the declaring node and the relationship name from the field. On a parametrized edge the declaring node must match the declared `Source`, so set `source=` explicitly for edges declared on a container. An `Edge` without a `target` is dropped when its node is stored, at most with a logged warning (`fill_endpoints()` itself raises `ValueError`). `[SRC:cognee/modules/graph/utils/field_edges.py:L82-L83]` On a field typed with strings (`Edge["Person", "Person"]`), assign the edge after construction, `alice.reports_to = [Edge(target=bob)]`: one passed to the constructor raises `PydanticUserError` when stored. `[SRC:cognee/tests/unit/tasks/graph/test_extract_graph_and_summarize.py:L166-L169]` `[SRC:cognee/infrastructure/engine/models/Edge.py:L22-L26]` · `[SRC:cognee/infrastructure/engine/models/Edge.py:L66-L109]`
- `to_properties()` returns the storage property bag: every set metadata field, endpoints excluded, with each `weights` entry also copied out as a scalar `weight_<name>` property. `[SRC:cognee/infrastructure/engine/models/Edge.py:L148-L164]`

The `(Edge, target)` tuple is the older form, still supported:

```python
bob.knows = (Edge(weight=0.9, relationship_type="friend_of"), charlie)
```

Wrap the target (or a list of targets) in an `(Edge, target)` tuple to attach weight, relationship type, or other edge metadata. `[SRC:cognee/infrastructure/engine/models/Edge.py:L31-L44]` · `[SRC:cognee/modules/graph/utils/field_edges.py:L70-L81]`

### add_data_points usage

```python
import cognee
from cognee.modules.pipelines import Task
from cognee.tasks.storage import add_data_points

await cognee.run_custom_pipeline(
    tasks=[Task(add_data_points)], data=[alice, bob, charlie], dataset="people"
)
```

```python
async def add_data_points(
    data_points: list[cognee.infrastructure.engine.DataPoint],
    custom_edges: list | None = None,
    embed_triplets: bool | None = None,  # deprecated and ignored
    ctx: Optional["PipelineContext"] = None,
    graph_only: bool = False,
    index_edges: bool | None = None,     # deprecated and ignored
    replace_nodes: bool = False,
) -> list[cognee.infrastructure.engine.DataPoint]
```

`[SRC:cognee/tasks/storage/add_data_points.py:L91-L101]`

Converts DataPoint instances into nodes and edges in the graph, automatically indexing fields listed in `metadata.index_fields` in the vector store. Run it as a pipeline task, as above: a standalone call names no dataset. With access control on (the default) it writes to the dataset last worked on by a blocking call such as `add`, `cognify` or `run_custom_pipeline` in the current async context (a `search` does not count) or, without one, to global stores that no dataset's `search` reads. `[SRC:cognee/context_global_variables.py:L411-L418]` · `[SRC:cognee/infrastructure/databases/graph/config.py:L199-L207]`

- `data_points` must be a list of `DataPoint` instances, otherwise `InvalidDataPointsInAddDataPointsError`. `[SRC:cognee/tasks/storage/add_data_points.py:L140-L143]`
- `graph_only=True` writes graph nodes and edges without touching a vector engine. `[SRC:cognee/tasks/storage/add_data_points.py:L112-L113]`
- `replace_nodes=True` stores every node that already exists with the incoming properties, for tasks that change an existing node on purpose. `[SRC:cognee/tasks/storage/add_data_points.py:L117-L119]`
- `embed_triplets` and `index_edges` are deprecated and ignored; passing either emits a `FutureWarning`. `[SRC:cognee/tasks/storage/add_data_points.py:L109-L110]` · `[SRC:cognee/tasks/storage/add_data_points.py:L114-L116]` · `[SRC:cognee/tasks/storage/add_data_points.py:L121-L134]`

`[EXT:https://docs.cognee.ai/guides/custom-data-models]`

## LLMGateway for structured extraction

Custom tasks that extract structured data from text typically use `LLMGateway`:

```python
from typing import List

from cognee.infrastructure.llm.LLMGateway import LLMGateway
from pydantic import BaseModel

class ExtractedPerson(BaseModel):  # not a DataPoint: the LLM would be asked for id, metadata, ...
    name: str

class People(BaseModel):
    persons: List[ExtractedPerson]

async def extract_people(texts: list[str]) -> List[Person]:  # a first task gets [text]
    system_prompt = "Extract people mentioned in the text. Return as persons: Person[]."
    people = await LLMGateway.acreate_structured_output(texts[0], system_prompt, People)
    return [Person(name=p.name) for p in people.persons]
```

- `acreate_structured_output(text_input: str, system_prompt: str, response_model: type[T], **kwargs)` — static method returning a coroutine; await it to get a validated instance of the Pydantic model. `[SRC:cognee/infrastructure/llm/LLMGateway.py:L194-L200]`
- Backend-agnostic: controlled by `STRUCTURED_OUTPUT_FRAMEWORK` env var. Default `litellm_native`: plain litellm with a schema-native `response_format` (or a prompted-JSON fallback) and no instructor; set `instructor` or `baml` to opt back. `[SRC:cognee/infrastructure/llm/config.py:L103-L109]` · `[SRC:cognee/infrastructure/llm/LLMGateway.py:L249-L283]`
- Internal module path: `cognee.infrastructure.llm.LLMGateway` (not re-exported at the top level; import directly).

`[EXT:https://docs.cognee.ai/guides/custom-tasks-pipelines]`

## Pipeline naming rules

- **`cognify_pipeline`** and **`add_pipeline`** are **reserved** — used by `cognify` and `add` internally. Do not reuse these names for custom pipelines. `[EXT:https://docs.cognee.ai/guides/custom-tasks-pipelines]` · `[SRC:cognee/api/v1/cognify/cognify.py:L1144]` · `[SRC:cognee/api/v1/add/add.py:L577]` · `[SRC:cognee/shared/pipeline_names.py:L13-L18]` `cognify()` also runs an **`indexing_pipeline`** run per dataset before its `cognify_pipeline` run. `[SRC:cognee/shared/pipeline_names.py:L9-L16]` · `[SRC:cognee/modules/cognify/memory_pipelines.py:L174]`
- **`"custom_pipeline"`** is the default name in `run_custom_pipeline` and the orchestrator `run_pipeline`. With `incremental_loading` or `data_cache`, give each pipeline a name of its own.
- **The name keys incremental skipping:** with `incremental_loading` or `data_cache`, an item is skipped only when its `Data` row records this `pipeline_name` as completed in the dataset. A second pipeline under the same name therefore skips what the first completed, and still reports completed. Run history does not gate pipeline runs: without those flags every run executes, whatever its name. `[SRC:cognee/modules/run_custom_pipeline/run_custom_pipeline.py:L65-L67]` · `[SRC:cognee/modules/pipelines/operations/pipeline.py:L264-L266]`
- Pipeline status is tracked per `(user_id, dataset_id, pipeline_name)` via `generate_pipeline_id`.

`[AST:cognee/modules/pipelines/utils/generate_pipeline_id.py:L4]` · `[SRC:cognee/modules/pipelines/operations/run_tasks.py:L265]`
