# Component API Reference

The component API is cocoindex v1.4.0's authoring surface. Pipelines are built from `@coco.fn`-decorated functions mounted into an `Environment` orchestrated by an `App`.

Contents: [App](#app) · [Progress and stats](#progress-and-stats) · [Environment](#environment) · [Lifespan](#environmentbuilder--lifespan) · [start / stop / runtime](#start--stop--runtime) · [@coco.fn](#cocofn) · [Batching and rate limits](#batching-and-rate-limits) · [Runners and the GPU pool](#runners-and-the-gpu-pool) · [Mount APIs](#mount-apis) · [ComponentSubpath](#componentsubpath) · [Component context helpers](#component-context-helpers) · [Exception handlers](#exception-handlers) · [Persistent component state](#persistent-component-state) · [Timeouts and cancellation](#timeouts-and-cancellation) · [Repeated declarations](#repeated-declarations)

Memoization keys, `LogicDep` and `DataDep` are in [memoization.md](memoization.md); live components in [live-components.md](live-components.md).

## App

`coco.App[P, R]` is the top-level pipeline runner. It owns a `main_fn` (usually a `@coco.fn`-decorated callable) plus its bound args and kwargs, and creates its `core.App` against the configured `Environment` on first use. Defined at [AST:python/cocoindex/_internal/app.py:L218].

```python
@dataclass(frozen=True)
class AppConfig:
    name: str
    environment: Environment | LazyEnvironment = _default_env
    max_inflight_components: int | None = None   # else COCOINDEX_MAX_INFLIGHT_COMPONENTS, else 1024
```
[AST:python/cocoindex/_internal/app.py:L212] · default [SRC:python/cocoindex/_internal/app.py:L52]

`LazyEnvironment` is internal (no `__all__` lists it): it is the type of the default environment `_default_env`, which starts on first use [AST:python/cocoindex/_internal/environment.py:L325].

```python
class App(Generic[P, R]):
    def __init__(
        self,
        name_or_config: str | AppConfig,
        main_fn: AsyncCallable[P, R] | Callable[P, R],   # two overloads, async first
        /,
        *args: P.args,
        **kwargs: P.kwargs,
    ) -> None: ...

    def update(
        self,
        *,
        full_reprocess: bool = False,
        live: bool = False,
        preview: bool = False,
        component_selector: Iterable[StablePath] | None = None,
    ) -> UpdateHandle[R]: ...

    def update_blocking(
        self,
        *,
        report_to_stdout: bool | timedelta = False,
        full_reprocess: bool = False,
        live: bool = False,
        preview: bool = False,
        component_selector: Iterable[StablePath] | None = None,
    ) -> R | list[Any]: ...

    async def drop(self) -> None: ...
    def drop_blocking(self, *, report_to_stdout: bool | timedelta = False) -> None: ...
```
`__init__` [SRC:python/cocoindex/_internal/app.py:L233] · `update` [SRC:python/cocoindex/_internal/app.py:L312] · `update_blocking` [SRC:python/cocoindex/_internal/app.py:L371] · `drop` [SRC:python/cocoindex/_internal/app.py:L432] · `drop_blocking` [SRC:python/cocoindex/_internal/app.py:L446]

- A `str` for `name_or_config` becomes `config = AppConfig(name=name_or_config)` [SRC:python/cocoindex/_internal/app.py:L257].
- `update()` returns an `UpdateHandle[R]` that is also awaitable: `result = await app.update()` works as a one-liner. Use `handle.stats()` for a snapshot or `async for snap in handle.watch():` to follow progress.
- `live=True` keeps live components processing after `mark_ready` (see [live-components.md](live-components.md)).
- `full_reprocess=True` reprocesses everything and invalidates existing caches.
- `preview=True` computes the target actions without applying them. The handle's result (or `update_blocking`'s return value) is then a list of raw action objects, not `main_fn`'s result [SRC:python/cocoindex/_internal/app.py:L331]. `handle.watch()` raises `TypeError` in preview [SRC:python/cocoindex/_internal/app.py:L116].
- `component_selector` runs only the components at the given paths, with everything below them and what is needed to reach them. Every other component is left as it is: not run, and its target states kept even when its source item is gone [SRC:python/cocoindex/_internal/app.py:L334]. Pass a list of `StablePath` values such as `[coco.ROOT_PATH / coco.Symbol("process_file") / "docs/a.md"]`. A single path, a `str` or `bytes` raises `TypeError` [SRC:python/cocoindex/_internal/app.py:L196].
- `report_to_stdout` takes `True` for the default interval or a `timedelta` for your own [SRC:python/cocoindex/_internal/app.py:L388].
- `drop()` deletes the target states the app created and clears the app's state database. Containers you manage yourself, such as message topics, are abandoned: CocoIndex stops writing to them and leaves their contents [SRC:python/cocoindex/_internal/app.py:L438]. A `drop_blocking` is not stopped partway: Ctrl+C raises `KeyboardInterrupt` once it finishes [SRC:python/cocoindex/_internal/app.py:L456].

