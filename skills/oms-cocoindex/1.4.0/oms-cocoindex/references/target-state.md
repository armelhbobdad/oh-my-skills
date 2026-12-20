# Target State Reconciliation

v0.3.37's setup calls (`Flow.setup` / `setup_all_flows`) have no counterpart: target state is declared and reconciled. In place of `Flow.drop` / `drop_all_flows`, call `await app.drop()` on each app: it reverts that app's target states [SRC:python/cocoindex/_internal/app.py:L432]. A *target state* is the desired configuration of an external resource (a Postgres table, a Qdrant collection, a Kafka topic). Cocoindex compares it against tracked previous records and applies the difference through a sink. The classes and functions documented below are defined in `python/cocoindex/_internal/target_state.py`, unless a citation names another file.

Contents: [Building blocks](#building-blocks) · [Sinks](#sinks) · [Container targets](#container-targets-child_handler) · [Provider and state](#provider-and-state) · [Declaration helpers](#declaration-helpers) · [Patterns](#patterns) · [Deprecated sink forms](#deprecated-sink-forms) · [Auto-deserialization](#auto-deserialization)

## Building blocks

```python
class TargetHandler(Protocol[ValueT_contra, TrackingRecordT, OptChildHandlerT_co]):
    def reconcile(
        self,
        key: StableKey,
        desired_target_state: ValueT_contra | NonExistenceType,
        prev_possible_records: Collection[TrackingRecordT],
        prev_may_be_missing: bool,
        /,
    ) -> TargetReconcileOutput[Any, TrackingRecordT, OptChildHandlerT_co] | None: ...
```
[AST:python/cocoindex/_internal/target_state.py:L526] · `reconcile` [SRC:python/cocoindex/_internal/target_state.py:L547]

A `TargetHandler` decides what to do given the desired state and the tracked previous state. It returns a `TargetReconcileOutput`, or `None` when nothing is needed.

- `reconcile` may be called more than once for one target state in one update, and only the output of the attempt that commits is applied: keep it free of side effects [SRC:python/cocoindex/_internal/target_state.py:L529].
- The third type parameter is the handler type of the child target states, or `None` for a leaf target [SRC:python/cocoindex/_internal/target_state.py:L533].
- A handler may set `tracks_value_fingerprint = True` when its tracking record is exactly the fingerprint of the declared value. `reconcile` is then not called for unchanged values [SRC:python/cocoindex/_internal/target_state.py:L540].

```python
class TargetReconcileOutput(Generic[ActionT, TrackingRecordT_co, OptChildHandlerT_co], NamedTuple):
    action: ActionT
    sink: TargetActionSink[ActionT]
    tracking_record: TrackingRecordT_co | NonExistenceType
    child_invalidation: Literal["destructive", "lossy"] | None = None
```
[AST:python/cocoindex/_internal/target_state.py:L508]

## Sinks

The sink is what changes the target backend.

```python
class TargetActionSink(Generic[ActionT_contra, _DeprecatedChildHandlerT_co]):
    @staticmethod
    def from_fn(
        fn: TargetActionSinkFn[ActionT_contra],
        *,
        child_handler: ChildHandlerFn[ActionT_contra, TargetHandler[Any, Any, Any]] | None = None,
    ) -> TargetActionSink[ActionT_contra, _DeprecatedChildHandlerT_co]: ...
    @staticmethod
    def from_async_fn(
        fn: AsyncTargetActionSinkFn[ActionT_contra],
        *,
        child_handler: ChildHandlerFn[ActionT_contra, TargetHandler[Any, Any, Any]] | None = None,
    ) -> TargetActionSink[ActionT_contra, _DeprecatedChildHandlerT_co]: ...
```
[AST:python/cocoindex/_internal/target_state.py:L228] · `from_fn` [SRC:python/cocoindex/_internal/target_state.py:L276] · `from_async_fn` [SRC:python/cocoindex/_internal/target_state.py:L314]

**`TargetActionSink` takes one type argument: write `TargetActionSink[Action]`.** The class still declares a second parameter so that old annotations work. It is ignored, and `TargetActionSink[Action, ChildHandler]` emits a `DeprecationWarning` [SRC:python/cocoindex/_internal/target_state.py:L267].

The callback protocols are internal (no `__all__` lists them; they live in `cocoindex._internal.target_state`). You pass a plain function with the same shape:

```python
# TargetActionSinkFn
def __call__(self, context_provider: ContextProvider, actions: Sequence[ActionT_contra], /) -> None: ...

# AsyncTargetActionSinkFn
async def __call__(self, context_provider: ContextProvider, actions: Sequence[ActionT_contra], /) -> None: ...

# ChildHandlerFn: sync, also for a sink built with from_async_fn
def __call__(self, context_provider: ContextProvider, action: ActionT_contra, /) -> HandlerT_co: ...
```
`TargetActionSinkFn` [AST:python/cocoindex/_internal/target_state.py:L156] · `AsyncTargetActionSinkFn` [AST:python/cocoindex/_internal/target_state.py:L164] · `ChildHandlerFn` [AST:python/cocoindex/_internal/target_state.py:L213]

- Actions are batched per sink. Two sinks are the same one when their callbacks have the same type and compare equal, and so do their `child_handler` factories. A module-level function always qualifies; a method of an object built on the fly does not [SRC:python/cocoindex/_internal/target_state.py:L231].
- The callback must support weak references: a `NamedTuple` with `__call__` raises `TypeError`, a frozen dataclass works [SRC:python/cocoindex/_internal/target_state.py:L239].

## Container targets: `child_handler=`

A container (a table that holds rows, a directory that holds files) gets the handler for its children from a `child_handler` factory, which receives the context provider and one action:

```python
def _apply_tables(context_provider: coco.ContextProvider, actions: Sequence[TableAction]) -> None:
    for action in actions:
        ...   # create, alter or drop the table

def _row_handler(context_provider: coco.ContextProvider, action: TableAction) -> RowHandler:
    return RowHandler(action.table_name, action.schema)

TABLE_SINK = coco.TargetActionSink[TableAction].from_fn(_apply_tables, child_handler=_row_handler)
```

- The factory builds the handler from the action alone, without I/O. The engine calls it before the sink callback, and instead of it in a preview [SRC:python/cocoindex/_internal/target_state.py:L216].
- It may be called concurrently on an engine thread: guard any cache with a lock [SRC:python/cocoindex/_internal/target_state.py:L219].
- A coroutine function raises `TypeError`, also with `from_async_fn` [SRC:python/cocoindex/_internal/target_state.py:L500].

## Provider and state

```python
class TargetStateProvider(
    Generic[ValueT, OptChildHandlerT, MaybePendingS],
    ResolvesTo["TargetStateProvider[ValueT, OptChildHandlerT]"],
):
    @property
    def memo_key(self) -> str: ...
    def target_state(self, key: StableKey, value: ValueT) -> TargetState[OptChildHandlerT]: ...
    def attachment(self, att_type: str) -> TargetStateProvider: ...

PendingTargetStateProvider: TypeAlias = TargetStateProvider[ValueT, OptChildHandlerT, PendingS]

class TargetState(Generic[OptChildHandlerT]):
    def __init__(self, provider: TargetStateProvider[ValueT, OptChildHandlerT], key: StableKey, value: ValueT): ...
```
`TargetStateProvider` [AST:python/cocoindex/_internal/target_state.py:L557] · `target_state` [SRC:python/cocoindex/_internal/target_state.py:L571] · `attachment` [SRC:python/cocoindex/_internal/target_state.py:L578] · `PendingTargetStateProvider` [SRC:python/cocoindex/_internal/target_state.py:L592] · `TargetState` [AST:python/cocoindex/_internal/target_state.py:L597]

A `TargetState` bundles `(provider, key, value)`. Build one with `provider.target_state(key, value)`; a connector's factory (for example `postgres.table_target(...)`) does it for you.

## Declaration helpers

```python
def declare_target_state(target_state: TargetState[None]) -> None: ...

def declare_target_state_with_child(
    target_state: TargetState[TargetHandler[ValueT, Any, OptChildHandlerT]],
) -> PendingTargetStateProvider[ValueT, OptChildHandlerT]: ...

def register_root_target_states_provider(
    name: str,
    handler: TargetHandler[ValueT, Any, OptChildHandlerT],
) -> TargetStateProvider[ValueT, OptChildHandlerT]: ...
```
`declare_target_state` [AST:python/cocoindex/_internal/target_state.py:L614] · `declare_target_state_with_child` [AST:python/cocoindex/_internal/target_state.py:L631] · `register_root_target_states_provider` [AST:python/cocoindex/_internal/target_state.py:L659]

- `declare_target_state` is for a leaf: no nested reconciliation.
- `declare_target_state_with_child` is for a container. It returns a *pending* child provider, usable once the component has been applied. `await coco.mount_target(state)` waits for that and returns the resolved one [AST:python/cocoindex/_internal/api.py:L696].
- `register_root_target_states_provider` is the connector author's entry point: call it once at module load, then expose helpers such as `mount_table_target(...)` that build states from the provider it returns.

## Patterns

### Connector users (typical case)

You almost never write a `TargetHandler`. Connectors give you a `mount_*_target` helper:

```python
target = await postgres.mount_table_target(
    PG_DB,
    table_name="doc_embeddings",
    table_schema=await postgres.TableSchema.from_class(DocEmbedding, primary_key=["id"]),
)
target.declare_vector_index(column="embedding")

@coco.fn
async def process_chunk(chunk, ..., table: postgres.TableTarget[DocEmbedding]) -> None:
    table.declare_row(row=DocEmbedding(...))
```

`target.declare_row(...)` registers a row-level state. The engine compares the declared rows with the tracked ones and sends inserts, updates and deletes through the connector's sink.

### Connector authors

```python
class TableHandler:
    def reconcile(
        self,
        key: coco.StableKey,
        desired_target_state: TableSpec | coco.NonExistenceType,
        prev_possible_records: Collection[TableRecord],
        prev_may_be_missing: bool,
        /,
    ) -> coco.TargetReconcileOutput[TableAction, TableRecord, RowHandler] | None:
        if coco.is_non_existence(desired_target_state):
            return coco.TargetReconcileOutput(
                action=DropTable(name=key), sink=TABLE_SINK, tracking_record=coco.NON_EXISTENCE,
            )
        ...

_PROVIDER = coco.register_root_target_states_provider("my_db", TableHandler())

async def mount_table_target(table_name: str, spec: TableSpec) -> MyTableTarget:
    child_provider = await coco.mount_target(_PROVIDER.target_state(table_name, spec))
    return MyTableTarget(child_provider)
```

`child_invalidation` in `TargetReconcileOutput` says what the action does to the children of a container:

- `"destructive"`: the container is rebuilt and its children are gone. Earlier tracking records are ignored, so every child counts as new [SRC:rust/core/src/engine/execution.rs:L1667].
- `"lossy"`: the container stays but children may have lost data, such as a dropped column. Their schema version moves, so they are written again [SRC:rust/core/src/engine/execution.rs:L1692].
- `None` (default): the children survive as they are.

## Deprecated sink forms

All of these still run. Sinks built this way cannot be previewed [SRC:python/cocoindex/_internal/target_state.py:L251].

- **A sink callback that returns `ChildTargetDef(handler=...)`** per action. It emits a `DeprecationWarning`, and the class will be removed in a future release [AST:python/cocoindex/_internal/target_state.py:L141]. The callback types are `LegacyTargetActionSinkFn` [AST:python/cocoindex/_internal/target_state.py:L172] and `LegacyAsyncTargetActionSinkFn` [AST:python/cocoindex/_internal/target_state.py:L185], both internal.
- **`TargetActionSink.from_fn_with_children` and `from_async_fn_with_children`**, whose callback receives `child_slots: Mapping[int, ChildSlot[Any]]` and must call `fulfill(handler)` once per slot [SRC:python/cocoindex/_internal/target_state.py:L349] [SRC:python/cocoindex/_internal/target_state.py:L364]. `coco.ChildSlot` exists for these only [AST:python/cocoindex/_internal/target_state.py:L118]. The callback types are `TargetActionSinkWithChildrenFn` [AST:python/cocoindex/_internal/target_state.py:L193] and `AsyncTargetActionSinkWithChildrenFn` [AST:python/cocoindex/_internal/target_state.py:L203], both internal.

Replace either one with `from_fn(fn, child_handler=...)` or `from_async_fn(fn, child_handler=...)`, where the callback returns nothing.

## Auto-deserialization

The private `_TypedTargetHandlerWrapper` [SRC:python/cocoindex/_internal/target_state.py:L68] reads the annotation of `reconcile`'s `prev_possible_records` parameter and turns the stored records into typed objects. Write `prev_possible_records: Collection[MyTrackingRecord]` and you get `MyTrackingRecord` values. Without a readable annotation the records are decoded as `Any`. A handler without a `reconcile` method raises `TypeError`, which is what a `child_handler` that forgot its `return` runs into [SRC:python/cocoindex/_internal/target_state.py:L79].
