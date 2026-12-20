# Resources — `cocoindex.resources.*`

Data types that connectors, ops and your own `@coco.fn` signatures share. Import each from its module: `cocoindex.resources` has no re-exports.

Contents: [Chunk](#chunk--cocoindexresourceschunk) · [File](#file--cocoindexresourcesfile) · [ID](#id--cocoindexresourcesid) · [Schema](#schema--cocoindexresourcesschema) · [Embedder](#embedder--cocoindexresourcesembedder) · [LiveMap](#livemap--cocoindexresourceslive_map) · [RateLimiter](#ratelimiter--cocoindexresourcesrate_limit) · [View](#view--cocoindexresourcesview)

## Chunk — `cocoindex.resources.chunk`

```python
@dataclass(frozen=True, slots=True)
class TextPosition:
    byte_offset: int      # byte offset from start of text
    char_offset: int      # character (not byte) offset from start of text
    line: int             # 1-based line number
    column: int           # 1-based column number

@dataclass(frozen=True, slots=True)
class Chunk:
    text: str
    start: TextPosition
    end: TextPosition
```
`TextPosition` [AST:python/cocoindex/resources/chunk.py:L9] · `Chunk` [AST:python/cocoindex/resources/chunk.py:L26]

Returned by `cocoindex.ops.text.RecursiveSplitter.split()` and `SeparatorSplitter.split()`, and used for the regions of a `CodeMatch`.

## File — `cocoindex.resources.file`

Public: `FileMetadata`, `FileLike`, `FilePath`, `FilePathMatcher`, `MatchAllFilePathMatcher`, `PatternFilePathMatcher`.

### FileMetadata

```python
class FileMetadata(NamedTuple):
    size: int
    modified_time: datetime
    content_fingerprint: bytes | None = None     # fingerprint from the backend, such as an S3 ETag
```
[AST:python/cocoindex/resources/file.py:L39]

### FileLike

Abstract base of the files that sources yield, with lazy metadata, cached content and memoization. Generic over `ResolvedPathT`, the backend's own path type (`pathlib.Path` for localfs, a `str` key for S3). [AST:python/cocoindex/resources/file.py:L56]

```python
class FileLike(ABC, Generic[ResolvedPathT]):
    def __init__(self, file_path: FilePath[ResolvedPathT], *, _metadata: FileMetadata | None = None) -> None: ...

    @property
    def file_path(self) -> FilePath[ResolvedPathT]: ...
    async def size(self) -> int: ...
    async def read(self, size: int = -1) -> bytes: ...             # whole reads are cached
    async def read_text(self, encoding: str | None = None, errors: str = "replace") -> str: ...   # None: BOM, else UTF-8
    async def content_fingerprint(self) -> bytes: ...

    # A source of your own implements these two:
    async def _fetch_metadata(self) -> FileMetadata: ...
    async def _read_impl(self, size: int = -1) -> bytes: ...      # -1 reads the whole file
    # and may override this one:
    async def _compute_content_fingerprint(self) -> bytes: ...    # default: the metadata's fingerprint, else a hash of the content
```
`file_path` [SRC:python/cocoindex/resources/file.py:L88] · `size` [SRC:python/cocoindex/resources/file.py:L108] · `read` [SRC:python/cocoindex/resources/file.py:L122] · `read_text` [SRC:python/cocoindex/resources/file.py:L143] · `content_fingerprint` [SRC:python/cocoindex/resources/file.py:L172] · `_fetch_metadata` [SRC:python/cocoindex/resources/file.py:L101] · `_read_impl` [SRC:python/cocoindex/resources/file.py:L115]

- `size()` is the only metadata `FileLike` exposes: the rest of `FileMetadata` sits behind the private `_ensure_metadata()` [SRC:python/cocoindex/resources/file.py:L94].
- As an argument of a memoized function, a file is unchanged when its modification time is the same. If the backend gives a fingerprint, that is compared even then, because a quick overwrite can keep a coarse modification time. When the time moved, the content fingerprint decides [SRC:python/cocoindex/resources/file.py:L197].

### FilePathMatcher

```python
class FilePathMatcher(Protocol):
    def is_dir_included(self, path: PurePath) -> bool: ...    # go into this directory?
    def is_file_included(self, path: PurePath) -> bool: ...   # include this file?

class MatchAllFilePathMatcher(FilePathMatcher): ...           # includes everything

class PatternFilePathMatcher(FilePathMatcher):
    def __init__(self, included_patterns: list[str] | None = None,
                 excluded_patterns: list[str] | None = None) -> None: ...   # ValueError for an invalid pattern
```
`FilePathMatcher` [AST:python/cocoindex/resources/file.py:L207] · `MatchAllFilePathMatcher` [AST:python/cocoindex/resources/file.py:L217] · `PatternFilePathMatcher` [AST:python/cocoindex/resources/file.py:L229]

```python
files = localfs.walk_dir(sourcedir, recursive=True,
    path_matcher=PatternFilePathMatcher(
        included_patterns=["**/*.md", "**/*.txt"],
        excluded_patterns=["**/.*", "!**/.github/**", "**/node_modules/**"],
    ))
```

- Patterns are [globset](https://docs.rs/globset) globs, matched against the whole relative path with forward slashes. `*` also matches `/`, so `*.md` and `**/*.md` both match at any depth, although the docstring says `*.py` matches in the root only; `{*.md,*.txt}` matches either [SRC:python/cocoindex/resources/file.py:L232] [SRC:rust/ops_text/src/pattern_matcher.rs:L8].
- An excluded directory excludes everything in it. An excluded pattern that starts with `!` lets a path back in, whichever pattern excluded it and wherever it stands in the list: above, `.github/node_modules/x.md` is let in although `**/node_modules/**` comes last [SRC:rust/ops_text/src/pattern_matcher.rs:L176]. The walk must also be able to enter the folder: with `["**/.*", "!**/ci.md"]`, `.github/ci.md` stays out, because `.github` itself is excluded. Write `!**/.github/**` or `!.github/ci.md` [SRC:rust/ops_text/src/pattern_matcher.rs:L209].
- Both calls get the path relative to the root of the walk or listing. Object-store sources apply `is_dir_included` to each folder above an object, so excluded folders work in `amazon_s3.list_objects` as they do in `localfs.walk_dir` [SRC:python/cocoindex/connectorkits/_object_store.py:L38].

### FilePath

```python
class FilePath(Generic[ResolvedPathT]):
    @property
    def base_dir(self) -> ContextKey[ResolvedPathT] | None: ...   # stable key of the base directory, for memoization
    @property
    def path(self) -> PurePath: ...                # relative to base_dir
    def resolve(self) -> ResolvedPathT: ...        # abstract: the backend's full path
    # plus PurePath-like members: /, parent, parents, name, stem, suffix, suffixes, parts,
    # with_name, with_stem, with_suffix, with_segments, is_absolute, is_relative_to,
    # relative_to, match, as_posix, joinpath
```
[AST:python/cocoindex/resources/file.py:L319]
`base_dir` [SRC:python/cocoindex/resources/file.py:L354] · `path` [SRC:python/cocoindex/resources/file.py:L367] · `resolve` [SRC:python/cocoindex/resources/file.py:L359]

`file.file_path.path` is a `PurePath` whichever backend the file came from. Call `resolve()` when you need the backend's path.

## ID — `cocoindex.resources.id`

Public: `generate_id`, `generate_uuid`, `IdGenerator`, `UuidGenerator`. All are stable across runs.

```python
# The same value for the same dep, within a component
@coco.fn(memo=True)
async def generate_id(_dep: Any = None) -> int: ...
@coco.fn(memo=True)
def generate_uuid(_dep: Any = None) -> uuid.UUID: ...

# A new value on every call, also for the same dep
class IdGenerator(coco.NotMemoKeyable):
    def __init__(self, deps: Any = None) -> None: ...
    async def next_id(self, dep: Any = None) -> int: ...

class UuidGenerator(coco.NotMemoKeyable):
    def __init__(self, deps: Any = None) -> None: ...
    def next_uuid(self, dep: Any = None) -> uuid.UUID: ...
```
`generate_id` [AST:python/cocoindex/resources/id.py:L31] · `generate_uuid` [AST:python/cocoindex/resources/id.py:L61] · `IdGenerator` [AST:python/cocoindex/resources/id.py:L89] · `next_id` [SRC:python/cocoindex/resources/id.py:L126] · `UuidGenerator` [AST:python/cocoindex/resources/id.py:L152] · `next_uuid` [SRC:python/cocoindex/resources/id.py:L190]

- Use a generator when inputs can repeat, such as chunks with the same text. Give each generator in one component its own `deps`.
- `generate_id` and `next_id` are async: await them. `generate_uuid` and `next_uuid` are not. (The docstring example of `IdGenerator` leaves out the `await`.)
- Integer IDs start at 1; 0 is reserved [SRC:python/cocoindex/resources/id.py:L48].
- The generators hold state, so they cannot be arguments of a memoized function.

```python
@coco.fn(memo=True)
async def process_doc(doc: Document, table: postgres.TableTarget[Row]) -> None:
    id_gen = IdGenerator(doc.path)
    for chunk in split(doc.content):
        table.declare_row(row=Row(id=await id_gen.next_id(chunk.text), text=chunk.text))
```

## Schema — `cocoindex.resources.schema`

How a vector column learns its size and element type.

```python
@runtime_checkable
class VectorSchemaProvider(Protocol):
    def __coco_vector_schema__(self) -> Awaitable[VectorSchema]: ...

class VectorSchema(msgspec.Struct, frozen=True, tag=True):     # also provides itself
    dtype: np.dtype
    size: int

@runtime_checkable
class MultiVectorSchemaProvider(Protocol):
    def __coco_multi_vector_schema__(self) -> Awaitable[MultiVectorSchema]: ...

class MultiVectorSchema(msgspec.Struct, frozen=True, tag=True):
    vector_schema: VectorSchema

async def get_vector_schema(obj: object) -> VectorSchema | None: ...
async def get_multi_vector_schema(obj: object) -> MultiVectorSchema | None: ...
```
`VectorSchemaProvider` [AST:python/cocoindex/resources/schema.py:L17] · `VectorSchema` [AST:python/cocoindex/resources/schema.py:L23] · `MultiVectorSchemaProvider` [AST:python/cocoindex/resources/schema.py:L43] · `MultiVectorSchema` [AST:python/cocoindex/resources/schema.py:L49] · `get_vector_schema` [AST:python/cocoindex/resources/schema.py:L33] · `get_multi_vector_schema` [AST:python/cocoindex/resources/schema.py:L58]

`get_vector_schema` takes a `ContextKey` (it looks the value up with `coco.use_context`), a `VectorSchemaProvider`, or anything else (it returns `None`). Connectors call it on the annotation of a column such as `Annotated[NDArray, EMBEDDER]`. The multi-vector types do the same for ColPali-style embeddings.

```python
class FixedSizeEmbedder:                   # any object with this method is a VectorSchemaProvider
    async def __coco_vector_schema__(self) -> VectorSchema:
        return VectorSchema(dtype=np.dtype(np.float32), size=384)
```

## Embedder — `cocoindex.resources.embedder`

```python
@runtime_checkable
class Embedder(Protocol):
    async def embed(self, text: str) -> NDArray[np.float32]: ...
```
[AST:python/cocoindex/resources/embedder.py:L15]

Satisfied by `SentenceTransformerEmbedder`, `LiteLLMEmbedder` and any class of yours with this method.

## LiveMap — `cocoindex.resources.live_map`

An in-memory map that is a target and a source at once: some components declare entries, and `coco.mount_each` runs one component per entry. `K` must be a `StableKey`, `V` any value that compares with `==`. [AST:python/cocoindex/resources/live_map.py:L231]

```python
class LiveMap(Generic[K, V]):                      # a coco.LiveMapView
    @classmethod
    async def create(cls) -> LiveMap[K, V]: ...    # await it inside a component
    def declare_entry(self, key: K, value: V) -> None: ...
    async def watch(self, subscriber: LiveMapSubscriber[K, V]) -> None: ...   # called by mount_each
```
`create` [SRC:python/cocoindex/resources/live_map.py:L272] · `declare_entry` [SRC:python/cocoindex/resources/live_map.py:L280] · `watch` [SRC:python/cocoindex/resources/live_map.py:L297]

```python
from cocoindex.resources.live_map import LiveMap

sessions: LiveMap[str, str] = await LiveMap.create()
await coco.mount(track_sessions, sessions)               # calls sessions.declare_entry(key, value)
await coco.mount_each(process_session, sessions)         # one component per entry
```

- Build it with `create()`, not with `LiveMap()`: until then it has no target behind it [SRC:python/cocoindex/resources/live_map.py:L260].
- An entry lives as long as a component declares it.
- A second `watch()` at the same time raises `RuntimeError`, so one `mount_each` per map [SRC:python/cocoindex/resources/live_map.py:L300].
- It is meant for live mode [SRC:python/cocoindex/resources/live_map.py:L10], and its content lives in this process only.

## RateLimiter — `cocoindex.resources.rate_limit`

```python
from cocoindex.resources.rate_limit import RateLimiter

class RateLimiter:
    def __new__(cls, max_rows_per_second: float, burst_window_secs: float = 1.0) -> RateLimiter: ...
    async def acquire(self, n: int = 1) -> None: ...      # waits until n tokens are there; first come, first served
```
[SRC:python/cocoindex/resources/rate_limit.py:L11], declared in the Rust extension's type stub [SRC:python/cocoindex/_internal/core.pyi:L831] · `acquire` [SRC:python/cocoindex/_internal/core.pyi:L843]

A token bucket. Up to `max_rows_per_second * burst_window_secs` tokens gather while it is idle. Hand it to `@coco.fn.as_async(batching=True, rate_limiter=...)`, where each batch takes one token (see [component-api.md](component-api.md#batching-and-rate-limits)), or await `acquire()` yourself. It is not a `coco.` name: import it from this module.

## View — `cocoindex.resources.view`

Text made from a source file whose parts still point back to it. `cocoindex.ops.code.render_match` returns one.

```python
@dataclass(frozen=True, slots=True)
class SourceView:
    text: str
    segments: list[ViewSegment]
    # properties start, end: TextPosition of the view's own content, without the frames

@dataclass(frozen=True, slots=True)
class ViewSegment:
    start: TextPosition
    end: TextPosition
    kind: Literal["frame", "content"]     # "frame": head line of an enclosing scope
    summary: str | None                   # stands in for the covered source when set
    rendered_start: int                   # character offsets in SourceView.text
    rendered_end: int
```
`SourceView` [AST:python/cocoindex/resources/view.py:L47] · `ViewSegment` [AST:python/cocoindex/resources/view.py:L15]