`AsyncCallable[P, R]` is `Callable[P, Coroutine[Any, Any, R]]`, an internal alias [SRC:python/cocoindex/_internal/function.py:L88].

## Progress and stats

```python
async def show_progress(handle: UpdateHandle[R], *, refresh_interval: timedelta | None = None) -> R: ...
```
Runs the operation with a progress display, returns its result and consumes the handle. `refresh_interval` overrides the default interval. [AST:python/cocoindex/_internal/app.py:L173]

```python
class UpdateHandle(Generic[R]):              # also Awaitable[R]
    def stats(self) -> UpdateStats | None: ...                       # None before the update starts
    async def watch(self) -> AsyncIterator[UpdateSnapshot[R]]: ...   # RUNNING while in progress, READY when caught up
    async def result(self) -> R: ...

class DropHandle:                            # stats(), watch(); awaitable result() -> None
    async def result(self) -> None: ...
```
[AST:python/cocoindex/_internal/app.py:L55] · [AST:python/cocoindex/_internal/app.py:L159]

`App.drop()` awaits its own core handle and returns `None`, so no public method hands you a `DropHandle`.

```python
class UpdateStatus(StrEnum):   RUNNING = "running"; READY = "ready"
class ComponentStats(NamedTuple):   # num_execution_starts, num_unchanged, num_adds, num_deletes, num_reprocesses, num_errors (all int)
    # properties: num_processed, num_finished, num_in_progress
class UpdateStats(NamedTuple):      # by_component: dict[str, ComponentStats]; property total -> ComponentStats
class UpdateSnapshot(NamedTuple, Generic[R]):   # stats: UpdateStats, status: UpdateStatus, result: R | None
```
[AST:python/cocoindex/_internal/update_stats.py:L136] · [AST:python/cocoindex/_internal/update_stats.py:L141] · [AST:python/cocoindex/_internal/update_stats.py:L166] · [AST:python/cocoindex/_internal/update_stats.py:L186]

### stats_group

```python
@contextlib.contextmanager
def stats_group(title: str, *, report_to_stdout: bool | timedelta = False) -> Generator[StatsGroupHandle, None, None]: ...

class StatsGroupHandle:     # stats() and watch(), as on UpdateHandle; no result()
```
[AST:python/cocoindex/_internal/component_ctx.py:L481] · [AST:python/cocoindex/_internal/update_stats.py:L239]

Reports what is mounted inside the block separately, under `title`. It is a plain `with` block even though its body awaits:

```python
with coco.stats_group("Indexing docs") as sg:
    await coco.mount_each(process_file, files.items(), target)
async for snap in sg.watch():
    ...
```
Leaving the block does not wait: the group becomes ready once all its members are [SRC:python/cocoindex/_internal/component_ctx.py:L488]. A failure inside the group still counts in the enclosing report's final status [SRC:python/cocoindex/_internal/component_ctx.py:L494].

## Environment

`Environment` is the cocoindex runtime: it owns settings, an asyncio event loop, a `ContextProvider` and an exception handler. The default environment is a `LazyEnvironment` reached through `coco.start()` / `coco.stop()` (or `coco.runtime()` as a context manager); building one yourself is rare. [AST:python/cocoindex/_internal/environment.py:L210]

```python
class Environment:
    def __init__(
        self,
        settings: setting.Settings,
        *,
        name: str | None = None,
        context_provider: ContextProvider | None = None,
        event_loop: asyncio.AbstractEventLoop | None = None,
        exception_handler: ExceptionHandler | None = None,
        info: EnvironmentInfo | None = None,      # internal bookkeeping class; leave it out
    ): ...

    # properties: name, settings, context_provider, event_loop, async_context, exception_handler
    def get_context(self, key: ContextKey[T]) -> T: ...
    def close(self) -> None: ...
```
`__init__` [SRC:python/cocoindex/_internal/environment.py:L241] · `get_context` [SRC:python/cocoindex/_internal/environment.py:L299] · `close` [SRC:python/cocoindex/_internal/environment.py:L307] · `EnvironmentInfo` [AST:python/cocoindex/_internal/environment.py:L159]

