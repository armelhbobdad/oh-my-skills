# Live Components

A live component runs continuously and reacts to a change feed (Kafka, a file watch, a bucket's events). It is protocol-based: any class with async `process()` and `process_live(operator)` methods qualifies. Defined in `python/cocoindex/_internal/live_component.py`.

Contents: [One-shot and live updates](#one-shot-and-live-updates) · [LiveComponent](#livecomponent-protocol) · [auto_refresh](#auto_refresh) · [LiveComponentOperator](#livecomponentoperator) · [LiveMapFeed and LiveMapView](#livemapfeed-and-livemapview) · [LiveMapSubscriber](#livemapsubscriber) · [LiveStream](#livestream) · [Patterns](#patterns)

## One-shot and live updates

**A live component runs `process_live` in both modes.** The mode decides what `mark_ready()` does:

- One-shot (`app.update()`, the default; the source calls it catch-up mode): `mark_ready()` never returns. It ends `process_live` there, so nothing after it runs [SRC:python/cocoindex/_internal/live_component.py:L417].
- Live (`app.update(live=True)`, `cocoindex update -L`): `mark_ready()` returns and `process_live` goes on.

`process()` is the full pass. The engine does not choose it for one-shot updates: it runs only when `process_live` calls `operator.update_full()` [SRC:python/cocoindex/_internal/live_component.py:L323]. So call `update_full()` before `mark_ready()` when the component needs its full pass in both modes.

## LiveComponent protocol

```python
@runtime_checkable
class LiveComponent(Protocol):
    async def process(self) -> None: ...
    async def process_live(self, operator: LiveComponentOperator) -> None: ...

def is_live_component_class(cls: Any) -> bool: ...   # internal: a class with both methods, callable
```
`LiveComponent` [AST:python/cocoindex/_internal/live_component.py:L203] · `is_live_component_class` [AST:python/cocoindex/_internal/live_component.py:L210] (no `__all__` lists it: `from cocoindex._internal.live_component import is_live_component_class`)

**Inside `process_live`, `coco.mount()`, `coco.mount_each()` and `coco.use_mount()` raise `RuntimeError`**: drive children through the operator [SRC:python/cocoindex/_internal/live_component.py:L94]. Inside `process()` they work as usual [SRC:python/cocoindex/_internal/live_component.py:L295].

## auto_refresh

```python
def auto_refresh(process_fn: AnyCallable[_P, None], *, interval: datetime.timedelta) -> type[LiveComponent]: ...
```
[AST:python/cocoindex/_internal/live_component.py:L635] (`AnyCallable` is the internal alias for a sync or async callable)

Wraps a function as a live component that runs again every `interval`. This is the shortest way to poll a source that has no change feed:

```python
await coco.mount(coco.auto_refresh(sync_users, interval=datetime.timedelta(minutes=5)), db, target)
```

- The delay is fixed: it starts when a cycle ends, so cycles never overlap [SRC:python/cocoindex/_internal/live_component.py:L652].
- In a one-shot update the function runs once and `interval` is ignored [SRC:python/cocoindex/_internal/live_component.py:L655].
- When a cycle fails, because the function raises or a target state it declares itself cannot be written, the error goes to the exception handlers, or to the log when none is set, and the next cycle still runs [SRC:python/cocoindex/_internal/live_component.py:L660]. But when handlers are set and every one of them raises, the refreshing ends [SRC:python/cocoindex/_internal/live_component.py:L694]. In the first cycle the component that mounted it then fails with the last handler's exception, and the update raises it when that component is the app's main function. Later nothing is raised and only an `ERROR` log line shows it.
- The component is mounted under the function's own name [SRC:python/cocoindex/_internal/live_component.py:L696].

## LiveComponentOperator

Passed to `process_live`. It is valid only until that call returns: later calls raise `RuntimeError` [SRC:python/cocoindex/_internal/live_component.py:L269]. [AST:python/cocoindex/_internal/live_component.py:L221]

```python
class LiveComponentOperator:
    async def update_full(self) -> None: ...
    async def update(self, subpath: ComponentSubpath, processor_fn: AnyCallable[_P, Any], *args, **kwargs) -> Any: ...  # ComponentMountHandle
    async def delete(self, subpath: ComponentSubpath) -> Any: ...   # ComponentMountHandle
    async def mark_ready(self) -> None: ...
    async def read_committed_state(self, key: StableKey) -> Any | None: ...
    async def write_committed_state(self, key: StableKey, value: Any) -> None: ...
    async def report_exception(self, exc: BaseException) -> None: ...
```
`update_full` [SRC:python/cocoindex/_internal/live_component.py:L292] · `update` [SRC:python/cocoindex/_internal/live_component.py:L333] · `delete` [SRC:python/cocoindex/_internal/live_component.py:L388] · `mark_ready` [SRC:python/cocoindex/_internal/live_component.py:L416] · `read_committed_state` [SRC:python/cocoindex/_internal/live_component.py:L420] · `write_committed_state` [SRC:python/cocoindex/_internal/live_component.py:L443] · `report_exception` [SRC:python/cocoindex/_internal/live_component.py:L458]

- `update_full()` runs `process()` and waits until everything under it is ready. When the pass itself fails, the error goes to the nearest handler around the `update_full()` call, one set around the mount of the live component included; the next one out, the environment's last, gets it only if that one raises. With no handler it goes to the log. A component that `process()` mounts in the background does not see those handlers, except the environment's: its failure goes to the handlers set inside `process()`, then to the environment's, or to the log when there is none. `update_full()` raises only when handlers are set, every one of them raises, and what failed is the pass itself, not a component it mounted in the background. You then get the last handler's exception, although the docstring says nothing propagates [SRC:python/cocoindex/_internal/live_component.py:L303] [SRC:python/cocoindex/_internal/component_ctx.py:L249].
- `update(subpath, processor_fn, ...)` mounts or refreshes one child. `processor_fn` may be a `LiveComponent` class: it is then mounted as a nested live component [SRC:python/cocoindex/_internal/live_component.py:L350].
- `delete(subpath)` removes one child and what it declared. If the cleanup fails, the next reconciliation tries it again [SRC:python/cocoindex/_internal/live_component.py:L398].
- `read_committed_state(key)` returns the value last stored under `key` with `write_committed_state`, by an earlier run or by this one, or `None`. A value kept with `coco.use_state` is not visible to it, although its docstring says it is [SRC:python/cocoindex/_internal/live_component.py:L423]: the two are stored apart [SRC:rust/core/src/engine/live_component.rs:L682]. Use it to decide whether a full pass is needed at start [SRC:python/cocoindex/_internal/live_component.py:L423].
- `report_exception(exc)` sends an error to the handlers with `mount_kind="process_live"` and keeps the component running [SRC:python/cocoindex/_internal/live_component.py:L476].

## LiveMapFeed and LiveMapView

The `items` argument of `mount_each` for a source that changes.

```python
@runtime_checkable
class LiveMapFeed(Protocol[_K, _V]):
    """Changes only, such as a Kafka topic."""
    async def watch(self, subscriber: LiveMapSubscriber[_K, _V]) -> None: ...

@runtime_checkable
class LiveMapView(LiveMapFeed[_K, _V], Protocol[_K, _V]):
    """Current state you can scan, plus changes, such as a directory."""
    def __aiter__(self) -> AsyncIterator[tuple[_K, _V]]: ...
```
`LiveMapFeed` [AST:python/cocoindex/_internal/live_component.py:L486] · `LiveMapView` [AST:python/cocoindex/_internal/live_component.py:L502]

- **Both work in a one-shot update.** `mount_each` runs the source's `watch()` as a live component's `process_live` [SRC:python/cocoindex/_internal/live_component.py:L632], so a source catches up, calls `mark_ready()` and stops there. The Kafka feed of `topic_as_map` reads up to the high watermark of the moment it started and then ends; see [connectors-streams.md](connectors-streams.md).
- The `TypeError` "LiveMapFeed sources require live mode" comes only when a feed that cannot be scanned calls `subscriber.update_all()` [SRC:python/cocoindex/_internal/live_component.py:L610].
- One `watch()` at a time per feed or view [SRC:python/cocoindex/_internal/live_component.py:L492].
- `LiveMap` in [resources.md](resources.md#livemap--cocoindexresourceslive_map) is a ready-made in-memory `LiveMapView` that other components fill.

## LiveMapSubscriber

What `watch()` writes to. It wraps a `LiveComponentOperator`: you give keys and values instead of subpaths and functions. [AST:python/cocoindex/_internal/live_component.py:L513]

```python
class LiveMapSubscriber(Generic[_K, _V]):
    async def update_all(self) -> None: ...                                   # full pass over all items
    async def mark_ready(self) -> None: ...                                   # caught up; ends watch() in a one-shot update
    async def update(self, key: _K, value: _V) -> ComponentMountHandle: ...   # add or change one item
    async def delete(self, key: _K) -> ComponentMountHandle: ...              # remove one item
    async def read_committed_state(self, key: StableKey) -> Any | None: ...
    async def write_committed_state(self, key: StableKey, value: Any) -> None: ...
```
`update_all` [SRC:python/cocoindex/_internal/live_component.py:L534] · `update` [SRC:python/cocoindex/_internal/live_component.py:L547] · `delete` [SRC:python/cocoindex/_internal/live_component.py:L557]

## LiveStream

`LiveStream` and `LiveStreamSubscriber` are **internal**: no `__all__` lists them and `coco.LiveStream` does not exist, although a docstring of the source writes it that way. You meet them as parameter types of connectors, and get a `LiveStream` from a connector rather than writing one. To name the type: `from cocoindex._internal.live_component import LiveStream, LiveStreamSubscriber`.

It carries messages without a key. A `LiveStream` hands each message to a subscriber, acknowledges it at the source once it and the earlier ones are processed, and reports when it has caught up.

```python
@runtime_checkable
class LiveStream(Protocol[_M_co]):
    async def watch(self, subscriber: LiveStreamSubscriber[_M_co]) -> None: ...

@runtime_checkable
class LiveStreamSubscriber(Protocol[_M_contra]):
    async def send(self, message: _M_contra) -> ReadyAwaitable: ...
    async def mark_ready(self) -> None: ...      # must return promptly: the stream waits for it in its poll loop
```
`LiveStream` [AST:python/cocoindex/_internal/live_component.py:L164] · `LiveStreamSubscriber` [AST:python/cocoindex/_internal/live_component.py:L180]

`ReadyAwaitable` is internal too, in the same module: any object with `async def ready(self) -> None`, such as a `ComponentMountHandle` [AST:python/cocoindex/_internal/live_component.py:L138]. Connectors take a `LiveStream` where they need events, for example the notifications of a bucket.

## Patterns

### Consuming a streaming source

```python
from confluent_kafka.aio import AIOConsumer
from cocoindex.connectors import kafka

@coco.fn
async def app_main() -> None:
    target = await postgres.mount_table_target(...)
    consumer = AIOConsumer({"bootstrap.servers": "localhost:9092", "group.id": "ingestor", "enable.auto.commit": "false"})
    feed = kafka.topic_as_map(consumer, "events")     # unsubscribed consumer, one topic name
    await coco.mount_each(process_event, feed, target)

# app.update_blocking() catches up and stops; app.update_blocking(live=True) keeps going
```

### Writing a custom live component

```python
class MySource:
    def __init__(self, table: postgres.TableTarget[Row]) -> None:
        self._table = table

    async def process(self) -> None:
        # full pass: mount every current item
        for key, value in self._snapshot():
            await coco.mount(coco.component_subpath(key), process_one, value, self._table)

    async def process_live(self, operator: coco.LiveComponentOperator) -> None:
        await operator.update_full()       # runs process(), in both modes
        await operator.mark_ready()        # a one-shot update ends here
        async for change in self._stream():
            if change.kind == "delete":
                await operator.delete(coco.component_subpath(change.key))
            else:
                await operator.update(coco.component_subpath(change.key), process_one, change.value, self._table)

# mount() sees that MySource is a live component class and builds the instance from the arguments
await coco.mount(MySource, table)
```

Call `mark_ready()` as soon as the component has caught up, and before the endless loop: until then the update is not ready, and a one-shot update never ends.
