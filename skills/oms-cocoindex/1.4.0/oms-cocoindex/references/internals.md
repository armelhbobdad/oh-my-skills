# Internal names

Names from the source that **`cocoindex.__all__` does not list** (the `start` and `stop` it lists are other functions than the two below). Apart from the two `_FunctionDecorator` entries, which are `@coco.fn` and `@coco.fn.as_async`, do not treat them as public API: they are here so that you can recognize one in a traceback or in connector code, and they can change in any release. Nothing else here is reachable as `coco.<name>`.

Import one, when you must, from the module it is listed under, such as `from cocoindex._internal.live_component import is_live_component_class`. The internal names of a connector are in that connector's section ([connectors.md](connectors.md)).

## `cocoindex._internal.batching`

- `class BatchItemFailure`: Sentinel in a batch output list marking that single item's failure. [AST:python/cocoindex/_internal/batching.py:L69]
- `def split_cause(e: RetryWithSmallerBatch) -> BaseException`: The error of a single item that could not be split further. [AST:python/cocoindex/_internal/batching.py:L86]
- `def wrap_batch_fn_async(fn: Callable[[list[Any]], Awaitable[list[Any]]]) -> Callable[[list[Any]], Coroutine[Any, Any, list[Any]]]`: Adds the split-and-retry of `RetryWithSmallerBatch` to an async batch function. [AST:python/cocoindex/_internal/batching.py:L96]
- `def wrap_batch_fn_sync(fn: Callable[[list[Any]], list[Any]]) -> Callable[[list[Any]], list[Any]]`: Adds the split-and-retry of `RetryWithSmallerBatch` to a sync batch function. [AST:python/cocoindex/_internal/batching.py:L107]

## `cocoindex._internal.component_ctx`

- `class ExceptionHandlerChain(NamedTuple)`: One handler and the chain of those outside it. [AST:python/cocoindex/_internal/component_ctx.py:L48]
- `MountKind: TypeAlias = Literal["mount", "mount_each", "delete_background", "process_live"]`: What started a component; the type of `ExceptionContext.mount_kind`. [SRC:python/cocoindex/_internal/component_ctx.py:L56]
- `def get_context_from_ctx() -> ComponentContext`: Get the current ComponentContext from ContextVar. [AST:python/cocoindex/_internal/component_ctx.py:L402]
- `def build_child_path(parent_ctx: ComponentContext, subpath: ComponentSubpath) -> core.StablePath`: Build the child path from parent context and subpath. [AST:python/cocoindex/_internal/component_ctx.py:L413]
- `async def next_id(key: StableKey = None) -> int`: The next unique integer for a key; `cocoindex.resources.id` builds on it. [AST:python/cocoindex/_internal/component_ctx.py:L537]

## `cocoindex._internal.context_keys`

- `def resolve_awaitables_sync(items: list[Any], running_loop_error_msg: str) -> list[Any]`: Resolves the awaitables in a list from sync code. [AST:python/cocoindex/_internal/context_keys.py:L28]

## `cocoindex._internal.data_dep`