- `get_context(key)` reads a lifespan value outside components, for example to share one connection pool between indexing and query code [SRC:python/cocoindex/_internal/environment.py:L302].
- `close()` releases the database at `settings.db_path` once in-flight writes finish, so it can be opened again in this process. Later operations on the environment fail, and context values are not closed [SRC:python/cocoindex/_internal/environment.py:L310].
- `Settings.db_path` is **required**: `Environment.__init__` raises `ValueError("Settings.db_path must be provided")` when it is unset [SRC:python/cocoindex/_internal/environment.py:L250].
- `Settings.from_env()` reads only `COCOINDEX_LMDB_MAX_DBS` and `COCOINDEX_LMDB_MAP_SIZE`, not `COCOINDEX_DB` [SRC:python/cocoindex/_internal/setting.py:L122]. The default environment fills an unset `db_path` from `COCOINDEX_DB` when it starts, and raises `ValueError` when that is unset too [SRC:python/cocoindex/_internal/environment.py:L434]. So with the default environment, set `COCOINDEX_DB=/path/to/state.lmdb` or `builder.settings.db_path` in your lifespan. When you construct an `Environment` yourself, pass `coco.Settings(db_path=pathlib.Path("state.lmdb"))` or `coco.Settings.from_env(db_path=pathlib.Path("state.lmdb"))`.

## EnvironmentBuilder + lifespan

`@coco.lifespan` registers a function that builds the environment. It runs once when the environment starts; lifespan-scoped resources live until `stop()`.

```python
class EnvironmentBuilder:
    def __init__(self, settings: setting.Settings | None = None): ...   # default: Settings.from_env()
    @property
    def settings(self) -> setting.Settings: ...
    def provide(self, key: ContextKey[Any], value: Any) -> Any: ...
    def provide_with(self, key: ContextKey[Any], cm: ContextManager[Any]) -> Any: ...
    async def provide_async_with(self, key: ContextKey[Any], cm: AsyncContextManager[Any]) -> Any: ...
    def set_exception_handler(self, handler: ExceptionHandler) -> None: ...
```
[AST:python/cocoindex/_internal/environment.py:L114] · `provide` [SRC:python/cocoindex/_internal/environment.py:L130] · `provide_with` [SRC:python/cocoindex/_internal/environment.py:L133] · `provide_async_with` [SRC:python/cocoindex/_internal/environment.py:L136] · `set_exception_handler` [SRC:python/cocoindex/_internal/environment.py:L141]

```python
LifespanFn = (
    Callable[[EnvironmentBuilder], Iterator[None]]
  | Callable[[EnvironmentBuilder], AsyncIterator[None]]
)

@overload
def lifespan(fn: LifespanFn) -> LifespanFn: ...
@overload
def lifespan(fn: None) -> Callable[[LifespanFn], LifespanFn]: ...
def lifespan(fn: LifespanFn | None = None) -> Any: ...
```
`LifespanFn` [SRC:python/cocoindex/_internal/environment.py:L145] · `lifespan` [AST:python/cocoindex/_internal/environment.py:L501], implementation [SRC:python/cocoindex/_internal/environment.py:L504]

Pattern:
```python
PG_DB = coco.ContextKey[asyncpg.Pool]("pg_db")

@coco.lifespan
async def env_lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    async with asyncpg.create_pool(DSN) as pool:
        builder.provide(PG_DB, pool)
        yield     # run the app
    # pool closes here on stop()
```

`provide_with` and `provide_async_with` enter the context manager on the provider's exit stack, so it is exited when the environment stops. Registering a second lifespan on the default environment replaces the first with a warning [SRC:python/cocoindex/_internal/environment.py:L372].

## start / stop / runtime

```python
async def start() -> None: ...           # Start the default environment and enter its lifespan
async def stop() -> None: ...            # Stop it and exit its lifespan
def start_blocking() -> None: ...        # Sync variant
def stop_blocking() -> None: ...         # Sync variant
async def default_env() -> Environment: ...  # Get the default environment (starting it if needed)
def runtime() -> _DualModeRuntime: ...   # private context-manager class: supports `with` and `async with`
```
`start` [AST:python/cocoindex/_internal/api.py:L734] · `stop` [AST:python/cocoindex/_internal/api.py:L739] · `start_blocking` [AST:python/cocoindex/_internal/api.py:L744] · `stop_blocking` [AST:python/cocoindex/_internal/api.py:L749] · `default_env` [AST:python/cocoindex/_internal/api.py:L754] · `runtime` [AST:python/cocoindex/_internal/api.py:L786]

```python
# Sync code
with coco.runtime():
    app.update_blocking()

# Async code
async with coco.runtime():
    await app.update()
```

`runtime()` raises if you call the sync form from inside a running event loop. `cocoindex._internal.environment` has functions also named `start` [AST:python/cocoindex/_internal/environment.py:L520] and `stop` [AST:python/cocoindex/_internal/environment.py:L527]: they are internal, and `start` there returns the `Environment`. Use the `coco.` ones.

## @coco.fn

`coco.fn` is a singleton instance of the private class `_FunctionDecorator`. It is the decorator `@coco.fn(...)` and carries the `as_async` variant. [SRC:python/cocoindex/_internal/function.py:L2445] · `__call__` [SRC:python/cocoindex/_internal/function.py:L2194] (its implementation: [SRC:python/cocoindex/_internal/function.py:L2210]) · `as_async` [SRC:python/cocoindex/_internal/function.py:L2318] (its implementation: [SRC:python/cocoindex/_internal/function.py:L2361])

