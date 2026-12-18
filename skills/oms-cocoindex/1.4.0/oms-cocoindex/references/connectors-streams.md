# Connectors: message streams and chat

Kafka and Iggy are both sources and targets: a topic is read as a feed of changes and written as a target.
Discord is a source only: each run lists a channel in full and processes the messages and threads that changed.

Contents: [Kafka](#kafka--cocoindexconnectorskafka) · [Iggy](#iggy--cocoindexconnectorsiggy) · [Discord](#discord--cocoindexconnectorsdiscord). Which package to take, and what they share: [connectors.md](connectors.md).

## Kafka — `cocoindex.connectors.kafka`

Source and target. Install `pip install "cocoindex[kafka]"`. [SRC:pyproject.toml:L110] The source takes an `AIOConsumer` directly, with no `ContextKey`. The target takes a `ContextKey[AIOProducer]`, and the lifespan provides the `AIOProducer` under it. `AIOConsumer`, `AIOProducer` and `Message` are confluent-kafka's types. [SRC:python/cocoindex/connectors/kafka/_source.py:L27] [SRC:python/cocoindex/connectors/kafka/_target.py:L18] [SRC:python/cocoindex/connectors/kafka/_source.py:L26]

```python
import cocoindex as coco
from cocoindex.connectors import kafka
from confluent_kafka import Message
from confluent_kafka.aio import AIOConsumer, AIOProducer

PRODUCER = coco.ContextKey[AIOProducer]("kafka_producer")

@coco.lifespan
async def coco_lifespan(builder: coco.EnvironmentBuilder):
    builder.provide(PRODUCER, AIOProducer({"bootstrap.servers": "localhost:9092"}))
    yield

@coco.fn
async def process_event(msg: Message, out: kafka.KafkaTopicTarget) -> None:
    out.declare_target_state(key=msg.key(), value=msg.value().upper())

@coco.fn
async def app_main() -> None:
    out = await kafka.mount_kafka_topic_target(PRODUCER, "events-clean")
    consumer = AIOConsumer({"bootstrap.servers": "localhost:9092", "group.id": "ingestor",
                            "enable.auto.commit": "false", "auto.offset.reset": "earliest"})
    await coco.mount_each(process_event, kafka.topic_as_map(consumer, "events"), out)

app = coco.App("KafkaEvents", app_main)
app.update_blocking(live=True)  # without live=True: process the backlog, then return
```

### Source: a topic as a keyed feed

`topic_as_map` [AST:python/cocoindex/connectors/kafka/_source.py:L502]

```python
def topic_as_map(
    consumer: AIOConsumer,
    topic: str,
    *,
    is_deletion: IsDeleteFn | None = None,
) -> _TopicMapFeed
```

`_TopicMapFeed` is private to the file. It is a `coco.LiveMapFeed[bytes | str, Message]`: one method, `async def watch(self, subscriber: LiveMapSubscriber[StableKey, Message]) -> None`. Pass it to `coco.mount_each`. [SRC:python/cocoindex/connectors/kafka/_source.py:L457] [SRC:python/cocoindex/connectors/kafka/_source.py:L562]

`IsDeleteFn` [SRC:python/cocoindex/connectors/kafka/_source.py:L49]

```python
IsDeleteFn = Callable[[Message], bool]
```

- Each item is keyed by the message key, and its value is the whole `Message`. [SRC:python/cocoindex/connectors/kafka/_source.py:L438]
- A message with a `None` value (a tombstone) always deletes its item. `is_deletion` adds a test for the other messages. [SRC:python/cocoindex/connectors/kafka/_source.py:L434]
- A message with no key is logged as an error and skipped. [SRC:python/cocoindex/connectors/kafka/_source.py:L428]
- **Deprecated:** a list of topics, as `topic_as_map(consumer, ["events"])` or `topics=["events"]`, emits a `DeprecationWarning`. Pass one topic string: `topic_as_map(consumer, "events")`. [SRC:python/cocoindex/connectors/kafka/_source.py:L488] [SRC:python/cocoindex/connectors/kafka/_source.py:L573]
- For several topics, create one feed per topic, each with its own consumer, and mount each under its own subpath: `coco.mount_each(coco.component_subpath(topic), fn, feed, ...)`. In one list, the same key on two topics is one item, and a tombstone on one topic deletes what the other produced. [SRC:python/cocoindex/connectors/kafka/_source.py:L495] [SRC:python/cocoindex/connectors/kafka/_source.py:L493] [SRC:python/cocoindex/connectors/kafka/_source.py:L494]

### Source: a topic as raw messages

`topic_as_stream` [AST:python/cocoindex/connectors/kafka/_source.py:L464] and the class it returns, `TopicStream` [AST:python/cocoindex/connectors/kafka/_source.py:L244]

```python
def topic_as_stream(consumer: AIOConsumer, topics: list[str]) -> TopicStream

class TopicStream:
    def __init__(self, consumer: AIOConsumer, topics: list[str]) -> None
    def payloads(self) -> LiveStream[bytes]
    async def watch(self, subscriber: LiveStreamSubscriber[Message]) -> None
```

`LiveStream[T]` and `LiveStreamSubscriber[T]` are Protocols in `cocoindex._internal.live_component`; `cocoindex` does not export them. A `LiveStream` has `async def watch(self, subscriber: LiveStreamSubscriber[T]) -> None`. A `LiveStreamSubscriber` has `async def send(self, message: T) -> ReadyAwaitable` and `async def mark_ready(self) -> None`; a `ReadyAwaitable` has `async def ready(self) -> None`. [AST:python/cocoindex/_internal/live_component.py:L164] [AST:python/cocoindex/_internal/live_component.py:L180] [AST:python/cocoindex/_internal/live_component.py:L138]

- Here a list of topics is the normal form; it is not deprecated. [AST:python/cocoindex/connectors/kafka/_source.py:L464]
- `payloads()` gives each message's value as bytes and leaves out tombstones. It is what `oci_object_storage.list_objects(live_stream=...)` takes. [SRC:python/cocoindex/connectors/kafka/_source.py:L270] [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L656]
- A stream has no keys, so don't pass it to `coco.mount_each`; use `topic_as_map` there. `mount_each` takes a `LiveMapFeed`, whose subscriber has `update` and `delete`, not `send`. [SRC:python/cocoindex/_internal/api.py:L449] [SRC:python/cocoindex/_internal/live_component.py:L547]

### One-shot and live updates

- **One-shot** (`live=False`, the default): the feed works here too. It reads from the group's committed offsets up to the high watermark each partition had when it was assigned, waits until those messages are processed, and stops. [SRC:python/cocoindex/connectors/kafka/_source.py:L293] [SRC:python/cocoindex/connectors/kafka/_source.py:L95] [SRC:python/cocoindex/_internal/live_component.py:L417]
- **Live** (`live=True`): the same catch-up, then it keeps polling until the app stops. [SRC:python/cocoindex/_internal/app.py:L328] [SRC:python/cocoindex/connectors/kafka/_source.py:L366]
- A feed has no list of current items to compare with. An item stays until a delete message for its key arrives, even when later runs never see that key. [SRC:python/cocoindex/_internal/live_component.py:L487]

### Offsets and consumer settings

- Pass an unsubscribed consumer with auto-commit off. The connector subscribes it, commits offsets and unsubscribes it at the end. [SRC:python/cocoindex/connectors/kafka/_source.py:L546] [SRC:python/cocoindex/connectors/kafka/_source.py:L555] [SRC:python/cocoindex/connectors/kafka/_source.py:L374]
- An offset is committed only once every earlier message of its partition is processed, so a restart can deliver a message again. [SRC:python/cocoindex/connectors/kafka/_source.py:L125]
- A message whose function raises is logged, and its offset is still committed, so it is not retried. Handle a failure you want to retry inside the function. [SRC:python/cocoindex/_internal/component_ctx.py:L212] [SRC:python/cocoindex/connectors/kafka/_source.py:L119]
- `preview=True` applies no target change, but the feed still commits the offsets it reads. The next run then skips those messages. Preview with a separate `group.id`. [SRC:python/cocoindex/_internal/app.py:L330] [SRC:python/cocoindex/connectors/kafka/_source.py:L134]
- Set `auto.offset.reset` to `earliest`. A group with no committed offset counts as offset 0, so a consumer that skips the existing messages is never caught up, and a one-shot update doesn't return. [SRC:python/cocoindex/connectors/kafka/_source.py:L305] [SRC:python/cocoindex/connectors/kafka/_source.py:L95]
- One feed or stream has one watcher at a time. Mounting it twice raises `RuntimeError`. [SRC:python/cocoindex/connectors/kafka/_source.py:L278] [SRC:python/cocoindex/connectorkits/__init__.py:L50]

### Target

`mount_kafka_topic_target` [AST:python/cocoindex/connectors/kafka/_target.py:L319], `declare_kafka_topic_target` [AST:python/cocoindex/connectors/kafka/_target.py:L295] and `kafka_topic_target` [AST:python/cocoindex/connectors/kafka/_target.py:L268]

```python
async def mount_kafka_topic_target(
    producer: ContextKey[AIOProducer], topic: str, *, deletion_value_fn: DeletionValueFn | None = None
) -> KafkaTopicTarget[coco.ResolvedS]

def declare_kafka_topic_target(
    producer: ContextKey[AIOProducer], topic: str, *, deletion_value_fn: DeletionValueFn | None = None
) -> KafkaTopicTarget[coco.PendingS]

def kafka_topic_target(
    producer: ContextKey[AIOProducer], topic: str, *, deletion_value_fn: DeletionValueFn | None = None
) -> coco.TargetState[_MessageHandler]
```

Use `mount_kafka_topic_target`: its result is ready for `declare_target_state`. `kafka_topic_target` builds the value that `coco.mount_target()` takes. `_MessageHandler` is the private handler that sends the messages; you never call it. [SRC:python/cocoindex/connectors/kafka/_target.py:L339] [SRC:python/cocoindex/connectors/kafka/_target.py:L277] [SRC:python/cocoindex/connectors/kafka/_target.py:L68] `declare_kafka_topic_target` returns a pending target; call it through `await coco.use_mount(...)`. [SRC:python/cocoindex/connectors/kafka/_target.py:L300] [SRC:python/cocoindex/_internal/api.py:L192]

`KafkaTopicTarget` [AST:python/cocoindex/connectors/kafka/_target.py:L231] and `DeletionValueFn` [SRC:python/cocoindex/connectors/kafka/_target.py:L228]

```python
class KafkaTopicTarget(Generic[coco.MaybePendingS], coco.ResolvesTo["KafkaTopicTarget"]):
    def __init__(self, provider: coco.TargetStateProvider[bytes | str, None, coco.MaybePendingS]) -> None
    def declare_target_state(self: "KafkaTopicTarget", *, key: bytes | str, value: bytes | str) -> None

DeletionValueFn = Callable[[bytes | str], bytes | str]
```

- Create the topic yourself. The connector never creates or drops one. [SRC:python/cocoindex/connectors/kafka/_target.py:L195]
- A message is sent only when the value for its key is new or changed. [SRC:python/cocoindex/connectors/kafka/_target.py:L150]
- A key that is no longer declared gets a message with no value (a tombstone), or the value that `deletion_value_fn(key)` returns. [SRC:python/cocoindex/connectors/kafka/_target.py:L110]
- The update waits for the delivery report of every message it sends. [SRC:python/cocoindex/connectors/kafka/_target.py:L123]
- The `ContextKey`'s name and the topic name identify the target. Rename either, remove the target, or call `App.drop()`, and the old topic keeps its messages: no tombstones are sent. [SRC:python/cocoindex/connectors/kafka/_target.py:L289] [SRC:python/cocoindex/_internal/app.py:L438]
- The value under the `ContextKey` must be an `AIOProducer`; any other type raises `TypeError`. [SRC:python/cocoindex/connectors/kafka/_target.py:L184] [SRC:python/cocoindex/_internal/context_keys.py:L265]

## Iggy — `cocoindex.connectors.iggy`

Source and target. Install `pip install "cocoindex[iggy]"`. [SRC:pyproject.toml:L111] Both sides take an `apache_iggy.IggyClient` that you create and connect. The source takes the client itself; the target takes a `ContextKey[IggyClient]`. `IggyClient` and `ReceiveMessage` are apache-iggy's types. [SRC:docs/src/content/docs/connectors/iggy.mdx:L44] [SRC:python/cocoindex/connectors/iggy/_source.py:L21] [SRC:python/cocoindex/connectors/iggy/_source.py:L24]

Pin `apache-iggy`. The extra sets no upper bound, and cocoindex's own lock file has 0.8.0. The source needs a version that has `AutoCommit.Disabled()` and the `partition_id`, `batch_length`, `auto_commit` and `poll_interval` arguments of `IggyClient.consumer_group`. [SRC:pyproject.toml:L111] [SRC:uv.lock:L310] [SRC:python/cocoindex/connectors/iggy/_source.py:L317] [SRC:python/cocoindex/connectors/iggy/_source.py:L310]

```python
import json
import cocoindex as coco
from apache_iggy import IggyClient, ReceiveMessage
from cocoindex.connectors import iggy

IGGY = coco.ContextKey[IggyClient]("iggy")

@coco.lifespan
async def coco_lifespan(builder: coco.EnvironmentBuilder):
    client = IggyClient.from_connection_string("iggy://iggy:iggy@localhost:8090")
    await client.connect()
    builder.provide(IGGY, client)
    yield

def order_id(msg: ReceiveMessage) -> str | None:
    return json.loads(msg.payload()).get("id")

@coco.fn
async def process_order(msg: ReceiveMessage, out: iggy.IggyTopicTarget) -> None:
    out.declare_target_state(key=order_id(msg), value=msg.payload())

@coco.fn
async def app_main() -> None:
    out = await iggy.mount_iggy_topic_target(
        IGGY, "orders", "clean", deletion_value_fn=lambda key: json.dumps({"id": key, "deleted": True}))
    feed = iggy.topic_as_map(coco.use_context(IGGY), "cocoindex", "orders", "events", key=order_id)
    await coco.mount_each(process_order, feed, out)

app = coco.App("IggyOrders", app_main)  # then app.update_blocking(live=True)
```

### Source: a partition as a keyed feed

`topic_as_map` [AST:python/cocoindex/connectors/iggy/_source.py:L539]

```python
def topic_as_map(
    client: IggyClient, consumer_group: str, stream: str, topic: str, *,
    key: KeyFn,
    partition_id: int = 0, batch_length: int = 100,
    poll_interval: timedelta | None = None, polling_retry_interval: timedelta | None = None,
    init_retries: int | None = None, init_retry_interval: timedelta | None = None,
    allow_replay: bool = False, initial_high_watermark: int | None = None,
    is_deletion: IsDeleteFn | None = None,
) -> _TopicMapFeed
```

`_TopicMapFeed` is private to the file. It has the one method of a `coco.LiveMapFeed`: `async def watch(self, subscriber: LiveMapSubscriber[StableKey, ReceiveMessage]) -> None`. Pass it to `coco.mount_each`. [SRC:python/cocoindex/connectors/iggy/_source.py:L488]

`KeyFn` [SRC:python/cocoindex/connectors/iggy/_source.py:L46] is `Callable[[ReceiveMessage], StableKey | None]`, and `IsDeleteFn` [SRC:python/cocoindex/connectors/iggy/_source.py:L45] is `Callable[[ReceiveMessage], bool]`. `StableKey` is `coco.StableKey`: `None`, `bool`, `int`, `str`, `bytes`, `uuid.UUID`, a `Symbol`, or a tuple of these. [SRC:python/cocoindex/_internal/typing.py:L11]

- `key` is required: the connector reads no key from an Iggy message, so your function takes one from the payload. A message for which it returns `None` is logged as an error and skipped. [SRC:python/cocoindex/connectors/iggy/_source.py:L559] [SRC:python/cocoindex/connectors/iggy/_source.py:L457]
- There are no tombstones. Without `is_deletion`, no message deletes an item. [SRC:python/cocoindex/connectors/iggy/_source.py:L465]

### Source: a partition as raw messages

`topic_as_stream` [AST:python/cocoindex/connectors/iggy/_source.py:L499] and the class it returns, `TopicStream` [AST:python/cocoindex/connectors/iggy/_source.py:L231]

```python
def topic_as_stream(
    client: IggyClient, consumer_group: str, stream: str, topic: str, *,
    partition_id: int = 0, batch_length: int = 100,
    poll_interval: timedelta | None = None, polling_retry_interval: timedelta | None = None,
    init_retries: int | None = None, init_retry_interval: timedelta | None = None,
    allow_replay: bool = False, initial_high_watermark: int | None = None,
) -> TopicStream

class TopicStream:
    def __init__(
        self, client: IggyClient, consumer_group: str, stream: str, topic: str, *,
        partition_id: int = 0, batch_length: int = 100,
        poll_interval: timedelta | None = None, polling_retry_interval: timedelta | None = None,
        init_retries: int | None = None, init_retry_interval: timedelta | None = None,
        allow_replay: bool = False, initial_high_watermark: int | None = None,
    ) -> None
    def payloads(self) -> LiveStream[bytes]
    async def watch(self, subscriber: LiveStreamSubscriber[ReceiveMessage]) -> None
```

`LiveStream[T]` is a Protocol in `cocoindex._internal.live_component` with `async def watch(self, subscriber: LiveStreamSubscriber[T]) -> None`. `LiveStreamSubscriber[T]`, in the same file, has `async def send(self, message: T) -> ReadyAwaitable` and `async def mark_ready(self) -> None`. A stream has no keys: for `coco.mount_each`, use `topic_as_map`. [AST:python/cocoindex/_internal/live_component.py:L164] [AST:python/cocoindex/_internal/live_component.py:L180] [SRC:python/cocoindex/_internal/api.py:L449]

### One-shot and live updates

- **One-shot** (`live=False`, the default): the feed reads from the group's stored offset up to the watermark taken at the start, waits until those messages are processed, and stops. [SRC:python/cocoindex/connectors/iggy/_source.py:L331] [SRC:python/cocoindex/connectors/iggy/_source.py:L97] [SRC:python/cocoindex/_internal/live_component.py:L417]
- **Live** (`live=True`): the same catch-up, then it keeps reading until the app stops. [SRC:python/cocoindex/_internal/app.py:L328] [SRC:python/cocoindex/connectors/iggy/_source.py:L400]
- A feed has no list of current items to compare with: an item stays until `is_deletion` matches a message with its key. [SRC:python/cocoindex/_internal/live_component.py:L487] [SRC:python/cocoindex/connectors/iggy/_source.py:L466]

### Partitions, watermark and offsets

- One feed or stream reads one partition, `partition_id`. A message from another partition raises `RuntimeError`. [SRC:python/cocoindex/connectors/iggy/_source.py:L206] [SRC:python/cocoindex/connectors/iggy/_source.py:L208]
- A topic with more than one partition needs `initial_high_watermark`, the partition's next offset at the start. Without it, the watch raises `RuntimeError`. A single-partition topic uses its message count. [SRC:python/cocoindex/connectors/iggy/_source.py:L300] [SRC:python/cocoindex/connectors/iggy/_source.py:L517] [SRC:python/cocoindex/connectors/iggy/_source.py:L306]
- The connector turns Iggy's auto-commit off. It stores an offset only once every earlier message is processed, so a restart can deliver a message again. [SRC:python/cocoindex/connectors/iggy/_source.py:L317] [SRC:python/cocoindex/connectors/iggy/_source.py:L123]
- A message whose function raises is logged, and its offset is still stored, so it is not retried. `preview=True` also stores the offsets it reads: preview with a separate `consumer_group`. [SRC:python/cocoindex/_internal/component_ctx.py:L212] [SRC:python/cocoindex/_internal/app.py:L330] [SRC:python/cocoindex/connectors/iggy/_source.py:L131]
- One feed or stream has one watcher at a time. Mounting it twice raises `RuntimeError`. [SRC:python/cocoindex/connectors/iggy/_source.py:L327] [SRC:python/cocoindex/connectorkits/__init__.py:L50]

### Target

`mount_iggy_topic_target` [AST:python/cocoindex/connectors/iggy/_target.py:L330], `declare_iggy_topic_target` [AST:python/cocoindex/connectors/iggy/_target.py:L296] and `iggy_topic_target` [AST:python/cocoindex/connectors/iggy/_target.py:L263]

```python
async def mount_iggy_topic_target(
    client: ContextKey[IggyClient], stream: str, topic: str, *,
    partition: int = 0, deletion_value_fn: DeletionValueFn | None = None,
) -> IggyTopicTarget[coco.ResolvedS]

def declare_iggy_topic_target(
    client: ContextKey[IggyClient], stream: str, topic: str, *,
    partition: int = 0, deletion_value_fn: DeletionValueFn | None = None,
) -> IggyTopicTarget[coco.PendingS]

def iggy_topic_target(
    client: ContextKey[IggyClient], stream: str, topic: str, *,
    partition: int = 0, deletion_value_fn: DeletionValueFn | None = None,
) -> coco.TargetState[_MessageHandler]
```

Use `mount_iggy_topic_target`: its result is ready for `declare_target_state`. `iggy_topic_target` builds the value that `coco.mount_target()` takes. `_MessageHandler` is the private handler that sends the messages; you never call it. [SRC:python/cocoindex/connectors/iggy/_target.py:L354] [SRC:python/cocoindex/connectors/iggy/_target.py:L274] [SRC:python/cocoindex/connectors/iggy/_target.py:L64] `declare_iggy_topic_target` returns a pending target; call it through `await coco.use_mount(...)`. [SRC:python/cocoindex/connectors/iggy/_target.py:L303] [SRC:python/cocoindex/_internal/api.py:L192]

`IggyTopicTarget` [AST:python/cocoindex/connectors/iggy/_target.py:L228] and `DeletionValueFn` [SRC:python/cocoindex/connectors/iggy/_target.py:L225]

```python
class IggyTopicTarget(Generic[coco.MaybePendingS], coco.ResolvesTo["IggyTopicTarget"]):
    def __init__(self, provider: coco.TargetStateProvider[bytes | str, None, coco.MaybePendingS]) -> None
    def declare_target_state(self: "IggyTopicTarget", *, key: bytes | str, value: bytes | str) -> None

DeletionValueFn = Callable[[bytes | str], bytes | str]
```

- Only the value is sent. `key` is cocoindex's own identity for the message, so put it in the value if readers need it. [SRC:python/cocoindex/connectors/iggy/_target.py:L106] [SRC:python/cocoindex/connectors/iggy/_target.py:L254]
- Pass `deletion_value_fn` if a message can ever stop being declared. Without it, the delete raises `ValueError`. Under a feed that error is only logged and the delete event's offset is still stored, so the delete is lost. [SRC:python/cocoindex/connectors/iggy/_target.py:L127] [SRC:python/cocoindex/_internal/component_ctx.py:L212]
- A message is sent only when the value for its key is new or changed. [SRC:python/cocoindex/connectors/iggy/_target.py:L145]
- Create the stream and the topic yourself; the connector never creates or drops them. The `ContextKey`'s name, the stream, the topic and the partition identify the target. Change one, remove the target, or call `App.drop()`, and the old topic keeps its messages: no deletion messages are sent. [SRC:python/cocoindex/connectors/iggy/_target.py:L192] [SRC:python/cocoindex/connectors/iggy/_target.py:L289] [SRC:python/cocoindex/_internal/app.py:L438]

## Discord — `cocoindex.connectors.discord`

Source only. Install `pip install "cocoindex[discord]"`. [SRC:pyproject.toml:L107] It reads Discord's REST API with a bot token. The pipeline opens a `DiscordApp` in the lifespan and puts it in a `ContextKey[discord.DiscordApp]`; each `DiscordChannel` takes the App. The bot needs the Message Content intent, and the View Channel and Read Message History permissions in each channel. [SRC:python/cocoindex/connectors/discord/_source.py:L5] [SRC:python/cocoindex/connectors/discord/_source.py:L162] [SRC:python/cocoindex/connectors/discord/_source.py:L172]

```python
import os, pathlib
import cocoindex as coco
from cocoindex.connectors import discord, localfs
DISCORD = coco.ContextKey[discord.DiscordApp]("discord")

@coco.lifespan
async def coco_lifespan(builder: coco.EnvironmentBuilder):
    async with discord.DiscordApp(token=os.environ["DISCORD_BOT_TOKEN"]) as app:
        builder.provide(DISCORD, app)
        yield
@coco.fn(memo=True)
async def export_item(item: discord.DiscordMessage | discord.DiscordThread, out: localfs.DirTarget) -> None:
    if text := await item.read_text():
        out.declare_file(filename=f"{item.id}.md", content=text)
@coco.fn
async def app_main(channel_id: str) -> None:
    out = await localfs.mount_dir_target(pathlib.Path("./export"))
    channel = discord.DiscordChannel(app=coco.use_context(DISCORD), channel_id=channel_id)
    await coco.mount_each(export_item, channel.items(), out)
app = coco.App("DiscordExport", app_main, channel_id="1100000000000000001")
```

### Connect

`DiscordApp` [AST:python/cocoindex/connectors/discord/_source.py:L288] and `DiscordChannelInfo` [AST:python/cocoindex/connectors/discord/_source.py:L370]

```python
@dataclass(frozen=True)
class DiscordApp:
    token: str = field(repr=False)
    rate_limiter: RateLimiter | None = None
    async def list_channels(self, guild_id: str) -> list[DiscordChannelInfo]
    async def aclose(self) -> None
    async def __aenter__(self) -> Self
    async def __aexit__(self, *_exc_info: Any) -> None
@dataclass(frozen=True)
class DiscordChannelInfo:
    id: str; name: str
    type: int  # 0 text, 2 voice, 4 category, 5 announcement, 15 forum
    category_id: str | None
```

- Use the App as an async context manager, or call `aclose()`, to release its connections. Use one `DiscordApp` object per bot token: two with the same token pace their requests separately and can pass Discord's limits together. [SRC:python/cocoindex/connectors/discord/_source.py:L291] [SRC:python/cocoindex/connectors/discord/_source.py:L299]
- Requests are paced with no configuration. `rate_limiter` adds a budget on top. It is a `cocoindex.resources.rate_limit.RateLimiter`, for example `RateLimiter(max_rows_per_second=10)`. [SRC:python/cocoindex/connectors/discord/_source.py:L303] [SRC:python/cocoindex/connectors/discord/_source.py:L45] [SRC:python/cocoindex/_internal/core.pyi:L841]
- `list_channels` returns every type of channel, without threads. If you mount one component per listed channel, a channel that leaves the list loses its outputs, and Discord leaves out channels the bot can't view. To keep the outputs, name the channel IDs yourself. [SRC:python/cocoindex/connectors/discord/_source.py:L332] [SRC:python/cocoindex/connectors/discord/_source.py:L337] [SRC:python/cocoindex/connectors/discord/_source.py:L338]

### List a channel

`DiscordChannel` [AST:python/cocoindex/connectors/discord/_source.py:L1380]

```python
class DiscordChannel:
    def __init__(
        self, *, app: DiscordApp, channel_id: str,
        message_fields: Sequence[str] | None = None, thread_fields: Sequence[str] | None = None,
    ) -> None
    channel_id: str  # read-only property
    async def items(self) -> AsyncIterator[tuple[str, DiscordMessage | DiscordThread]]
```

- `items()` yields the main-stream messages, then the threads (forum posts included), each newest first and keyed by its ID. [SRC:python/cocoindex/connectors/discord/_source.py:L1439] [SRC:python/cocoindex/connectors/discord/_source.py:L1440]
- A message that starts a thread is not an item. It is that thread's `starter`, and the thread has the message's ID. [SRC:python/cocoindex/connectors/discord/_source.py:L1441]
- Text (0), announcement (5) and forum (15) channels only. Any other type raises `ValueError`. A private thread is listed only once the bot is added to it. [SRC:python/cocoindex/connectors/discord/_source.py:L1464] [SRC:python/cocoindex/connectors/discord/_source.py:L1445]
- `message_fields` and `thread_fields` choose the fields the items hold. A field left out is `None`, or `()` for a tuple field, so a change to it reruns nothing. This saves no requests. An unknown name raises `ValueError`. [SRC:python/cocoindex/connectors/discord/_source.py:L1393] [SRC:python/cocoindex/connectors/discord/_source.py:L1398] [SRC:python/cocoindex/connectors/discord/_source.py:L1344]

### One-shot and live updates

- **One-shot** (`live=False`, the default): `items()` is a plain async iterator. Each run lists the whole channel, and an item that is gone from Discord loses its outputs. [SRC:python/cocoindex/connectors/discord/_source.py:L1436] [SRC:python/cocoindex/connectors/discord/_source.py:L1449]
- **Live** (`live=True`): there is no live mode. `coco.mount_each` goes through `items()` once and watches nothing. [SRC:python/cocoindex/_internal/api.py:L578]
- To list again on a schedule in a live update, move the `mount_each` call into its own function and mount that: `await coco.mount(coco.auto_refresh(sync_channel, interval=datetime.timedelta(minutes=10)), channel_id, out)`. In a one-shot update it runs once. [AST:python/cocoindex/_internal/live_component.py:L635] [SRC:python/cocoindex/_internal/live_component.py:L654]

### Items

`DiscordMessage` [AST:python/cocoindex/connectors/discord/_source.py:L796] and its parts: `DiscordUser` [AST:python/cocoindex/connectors/discord/_source.py:L725], `DiscordAttachment` [AST:python/cocoindex/connectors/discord/_source.py:L738], `DiscordReaction` [AST:python/cocoindex/connectors/discord/_source.py:L758], `DiscordEmbed` [AST:python/cocoindex/connectors/discord/_source.py:L770] and `DiscordMessageRef` [AST:python/cocoindex/connectors/discord/_source.py:L786]

```python
@dataclass(frozen=True)
class DiscordMessage:
    id: str; guild_id: str | None; channel_id: str | None  # channel_id: the channel, or the thread
    type: int | None                  # 0 default, 19 reply, 7 a member joined, ...
    author: DiscordUser | None; webhook_id: str | None
    content: str | None               # Discord's Markdown, as stored
    mentions: tuple[DiscordUser, ...]; mention_roles: tuple[str, ...]; mention_everyone: bool | None
    attachments: tuple[DiscordAttachment, ...]
    embeds: tuple[DiscordEmbed, ...]  # bots' and webhooks' posts only
    reactions: tuple[DiscordReaction, ...]; pinned: bool | None
    timestamp: datetime | None; edited_timestamp: datetime | None
    reply_to: str | None              # the parent message's ID
    forwarded_from: DiscordMessageRef | None
    async def read_text(self) -> str
# each part is a @dataclass(frozen=True) too
class DiscordUser:
    id: str; username: str; global_name: str | None  # global_name: the display name; None if unset
    bot: bool                         # also True for a webhook's post
class DiscordAttachment:
    id: str; filename: str; size: int; content_type: str | None
    description: str | None; url: str  # description: the alt text; url: signed, and it expires
class DiscordReaction: emoji_id: str | None; emoji_name: str | None; count: int  # emoji_id: None for a Unicode emoji
class DiscordEmbed:
    title: str | None; description: str | None; url: str | None; author: str | None; footer: str | None
    fields: tuple[tuple[str, str], ...]  # (name, value) pairs
class DiscordMessageRef: guild_id: str | None; channel_id: str; message_id: str
```

`DiscordThread` [AST:python/cocoindex/connectors/discord/_source.py:L1108]. Get threads from `items()`. Don't build one yourself: the constructor takes the private `_ApiContext`, the App's HTTP client. [SRC:python/cocoindex/connectors/discord/_source.py:L1490] [SRC:python/cocoindex/connectors/discord/_source.py:L401]

```python
class DiscordThread:
    # every field is a read-only property
    id: str; guild_id: str | None
    parent_id: str | None             # the channel the thread is in
    type: int | None                  # 10 announcement thread, 11 public, 12 private
    name: str | None; tags: tuple[str, ...]  # a forum post's title, and its tags by name
    archived: bool | None; archive_timestamp: datetime | None; auto_archive_duration: int | None  # minutes
    locked: bool | None; invitable: bool | None
    pinned: bool | None; last_pin_timestamp: datetime | None  # pinned: a forum post at the top of its forum
    message_count: int | None         # after the first message; deleted ones not counted
    total_message_sent: int | None    # after the first message; never goes down
    last_message_id: str | None; member_count: int | None  # member_count stops at 50
    owner_id: str | None; create_timestamp: datetime | None
    rate_limit_per_user: int | None   # slow mode, in seconds
    starter: DiscordMessage | None    # the message it was started from; None for a forum post or a private thread
    async def messages(self) -> list[DiscordMessage]
    async def read_text(self) -> str
```

### What reruns, what it costs and what raises

- A memoized function that takes a thread reruns when one of the thread's fields or its starter changes. An edit or a reaction inside the thread changes none of them, so it waits for the thread's next change. [SRC:python/cocoindex/connectors/discord/_source.py:L1115] [SRC:python/cocoindex/connectors/discord/_source.py:L1118]
- Keep `message_count`, `total_message_sent` or `last_message_id` in `thread_fields`. Without all three, a new message inside a thread doesn't rerun it. [SRC:python/cocoindex/connectors/discord/_source.py:L1395]
- `messages()` returns the messages oldest first, with the starter first. It fetches them on first use and keeps them, so an unchanged memoized thread costs no request of its own. [SRC:python/cocoindex/connectors/discord/_source.py:L1268] [SRC:python/cocoindex/connectors/discord/_source.py:L1269]
- `DiscordMessage.read_text()` gives `"<author>: <text>"`, with embeds and display names written out, or `""` when there is no text. `DiscordThread.read_text()` gives the name, the tags and each message that has text, without notices. [SRC:python/cocoindex/connectors/discord/_source.py:L837] [SRC:python/cocoindex/connectors/discord/_source.py:L843] [SRC:python/cocoindex/connectors/discord/_source.py:L1291] [SRC:python/cocoindex/connectors/discord/_source.py:L1295]
- Discord's errors raise `_DiscordError`, a private subclass of `Exception`; its message names the likely fix. A network error raises httpx's own error. Any error fails the listing instead of cutting it short, so outputs are kept. [SRC:python/cocoindex/connectors/discord/_source.py:L183] [SRC:python/cocoindex/connectors/discord/_source.py:L533] [SRC:python/cocoindex/connectors/discord/_source.py:L1448]
- Without the Message Content intent, Discord sends messages with no text. The connector checks for it before the first listing, and again when messages look empty, and raises. [SRC:python/cocoindex/connectors/discord/_source.py:L1455] [SRC:python/cocoindex/connectors/discord/_source.py:L705] [SRC:python/cocoindex/connectors/discord/_source.py:L658]
- A 429, a 5xx and a network error are retried until the waits would pass 300 seconds in total. A 401 stops every later request of that App: fix the token and start again. [SRC:python/cocoindex/connectors/discord/_source.py:L94] [SRC:python/cocoindex/connectors/discord/_source.py:L557] [SRC:python/cocoindex/connectors/discord/_source.py:L157]