- `DataDepValidator = Callable[[Any, Any], "MemoStateOutcome | Awaitable[MemoStateOutcome]"]`: Type of the `validate=` callable of `DataDep`; see [memoization.md](memoization.md#data-dependencies-experimental). [SRC:python/cocoindex/_internal/data_dep.py:L42]
- `StoredDataDep = tuple[core.Fingerprint, core.Fingerprint, core.Fingerprint, core.StoredValue, core.StoredValue,]`: A data dependency as the engine hands it over: three fingerprints, the key and the state. [SRC:python/cocoindex/_internal/data_dep.py:L233]
- `RefreshedDataDep = tuple[core.Fingerprint, core.Fingerprint, Any, Any]`: A data dependency as it is handed back after validation. [SRC:python/cocoindex/_internal/data_dep.py:L245]
- `class DataDepValidation(NamedTuple)`: Outcome of validating the data dependencies of one memo entry. [AST:python/cocoindex/_internal/data_dep.py:L259]
- `def decode_stored_data_deps(stored: Sequence[StoredDataDep], *, where: str) -> list[_DecodedDataDep] | None`: Looks each stored record's kind up and deserializes its key and state. [AST:python/cocoindex/_internal/data_dep.py:L265]
- `def validate_data_deps_sync(decoded: Sequence[_DecodedDataDep], verdicts: core.DataDepVerdicts, *, running_loop_error_msg: str) -> DataDepValidation`: Runs the validators of the records not validated yet, one after the other. [AST:python/cocoindex/_internal/data_dep.py:L364]
- `async def validate_data_deps_async(decoded: Sequence[_DecodedDataDep], verdicts: core.DataDepVerdicts) -> DataDepValidation`: Runs the validators of the records not validated yet, concurrently. [AST:python/cocoindex/_internal/data_dep.py:L380]
- `async def validate_stored_data_deps(verdicts: core.DataDepVerdicts, path: str, stored: list[StoredDataDep]) -> tuple[list[RefreshedDataDep], bool, bool]`: Entry point of the engine for validating stored data dependencies. [AST:python/cocoindex/_internal/data_dep.py:L395]

## `cocoindex._internal.deadline`

- `DeadlineContext = (core.DeadlineContext)`: The core deadline type, under one name. [SRC:python/cocoindex/_internal/deadline.py:L17]
- `RetryOn: TypeAlias = tuple[type[Exception], ...] | Callable[[Exception], bool]`: What `retry_transient` retries: exception types, or a predicate. [SRC:python/cocoindex/_internal/deadline.py:L32]
- `def deadline_for_engine() -> DeadlineContext`: The deadline to pass to a core engine call. [AST:python/cocoindex/_internal/deadline.py:L61]
- `def restore(deadline: DeadlineContext) -> Iterator[None]`: Temporarily restore a previously captured deadline context. [AST:python/cocoindex/_internal/deadline.py:L72]
- `def without_deadline() -> Iterator[None]`: Temporarily clear any active deadline. [AST:python/cocoindex/_internal/deadline.py:L82]
- `def remaining_seconds() -> float | None`: Return the remaining deadline time, or None when no deadline is active. [AST:python/cocoindex/_internal/deadline.py:L88]
- `def has_deadline() -> bool`: Return whether a deadline is currently active. [AST:python/cocoindex/_internal/deadline.py:L93]
- `def exponential_backoff(initial: float = 1.0, multiplier: float = 2.0, max_delay: float = 30.0, jitter: float = 0.0) -> Callable[[int], float]`: Return a backoff strategy: attempt index (0-based) to delay seconds. [AST:python/cocoindex/_internal/deadline.py:L98]
- `async def retry_transient(fn: Callable[[], Awaitable[_RetryResultT]], *, retry_on: RetryOn, max_attempts: int | None = None, timeout: timedelta | None = None, backoff: Callable[[int], float] | None = None, bound_attempt: bool = False, operation_name: str | None = None) -> _RetryResultT`: Retries a call on the failures you name, within an attempt cap, a timeout and the active deadline. [AST:python/cocoindex/_internal/deadline.py:L134]

## `cocoindex._internal.environment`

- `class EnvironmentInfo`: Bookkeeping of one environment, started or not. [AST:python/cocoindex/_internal/environment.py:L159]
- `def get_registered_environment_infos() -> list[EnvironmentInfo]`: Get all registered environment infos (that haven't been garbage collected). [AST:python/cocoindex/_internal/environment.py:L203]
- `class LazyEnvironment`: The environment that starts on first use; type of the default one. [AST:python/cocoindex/_internal/environment.py:L325]
- `async def start() -> Environment`: Starts the default environment and returns it. `coco.start()` is another function: it returns `None`. [AST:python/cocoindex/_internal/environment.py:L520]
- `async def stop() -> None`: Stops the default environment. Use `coco.stop()`. [AST:python/cocoindex/_internal/environment.py:L527]
- `def default_env_loop() -> asyncio.AbstractEventLoop`: The background event loop for sync callers. [AST:python/cocoindex/_internal/environment.py:L538]
- `def start_sync() -> Environment`: What `coco.start_blocking()` calls. [AST:python/cocoindex/_internal/environment.py:L643]
- `def stop_sync() -> None`: What `coco.stop_blocking()` calls. [AST:python/cocoindex/_internal/environment.py:L649]
- `def default_env_lazy() -> LazyEnvironment`: Get the default lazy environment. [AST:python/cocoindex/_internal/environment.py:L658]
- `def default_env_sync() -> Environment`: The default environment, from sync code. [AST:python/cocoindex/_internal/environment.py:L663]
- `def reset_default_env_for_tests() -> None`: Clears the registered default lifespan. [AST:python/cocoindex/_internal/environment.py:L667]
- `def get_event_loop_or_default() -> asyncio.AbstractEventLoop`: Get the running event loop, or the default background loop if none. [AST:python/cocoindex/_internal/environment.py:L676]

## `cocoindex._internal.function`

- `AsyncCallable: TypeAlias = Callable[P, Coroutine[Any, Any, R_co]]`: An async callable. [SRC:python/cocoindex/_internal/function.py:L88]
- `AnyCallable: TypeAlias = AsyncCallable[P, R_co] | Callable[P, R_co]`: A sync or async callable with the same parameters. [SRC:python/cocoindex/_internal/function.py:L89]
- `RateLimiterSpec: TypeAlias = (core.RateLimiter | Callable[[Any], core.RateLimiter | None] | None)`: Type of `rate_limiter=`: a `RateLimiter`, or a callable that takes `self`. [SRC:python/cocoindex/_internal/function.py:L95]
- `MemoKeyTransform: TypeAlias = Callable[[Any], Any]`: One callable of a `MemoKeySpec`. [SRC:python/cocoindex/_internal/function.py:L98]
- `MemoKeySpec: TypeAlias = Mapping[str, MemoKeyTransform | None] | None`: Type of `memo_key=`: parameter name to `None` or a callable. [SRC:python/cocoindex/_internal/function.py:L99]
- `class PreparedMemoKeySpec(NamedTuple)`: Precompiled memo-key plan for fast runtime application. [AST:python/cocoindex/_internal/function.py:L113]
- `class Function(Protocol[P, R_co])`: Protocol of what `@coco.fn` returns. [AST:python/cocoindex/_internal/function.py:L166]
- `class StateMethodsResult(NamedTuple)`: Result of calling memo state methods. [AST:python/cocoindex/_internal/function.py:L176]
- `class SyncFunction(Function[P, R_co])`: Sync function with optional memoization. [AST:python/cocoindex/_internal/function.py:L886]
- `class AsyncFunction(Function[P, R_co])`: Async function with optional memoization and batching/runner support. [AST:python/cocoindex/_internal/function.py:L1391]
- `_FunctionDecorator.__call__`: `@coco.fn` and `@coco.fn(...)`; see [component-api.md](component-api.md#cocofn). [SRC:python/cocoindex/_internal/function.py:L2194]
- `_FunctionDecorator.as_async`: `@coco.fn.as_async`; see [component-api.md](component-api.md#cocofn). [SRC:python/cocoindex/_internal/function.py:L2318]
- `def create_core_component_processor(fn: AnyCallable[P, R_co], env: Environment, path: core.StablePath, args: tuple[Any, ...], kwargs: dict[str, Any], /, deadline_context: DeadlineContext | None = None) -> core.ComponentProcessor[R_co]`: Builds the engine processor of one component. [AST:python/cocoindex/_internal/function.py:L2448]
- `def fn_ret_deserializer(fn: typing.Any) -> DeserializeFn`: A `DeserializeFn` for a function's return type. [AST:python/cocoindex/_internal/function.py:L2498]

## `cocoindex._internal.live_component`

- `def check_not_in_process_live(api_name: str) -> None`: Raises inside `process_live`; `mount` and its siblings call it. [AST:python/cocoindex/_internal/live_component.py:L84]
- `class ReadyAwaitable(Protocol)`: Anything with `async def ready()`. [AST:python/cocoindex/_internal/live_component.py:L138]
- `class LiveStream(Protocol[_M_co])`: See [live-components.md](live-components.md#livestream). [AST:python/cocoindex/_internal/live_component.py:L164]
- `class LiveStreamSubscriber(Protocol[_M_contra])`: See [live-components.md](live-components.md#livestream). [AST:python/cocoindex/_internal/live_component.py:L180]
- `def is_live_component_class(cls: Any) -> bool`: Whether a class has `process` and `process_live`. [AST:python/cocoindex/_internal/live_component.py:L210]

## `cocoindex._internal.memo_fingerprint`

- `class StateFnEntry(typing.NamedTuple)`: A state method paired with a deserializer for its `prev_state` parameter. [AST:python/cocoindex/_internal/memo_fingerprint.py:L44]
- `def canonical_module_name(obj: typing.Any) -> str`: `obj.__module__`, with `"__main__"` mapped to the script's basename. [AST:python/cocoindex/_internal/memo_fingerprint.py:L95]
- `def register_not_memo_keyable(typ: type) -> None`: Marks a third-party class as unusable in a memo key; see [memoization.md](memoization.md#memo-keys-for-your-own-types). [AST:python/cocoindex/_internal/memo_fingerprint.py:L443]
- `def unregister_memo_type(typ: type) -> None`: Removes a memo registration; see [memoization.md](memoization.md#memo-keys-for-your-own-types). [AST:python/cocoindex/_internal/memo_fingerprint.py:L465]
- `def fingerprint_call(func: typing.Callable[..., object], args: tuple[object, ...], kwargs: dict[str, object], state_methods: list[StateFnEntry], *, version: str | int | None = None, prefix_args: tuple[object, ...] = ()) -> core.Fingerprint`: Compute the deterministic fingerprint for a function call. [AST:python/cocoindex/_internal/memo_fingerprint.py:L667]

## `cocoindex._internal.runner`

- `async def execute_in_subprocess(gpu_ids: list[int], fraction: float, release: Callable[[], None], fn: Callable[..., R], /, *args: Any, **kwargs: Any) -> R`: Execute a function in a subprocess and return the result. [AST:python/cocoindex/_internal/runner.py:L249]
- `def in_subprocess() -> bool`: Check if we're running in a subprocess. [AST:python/cocoindex/_internal/runner.py:L304]
- `class EmptyContextThreadPoolExecutor(ThreadPoolExecutor)`: A thread pool whose workers start in an empty context. [AST:python/cocoindex/_internal/runner.py:L385]

## `cocoindex._internal.serde`

- `def enable_strict_serialize() -> None`: Enable strict serialization type checking (call once in test setup). [AST:python/cocoindex/_internal/serde.py:L225]
- `class DeserializationError(Exception)`: Raised when deserialization fails, wrapping the original exception with context. [AST:python/cocoindex/_internal/serde.py:L382]
- `DeserializeFn: TypeAlias = Callable[[bytes | memoryview], Any]`: Type of a function that turns stored bytes into a value. [SRC:python/cocoindex/_internal/serde.py:L386]
- `def qualified_name(fn: Any) -> str`: Return `module.qualname` for a function or method, or `repr(fn)` as fallback. [AST:python/cocoindex/_internal/serde.py:L390]
- `def make_deserialize_fn(type_hint: Any, source_label: str | None = None) -> DeserializeFn`: Builds a `DeserializeFn` for a type hint. [AST:python/cocoindex/_internal/serde.py:L403]
- `def serialize(value: Any) -> bytes`: Serializes a value the way CocoIndex stores it. [AST:python/cocoindex/_internal/serde.py:L507]
- `def get_deserialize_fn(type_hint: Any, source_label: str | None = None) -> DeserializeFn`: `make_deserialize_fn` with a cache. [AST:python/cocoindex/_internal/serde.py:L527]
- `def deserialize(data: bytes, type_hint: Any = Any) -> Any`: Reads back what `serialize` wrote. [AST:python/cocoindex/_internal/serde.py:L533]
- `def get_param_annotation(func: Any, position: int) -> Any`: Resolve the type annotation for the parameter at *position* in *func*. [AST:python/cocoindex/_internal/serde.py:L543]
- `def strip_non_existence_type(hint: Any) -> Any`: Removes `NonExistenceType` from a union hint. [AST:python/cocoindex/_internal/serde.py:L559]
- `def unwrap_element_type(hint: Any) -> Any`: The element type of a generic container hint. [AST:python/cocoindex/_internal/serde.py:L578]

## `cocoindex._internal.setting`

- `def get_default_db_path() -> pathlib.Path | None`: The path in `COCOINDEX_DB`, or `None`. [AST:python/cocoindex/_internal/setting.py:L12]

## `cocoindex._internal.target_state`

- `class TargetActionSinkFn(Protocol[ActionT_contra])`: Callback of `TargetActionSink.from_fn`. [AST:python/cocoindex/_internal/target_state.py:L156]
- `class AsyncTargetActionSinkFn(Protocol[ActionT_contra])`: Callback of `TargetActionSink.from_async_fn`. [AST:python/cocoindex/_internal/target_state.py:L164]
- `class LegacyTargetActionSinkFn(Protocol[ActionT_contra])`: Deprecated: callback that returns the child handlers. [AST:python/cocoindex/_internal/target_state.py:L172]
- `class LegacyAsyncTargetActionSinkFn(Protocol[ActionT_contra])`: Deprecated: async form of `LegacyTargetActionSinkFn`. [AST:python/cocoindex/_internal/target_state.py:L185]
- `class TargetActionSinkWithChildrenFn(Protocol[ActionT_contra])`: Deprecated: callback that fulfils child slots. [AST:python/cocoindex/_internal/target_state.py:L193]
- `class AsyncTargetActionSinkWithChildrenFn(Protocol[ActionT_contra])`: Deprecated: async callback that fulfils child slots. [AST:python/cocoindex/_internal/target_state.py:L203]
- `class ChildHandlerFn(Protocol[ActionT_contra, HandlerT_co])`: Type of `child_handler=`; see [target-state.md](target-state.md#container-targets-child_handler). [AST:python/cocoindex/_internal/target_state.py:L213]

## `cocoindex._internal.typing`

- `Fingerprintable = Union[None, bool, int, float, str, bytes, uuid.UUID, "Fingerprint", Sequence["Fingerprintable"], Mapping["Fingerprintable", "Fingerprintable"], set["Fingerprintable"],]`: What can be fingerprinted directly. [SRC:python/cocoindex/_internal/typing.py:L16]
- `class NotSetType`: Type of the "argument not given" sentinel. [AST:python/cocoindex/_internal/typing.py:L31]
- `def is_not_set(obj: Any) -> TypeIs[NotSetType]`: Guard for that sentinel. [AST:python/cocoindex/_internal/typing.py:L47]

## `cocoindex._internal.update_stats`

- `class DisplayMode(_enum.Enum)`: Where a progress display draws. [AST:python/cocoindex/_internal/update_stats.py:L34]
- `def display_mode() -> DisplayMode | None`: Where the progress display draws now, `None` when none runs; a terminal one wins. [AST:python/cocoindex/_internal/update_stats.py:L47]
- `def readable_path(path: str) -> str`: A component path as people read it. [AST:python/cocoindex/_internal/update_stats.py:L56]

## `cocoindex.cli`

The command functions are click callbacks: run them through the `cocoindex` command ([settings-cli.md](settings-cli.md#cli-the-cocoindex-command)).

- `class AppSpecifier(NamedTuple)`: Parsed app specifier. [AST:python/cocoindex/cli.py:L166]
- `def _load_app(app_target: str) -> App[Any, Any]`: Load an app from a specifier. [SRC:python/cocoindex/cli.py:L409]
- `def cli(env_file: str | None = None, app_dir: str | None = "") -> None`: CLI for CocoIndex. [AST:python/cocoindex/cli.py:L637]
- `def ls(app_target: str | None, db: str | None) -> None`: List all apps. [AST:python/cocoindex/cli.py:L666]
- `def show(app_target: str | None, db: str | None, app_name: str | None, tree: bool, long_format: bool, stable_path: str | None, recursive: bool, parents: bool, fingerprints: bool, target_states: bool) -> None`: Show the app's stable paths. [AST:python/cocoindex/cli.py:L754]
- `def update(app_target: str, force: bool, quiet: bool, reset: bool, full_reprocess: bool, live: bool, preview: bool, select: list[StablePath]) -> None`: Run an app in catch-up mode. With --live, run in live mode. [AST:python/cocoindex/cli.py:L1184]
- `def drop(app_target: str, force: bool = False, quiet: bool = False) -> None`: Drop an app and all its target states. [AST:python/cocoindex/cli.py:L1298]
- `def init(project_name: str | None, dir: str | None) -> None`: Initialize a new CocoIndex project. [AST:python/cocoindex/cli.py:L1357]
- `def auth_group() -> None`: Sign in to or out of the accounts connectors read (experimental). [AST:python/cocoindex/cli.py:L1420]
- `def auth_sign_in_group() -> None`: Sign in to an account a connector reads. [AST:python/cocoindex/cli.py:L1425]
- `def auth_sign_out_group() -> None`: Sign out of an account a connector reads. [AST:python/cocoindex/cli.py:L1430]
- `def google_drive_sign_in(client_secrets: str | None, token_path: str | None) -> None`: Sign in with a Google account to read its Google Drive. [AST:python/cocoindex/cli.py:L1472]
- `def google_drive_sign_out(token_path: str | None) -> None`: Revoke the sign-in at Google and delete its token file. [AST:python/cocoindex/cli.py:L1495]
- `def google_docs_sign_in(client_secrets: str | None, token_path: str | None) -> None`: Sign in with a Google account to keep Google Docs in its Drive. [AST:python/cocoindex/cli.py:L1511]
- `def google_docs_sign_out(token_path: str | None) -> None`: Revoke the Google Docs sign-in at Google and delete its token file. [AST:python/cocoindex/cli.py:L1535]

## `cocoindex.ops.code`

- `CodeAst`: Deprecated alias of `CodeSource`, served by the module `__getattr__`. [SRC:python/cocoindex/ops/code.py:L329]