```python
# @coco.fn: preserves sync/async (sync fn -> SyncFunction, async fn -> AsyncFunction)
@coco.fn                                                # bare
@coco.fn(memo=True)                                     # memoize results
@coco.fn(memo=True, memo_key={"logger": None, "cfg": lambda c: c.model})  # leave an argument out of the key, or map it
@coco.fn(version=2)                                     # explicit version for change tracking
@coco.fn(logic_tracking="self")                         # "full" (default), "self" or None
@coco.fn(deps={"prompt": SYSTEM_PROMPT, "model": MODEL_NAME})  # values the body does not show

# @coco.fn.as_async: always yields an AsyncFunction, for a sync or an async function;
# the only form that takes batching, rate limiting and runners
@coco.fn.as_async
@coco.fn.as_async(batching=True, max_batch_size=64)     # the function takes list[T], returns list[R]
@coco.fn.as_async(runner=coco.GPU)                      # run through a Runner
@coco.fn.as_async(batching=True, max_in_flight=4, rate_limiter=LIMITER)
```

```python
@overload
def __call__(self, *, memo: bool = False, memo_key: MemoKeySpec = None, version: int | None = None,
             logic_tracking: LogicTracking = "full", deps: Any = None) -> _AutoFunctionBuilder: ...
@overload
def __call__(self, fn: AsyncCallable[P, R_co], /) -> AsyncFunction[P, R_co]: ...
@overload
def __call__(self, fn: Callable[P, R_co], /) -> SyncFunction[P, R_co]: ...

def as_async(self, fn=None, /, *, memo: bool = False, memo_key: MemoKeySpec = None,
             batching: bool = False, max_batch_size: int | None = None, max_in_flight: int | None = None,
             rate_limiter: RateLimiterSpec = None, runner: Runner | None = None,
             version: int | None = None, logic_tracking: LogicTracking = "full", deps: Any = None) -> Any: ...
```

`__call__` has three overloads. The keyword form returns a decorator, an instance of the private class `_AutoFunctionBuilder` [SRC:python/cocoindex/_internal/function.py:L2194]: it turns an async function into an `AsyncFunction` and a sync one into a `SyncFunction` [SRC:python/cocoindex/_internal/function.py:L2153]. The two direct forms, which the bare `@coco.fn` uses, take `fn` alone: an async function gives an `AsyncFunction` [SRC:python/cocoindex/_internal/function.py:L2205], a sync one a `SyncFunction` [SRC:python/cocoindex/_internal/function.py:L2209].

`MemoKeySpec` is the internal alias `Mapping[str, Callable[[Any], Any] | None] | None` [SRC:python/cocoindex/_internal/function.py:L99]. `RateLimiterSpec` is the internal alias `RateLimiter | Callable[[Any], RateLimiter | None] | None` [SRC:python/cocoindex/_internal/function.py:L95].

**`@coco.fn(...)` accepts none of `batching`, `max_batch_size`, `max_in_flight`, `rate_limiter` and `runner`.** Its implementation names them, and any one that is set raises `ValueError("@coco.fn does not support batching, ...")` at decoration time, for a sync or an async function [SRC:python/cocoindex/_internal/function.py:L2298]. Use `@coco.fn.as_async`.

Behavior:
- **Memoization** (`memo=True`): skips execution when the inputs are unchanged. The memo is used only when the call happens inside a processing component: outside one the function simply runs [SRC:python/cocoindex/_internal/function.py:L1007].
- **`memo_key`**: per parameter, `None` leaves the argument out of the memo key and a callable maps its value to what is fingerprinted [SRC:python/cocoindex/_internal/function.py:L2235].
- **`version`**: when set, the integer replaces the fingerprint of the code. Bump it to force re-execution even when the code looks the same [SRC:python/cocoindex/_internal/function.py:L2246].
- **`logic_tracking`**: see below.
- **`deps`**: external values the logic depends on but the body does not show, such as a module-level prompt. Snapshotted **once at decoration time**, not per call: pass per-call values as arguments [SRC:python/cocoindex/_internal/function.py:L2274]. Raises `ValueError` with `logic_tracking=None`.
- **Adopting tracking later does not invalidate old entries.** Decorating a function that memoized callers already stored entries for, or raising its mode from `None`, leaves those entries valid: ship the change with a `version` bump or a memo-key change on the callers [SRC:python/cocoindex/_internal/function.py:L2253].

### LogicTracking

```python
LogicTracking: TypeAlias = Literal["full", "self"] | None
```
[SRC:python/cocoindex/_internal/function.py:L91]

- `"full"` (default): tracks the function's own code and every `@coco.fn` function reached while it runs, even through plain helpers.
- `"self"`: tracks the function's own code only.
- `None`: no logic tracking. **Incompatible with `deps`.**

A plain helper without `@coco.fn` is not tracked: editing it re-runs nothing. Decorate every function whose code should count [SRC:docs/src/content/docs/programming_guide/function.mdx:L94].

```python
def my_fn(*, tracking: coco.LogicTracking = "full"):
    return coco.fn(logic_tracking=tracking)
```

To carry a callback's logic through `"self"` and `None` layers, see `logic_propagated_to_callers` in [memoization.md](memoization.md#logic-dependencies).

## Batching and rate limits

With `@coco.fn.as_async(batching=True)` the function receives `list[T]` and returns `list[R]`, while callers pass one item and await one result.

- `max_batch_size` caps a batch.
- `max_in_flight` caps the batches running at once and must be positive. With `None` (the default) a full batch starts as soon as it fills, and the next partial batch only once every running batch has finished [SRC:python/cocoindex/_internal/function.py:L2387].
- `rate_limiter` is a `RateLimiter` (see [resources.md](resources.md#ratelimiter--cocoindexresourcesrate_limit)) that each **batch** takes one token from. For a limiter kept on the instance, pass a callable that receives `self` and returns the limiter or `None` [SRC:python/cocoindex/_internal/function.py:L2393].

```python
from cocoindex.resources.rate_limit import RateLimiter

LIMITER = RateLimiter(5.0)      # 5 batches per second

@coco.fn.as_async(batching=True, max_batch_size=32, max_in_flight=2, rate_limiter=LIMITER)
async def embed(texts: list[str]) -> list[list[float]]:
    try:
        return await call_provider(texts)
    except PayloadTooLarge as err:
        raise coco.RetryWithSmallerBatch() from err
```

`coco.RetryWithSmallerBatch` is an exception to raise from a batched function's body: the engine retries the work as smaller batches. It is safe at any batch size: at one item the engine raises `err`, the cause, as that item's failure. [AST:python/cocoindex/_internal/batching.py:L31]

## Runners and the GPU pool

```python
class Runner(ABC):                       # base class: implement both methods
    def __init__(self) -> None: ...
    def get_queue(self) -> core.BatchQueue: ...     # batch queue shared by the functions using this runner
    @abstractmethod
    async def run(self, fn: Callable[P, Coroutine[Any, Any, R]], *args: P.args, **kwargs: P.kwargs) -> R: ...
    @abstractmethod
    async def run_sync_fn(self, fn: Callable[P, R], *args: P.args, **kwargs: P.kwargs) -> R: ...

class GPURunner(Runner):
    def __init__(self, fraction: float = 1.0) -> None: ...        # ValueError unless 0 < fraction <= 1.0
    def __call__(self, fraction: float = 1.0) -> GPURunner: ...   # coco.GPU(0.5)

GPU = GPURunner(fraction=1.0)

def configure_gpu_pool(num_gpus: int) -> None: ...
def current_gpu() -> int | None: ...
def current_gpus() -> list[int]: ...
def current_gpu_fraction() -> float | None: ...
```
`Runner` [AST:python/cocoindex/_internal/runner.py:L36] · `GPURunner` [AST:python/cocoindex/_internal/runner.py:L405] · `GPU` [SRC:python/cocoindex/_internal/runner.py:L527] · `configure_gpu_pool` [AST:python/cocoindex/_internal/runner.py:L373] · `current_gpu` [AST:python/cocoindex/_internal/runner.py:L324] · `current_gpus` [AST:python/cocoindex/_internal/runner.py:L330] · `current_gpu_fraction` [AST:python/cocoindex/_internal/runner.py:L335]

```python
coco.configure_gpu_pool(num_gpus=2)          # before any GPU function runs

@coco.fn.as_async(batching=True, runner=coco.GPU(0.5), max_batch_size=64)
def embed_batch(texts: list[str]) -> list[NDArray]:
    device = f"cuda:{coco.current_gpu()}"
    ...
```

- `GPU` is not a single-slot lock. Each call acquires its fraction of one GPU from a pool, so calls that ask for `0.5` share a GPU two at a time, and a pool of `n` GPUs runs `n` full-GPU calls at once [SRC:python/cocoindex/_internal/runner.py:L459] [SRC:python/cocoindex/_internal/runner.py:L96].
- `configure_gpu_pool(num_gpus)` replaces the default pool. Call it before any GPU function runs [SRC:python/cocoindex/_internal/runner.py:L374].
- By default the work stays in this process: a sync function runs on a thread pool kept for GPU work, an async function on the event loop [SRC:python/cocoindex/_internal/runner.py:L500] [SRC:python/cocoindex/_internal/runner.py:L470]. `COCOINDEX_RUN_GPU_IN_SUBPROCESS=1` runs both in worker processes; the function and its arguments must then be picklable [SRC:python/cocoindex/_internal/runner.py:L440] [SRC:python/cocoindex/_internal/runner.py:L260].
- `CUDA_VISIBLE_DEVICES` is left unset in both modes, so `cuda:{coco.current_gpu()}` names the same device [SRC:python/cocoindex/_internal/runner.py:L417].

### GPUPool

`coco.GPUPool` is declared in the Rust extension's type stub and re-exported by the API module [SRC:python/cocoindex/_internal/api.py:L100]. You seldom touch it: `configure_gpu_pool` builds one. What the stub declares:

```python
class GPUPool:
    def __init__(self, num_gpus: int) -> None: ...
    @property
    def num_gpus(self) -> int: ...
    async def acquire(self, fraction: float) -> int: ...            # take a fraction of a GPU, get the GPU id
    async def acquire_full(self, gpu_count: int) -> list[int]: ...  # take whole, fully free GPUs
    def release(self, gpu_id: int, fraction: float) -> None: ...
    @staticmethod
    def default() -> GPUPool: ...
```
[SRC:python/cocoindex/_internal/core.pyi:L849] · `acquire` [SRC:python/cocoindex/_internal/core.pyi:L853] · `acquire_full` [SRC:python/cocoindex/_internal/core.pyi:L859] · `release` [SRC:python/cocoindex/_internal/core.pyi:L867] · `default` [SRC:python/cocoindex/_internal/core.pyi:L874]

## Mount APIs

All mount APIs need an active `ComponentContext`: call them from a `@coco.fn` running under `App.update()` or a mount. `mount`, `mount_each` and `use_mount` raise `RuntimeError` inside a live component's `process_live` (use the operator there) [SRC:python/cocoindex/_internal/live_component.py:L94].

```python
class ComponentMountHandle:
    """Handle for processing unit(s) started with mount() / mount_each()."""
    async def ready(self) -> None: ...     # may be called several times
```
[AST:python/cocoindex/_internal/api.py:L158] · `ready` [SRC:python/cocoindex/_internal/api.py:L172]

### mount

```python
async def mount(processor_fn: AnyCallable[P, Any], *args, **kwargs) -> ComponentMountHandle: ...
async def mount(subpath: ComponentSubpath, processor_fn: AnyCallable[P, Any], *args, **kwargs) -> ComponentMountHandle: ...
```
[AST:python/cocoindex/_internal/api.py:L359] (implementation `mount(*pos_args: Any, **kwargs: Any)` at [SRC:python/cocoindex/_internal/api.py:L375]) · `AnyCallable[P, R]` is the internal alias `Callable[P, Coroutine[Any, Any, R]] | Callable[P, R]` [SRC:python/cocoindex/_internal/function.py:L89]

Mounts a processing unit in the background. The subpath defaults to `coco.Symbol(processor_fn.__name__)`; a function without a `__name__` needs an explicit one, or `TypeError` is raised [SRC:python/cocoindex/_internal/api.py:L411]. Pass a `LiveComponent` class to mount a live component.

### mount_each

```python
async def mount_each(fn: AnyCallable[Concatenate[T, P], Any], items: _ItemsType[T], *args, **kwargs) -> ComponentMountHandle: ...
async def mount_each(subpath: ComponentSubpath, fn, items, *args, **kwargs) -> ComponentMountHandle: ...
# _ItemsType[T] = Iterable[tuple[StableKey, T]] | AsyncIterable[tuple[StableKey, T]] | LiveMapFeed[StableKey, T]
```
[AST:python/cocoindex/_internal/api.py:L454] (implementation at [SRC:python/cocoindex/_internal/api.py:L472]) · `_ItemsType` [SRC:python/cocoindex/_internal/api.py:L446]

One independent component per item; the item value is the function's first argument. `fn` may also be a `LiveComponent` class: one instance is then created per item [SRC:python/cocoindex/_internal/api.py:L485]. Keys must be unique within one call: a repeated key from a plain iterable raises `coco.AlreadyDeclaredError` [SRC:python/cocoindex/_internal/api.py:L498]. A `LiveMapFeed` or `LiveMapView` is mounted as a live component; see [live-components.md](live-components.md) for what it does in a one-shot update.

### use_mount

```python
async def use_mount(processor_fn: AsyncCallable[P, ResolvesTo[ReturnT]], *args, **kwargs) -> ReturnT: ...
async def use_mount(processor_fn: Callable[P, ResolvesTo[ReturnT]], *args, **kwargs) -> ReturnT: ...
async def use_mount(processor_fn: AsyncCallable[P, ReturnT], *args, **kwargs) -> ReturnT: ...
async def use_mount(processor_fn: Callable[P, ReturnT], *args, **kwargs) -> ReturnT: ...
# and the same four with a leading `subpath: ComponentSubpath`
```
[AST:python/cocoindex/_internal/api.py:L190] (implementation at [SRC:python/cocoindex/_internal/api.py:L241])

Mounts a dependent unit and returns its result. The child cannot refresh on its own: running it again means running the parent again. A child that returns a pending provider (`ResolvesTo[T]`) is typed as the resolved `T`. `use_mount` does not take a `LiveComponent` class: use `mount` [SRC:python/cocoindex/_internal/api.py:L290].

### mount_target

```python
async def mount_target(
    target_state: TargetState[TargetHandler[_ValueT, Any, _ChildHandlerT]],
) -> TargetStateProvider[_ValueT, _ChildHandlerT]: ...
```
[AST:python/cocoindex/_internal/api.py:L696]

`use_mount` combined with `declare_target_state_with_child`. The component subpath comes from the target's globally unique key. `_ValueT` and `_ChildHandlerT` are type variables. See [target-state.md](target-state.md).

### map

```python
async def map(
    fn: Callable[Concatenate[T, P], Coroutine[Any, Any, ReturnT]],
    items: Iterable[T] | AsyncIterable[T],
    *args: P.args, **kwargs: P.kwargs,
) -> list[ReturnT]: ...
```
[AST:python/cocoindex/_internal/api.py:L611]

Runs `fn` on every item concurrently: no components, no checkpoints. Once a task has started, `map` waits for it even when another one fails, and then raises the first failure in input order [SRC:python/cocoindex/_internal/api.py:L622].

## ComponentSubpath

```python
class ComponentSubpath:
    def __init__(self, *key_parts: StableKey) -> None: ...
    @property
    def parts(self) -> tuple[StableKey, ...]: ...
    def __enter__(self) -> ComponentSubpath: ...
    def __truediv__(self, part: StableKey) -> ComponentSubpath: ...   # subpath / "child"

def component_subpath(*key_parts: StableKey) -> ComponentSubpath: ...
```
[AST:python/cocoindex/_internal/component_ctx.py:L292] · `component_subpath` [AST:python/cocoindex/_internal/component_ctx.py:L348]

```python
# (1) As first argument to mount / mount_each / use_mount
await coco.mount(coco.component_subpath("process", filename), process_file, file, target)

# (2) As a context manager: prefixes every mount call inside the block
with coco.component_subpath("process_files"):
    for f in files:
        await coco.mount(coco.component_subpath(str(f.file_path.path)), process_file, f, target)
```

## Component context helpers

```python
def get_component_context() -> ComponentContext: ...
def use_context(key: ContextKey[T]) -> T: ...
```
`get_component_context` [AST:python/cocoindex/_internal/component_ctx.py:L455] · `use_context` [AST:python/cocoindex/_internal/component_ctx.py:L423] · `ComponentContext` [AST:python/cocoindex/_internal/component_ctx.py:L74]

Both raise `RuntimeError` outside a component; `use_context` raises `KeyError` for a key the lifespan did not provide [SRC:python/cocoindex/_internal/component_ctx.py:L437]. Treat `ComponentContext` as opaque. Its one method to call is `attach()`, the bridge to another thread [SRC:python/cocoindex/_internal/component_ctx.py:L254]:

```python
ctx = coco.get_component_context()
with ThreadPoolExecutor() as executor:
    def task():
        with ctx.attach():
            ...   # coco APIs work here, off the asyncio loop
    executor.submit(task)
```

## Exception handlers

```python
@contextlib.asynccontextmanager
async def exception_handler(handler: ExceptionHandler) -> AsyncIterator[None]: ...

ExceptionHandler: TypeAlias = Callable[[BaseException, "ExceptionContext"], None | Awaitable[None]]

@dataclass(frozen=True, slots=True)
class ExceptionContext:
    env_name: str
    stable_path: str
    processor_name: str | None
    mount_kind: Literal["mount", "mount_each", "delete_background", "process_live"]   # alias MountKind
    parent_stable_path: str | None
    is_background: bool
    source: Literal["component", "handler"]
    original_exception: BaseException | None
```
`exception_handler` [AST:python/cocoindex/_internal/component_ctx.py:L524] · `ExceptionHandler` [SRC:python/cocoindex/_internal/component_ctx.py:L42] · `ExceptionContext` [AST:python/cocoindex/_internal/component_ctx.py:L62] · `MountKind` (internal alias) [SRC:python/cocoindex/_internal/component_ctx.py:L56]

A handler receives failures of components mounted in the background within its scope. Set one for the whole environment with `builder.set_exception_handler(handler)`, or one for a block with `async with coco.exception_handler(handler): ...`. A block's handler covers what `mount` and `mount_each` start in the block, also in a function called there [SRC:docs/src/content/docs/advanced_topics/exception_handlers.mdx:L276], and what a live component started there updates or deletes through its operator [SRC:python/cocoindex/_internal/live_component.py:L380]. It does not cover what a component mounts itself with `mount` or `mount_each`: for that, set the environment's handler, or a block inside that component [SRC:python/cocoindex/_internal/component_ctx.py:L388]. Some failures go to no handler: a failing `use_mount` or `mount_target` raises where you await it [SRC:docs/src/content/docs/advanced_topics/exception_handlers.mdx:L168]; an exception that leaves `process_live` before `mark_ready()` fails the component that mounted the live one, and one that leaves it later is only logged [SRC:rust/core/src/engine/live_component.rs:L1030].

- The handler gets the **original exception object**, with its traceback. Failures of the engine itself arrive as `RuntimeError`, `ValueError` or `DeadlineExceededError` [SRC:python/cocoindex/_internal/component_ctx.py:L162].
- The innermost handler runs first. **Returning swallows the failure; raising hands the new exception to the next outer handler**, with `source="handler"` and the component's failure in `original_exception`. On the first call `original_exception` is `None` [SRC:python/cocoindex/_internal/component_ctx.py:L229].
- **When every handler raises, the last exception propagates** and `handle.ready()` raises it [SRC:python/cocoindex/_internal/component_ctx.py:L173].
- With no handler at all the failure is logged at `ERROR` and does not propagate. It still counts as unhandled, which makes `cocoindex update` exit with status 1 [SRC:python/cocoindex/_internal/component_ctx.py:L192].
- `mount_kind="process_live"` marks a failure while a live component was running. Cancellation never reaches a handler [SRC:python/cocoindex/_internal/component_ctx.py:L237].

```python
async def on_error(exc: BaseException, ctx: coco.ExceptionContext) -> None:
    if isinstance(exc, MalformedDocument):
        log.warning("skipped %s: %s", ctx.stable_path, exc)
        return          # swallowed
    raise exc           # next handler, or out through handle.ready()
```

## Persistent component state

```python
@overload
def use_state(key: StableKey, initial_value: Any = None) -> StateHandle[Any]: ...
@overload
def use_state(key: StableKey, initial_value: _StateT | None = None, *, type_hint: type[_StateT]) -> StateHandle[_StateT]: ...
def use_state(key: StableKey, initial_value: Any = None, *, type_hint: type[Any] | None = None) -> StateHandle[Any]: ...

class StateHandle(Generic[_StateT]):
    @property
    def value(self) -> _StateT: ...      # assign to .value to store a new value for the next run
```
`use_state` [AST:python/cocoindex/_internal/api.py:L842] · `StateHandle` [AST:python/cocoindex/_internal/api.py:L806]

Keeps a value per component between runs. The first run sees `initial_value`; later runs see what the previous run left.

```python
cur = coco.use_state("cursor", type_hint=Cursor, initial_value=Cursor(0, "init"))
cur.value = Cursor(cur.value.pos + 1, "next")
```

- The value is serialized once, when the component commits, so an object that cannot be serialized fails there and not at the assignment [SRC:python/cocoindex/_internal/api.py:L864].
- It raises `RuntimeError` inside a `with coco.component_subpath()` block and inside a memoized function that you call, also through a plain function it calls [SRC:python/cocoindex/_internal/api.py:L922] [SRC:python/cocoindex/_internal/api.py:L927]. A mounted component whose own function has `memo=True` may use it. Declaring one key twice in one run raises `AlreadyDeclaredError` (the docstring still says `RuntimeError`) [SRC:python/cocoindex/_internal/api.py:L933].

## Timeouts and cancellation

```python
@contextlib.contextmanager
def timeout(duration: timedelta) -> Iterator[None]: ...
def check_cancellation() -> None: ...
DeadlineExceededError            # subclass of TimeoutError
```
`timeout` [AST:python/cocoindex/_internal/deadline.py:L36] · `check_cancellation` [AST:python/cocoindex/_internal/deadline.py:L50] · `DeadlineExceededError` [SRC:python/cocoindex/_internal/deadline.py:L15], declared [SRC:python/cocoindex/_internal/core.pyi:L25]

```python
with coco.timeout(datetime.timedelta(minutes=5)):
    result = await app.update()
```

The deadline is cooperative: it is checked at CocoIndex's own checkpoints. Call `coco.check_cancellation()` in a long loop of your own to add one; it raises `DeadlineExceededError` once the deadline has passed. `timeout` takes a `timedelta` only and raises `TypeError` for a number [SRC:python/cocoindex/_internal/deadline.py:L39]. Nested deadlines keep the earlier one [SRC:python/cocoindex/_internal/deadline.py:L153]. A live component's `process_live` runs without the caller's deadline [SRC:python/cocoindex/_internal/live_component.py:L107].

## Repeated declarations

`coco.AlreadyDeclaredError` is a `ValueError` subclass, declared in the Rust extension's type stub with no members of its own [SRC:python/cocoindex/_internal/core.pyi:L26] and re-exported by the API module [SRC:python/cocoindex/_internal/api.py:L21]. You meet it when `mount_each` gets a key twice, when `use_state` declares a key twice in one run, and when a `ContextKey` name is reused [SRC:python/cocoindex/_internal/context_keys.py:L107].
