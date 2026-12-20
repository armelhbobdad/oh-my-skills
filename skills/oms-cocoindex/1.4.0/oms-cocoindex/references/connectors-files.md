# Connectors: files and object stores

Import a package with `from cocoindex.connectors import <package>`. Pass what a source's `items()` returns to `coco.mount_each`.
`localfs` is a source and a target; S3, Azure Blob, OCI and Google Drive are sources; `google_docs` is a target.

Contents: [Local filesystem](#local-filesystem--cocoindexconnectorslocalfs) · [Amazon S3](#amazon-s3--cocoindexconnectorsamazon_s3) · [Azure Blob Storage](#azure-blob-storage--cocoindexconnectorsazure_blob) · [OCI Object Storage](#oci-object-storage--cocoindexconnectorsoci_object_storage) · [Google Drive](#google-drive--cocoindexconnectorsgoogle_drive) · [Google Docs](#google-docs--cocoindexconnectorsgoogle_docs). Which package to take, and what they share: [connectors.md](connectors.md).

## Local filesystem — `cocoindex.connectors.localfs`

Source and target. No extra to install: `watchdog`, which live mode uses, is a core dependency [SRC:pyproject.toml:L17]. There is no client. A directory is a `pathlib.Path`, a `localfs.FilePath`, or a `coco.ContextKey[pathlib.Path]`; the pipeline puts the base directory's `pathlib.Path` in the key [SRC:python/cocoindex/connectors/localfs/_common.py:L74].

```python
import pathlib
from typing import AsyncIterator
import cocoindex as coco
from cocoindex.connectors import localfs
from cocoindex.resources.file import PatternFilePathMatcher

SOURCE_DIR = coco.ContextKey[pathlib.Path]("source_dir")
OUTPUT_DIR = coco.ContextKey[pathlib.Path]("output_dir")

@coco.lifespan
async def coco_lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    builder.provide(SOURCE_DIR, pathlib.Path("./data"))
    builder.provide(OUTPUT_DIR, pathlib.Path("./out"))
    yield

@coco.fn(memo=True)
async def process_file(file: localfs.File, out: localfs.DirTarget) -> None:
    out.declare_file(f"{file.file_path.path}.txt", await file.read_text(), create_parent_dirs=True)

@coco.fn
async def app_main() -> None:
    out = await localfs.mount_dir_target(OUTPUT_DIR)
    matcher = PatternFilePathMatcher(included_patterns=["**/*.md"])
    files = localfs.walk_dir(SOURCE_DIR, recursive=True, live=True, path_matcher=matcher)
    await coco.mount_each(process_file, files.items(), out)
```

### Paths

`FilePath` [AST:python/cocoindex/connectors/localfs/_common.py:L12]

```python
class FilePath(file.FilePath[pathlib.Path]):
    def __init__(self, path: str | pathlib.PurePath = ".", *, base_dir: ContextKey[pathlib.Path] | None = None) -> None
    def resolve(self) -> pathlib.Path
```
[AST:python/cocoindex/connectors/localfs/_common.py:L12]

The base class is `cocoindex.resources.file.FilePath`. It adds `path`, `base_dir`, `name`, `stem`, `suffix`, `parts`, `parent`, the `/` operator, `with_name()`, `with_suffix()` and `as_posix()` [SRC:python/cocoindex/resources/file.py:L330].

### Source: walk a directory

`walk_dir` [AST:python/cocoindex/connectors/localfs/_source.py:L344]

```python
def walk_dir(
    path: FilePath | Path | ContextKey[Path],
    *,
    live: bool = False,
    recursive: bool = False,
    path_matcher: FilePathMatcher | None = None,
    rescan_interval: datetime.timedelta | None = _DEFAULT_RESCAN_INTERVAL,  # 1 hour
    debounce: datetime.timedelta | None = _DEFAULT_DEBOUNCE,  # 100 milliseconds
    debounce_max_wait: datetime.timedelta | None = None,
) -> DirWalker
```

`DirWalker` [AST:python/cocoindex/connectors/localfs/_source.py:L75]: what `walk_dir` returns. Its constructor takes the same parameters.

```python
class DirWalker:
    def __init__(self, path: FilePath | Path | ContextKey[Path], *, live: bool = False, recursive: bool = False, path_matcher: FilePathMatcher | None = None, rescan_interval: datetime.timedelta | None = _DEFAULT_RESCAN_INTERVAL, debounce: datetime.timedelta | None = _DEFAULT_DEBOUNCE, debounce_max_wait: datetime.timedelta | None = None) -> None
    def items(self) -> _AsyncIterable[tuple[str, File]]  # collections.abc.AsyncIterable
    async def __aiter__(self) -> AsyncIterator[File]
```

`File` [AST:python/cocoindex/connectors/localfs/_source.py:L35]: one file of the walk.

```python
class File(_file.FileLike[pathlib.Path]):  # _file is cocoindex.resources.file
    def __init__(self, file_path: FilePath, *, _stat: os.stat_result | None = None) -> None
```

- `File` inherits from `cocoindex.resources.file.FileLike`: `await file.read(size=-1)`, `await file.read_text(encoding=None, errors="replace")`, `await file.size()`, `await file.content_fingerprint()` and the property `file.file_path` [SRC:python/cocoindex/resources/file.py:L143].
- `FilePathMatcher` is the Protocol in `cocoindex.resources.file` with `is_dir_included(path)` and `is_file_included(path)`. `PatternFilePathMatcher` there implements it with glob patterns [AST:python/cocoindex/resources/file.py:L207].

### Target: write files

`mount_dir_target` [AST:python/cocoindex/connectors/localfs/_target.py:L556]: mounts the directory and returns a `DirTarget` you can use at once.

```python
async def mount_dir_target(path: FilePath | pathlib.Path | ContextKey[pathlib.Path], *, create_parent_dirs: bool = True) -> DirTarget[coco.ResolvedS]
```

`DirTarget` [AST:python/cocoindex/connectors/localfs/_target.py:L404]

```python
class DirTarget(Generic[coco.MaybePendingS], coco.ResolvesTo["DirTarget"]):
    def __init__(self, provider: coco.TargetStateProvider[_EntrySpec, _EntryHandler, coco.MaybePendingS]) -> None
    def declare_file(self: "DirTarget", filename: str | pathlib.PurePath, content: bytes | str, *, create_parent_dirs: bool = False) -> None
    def declare_dir_target(self: "DirTarget", path: str | pathlib.PurePath, *, create_parent_dirs: bool = False) -> "DirTarget[coco.PendingS]"
```

`declare_file` [AST:python/cocoindex/connectors/localfs/_target.py:L583]: one file, with no directory target.

```python
@coco.fn
def declare_file(path: FilePath | pathlib.Path | ContextKey[pathlib.Path], content: bytes | str, *, create_parent_dirs: bool = False) -> None
```

`declare_dir_target` [AST:python/cocoindex/connectors/localfs/_target.py:L488]: returns a pending target. Call it as `await coco.use_mount(localfs.declare_dir_target, path)` to get the usable one.

```python
@coco.fn
def declare_dir_target(path: FilePath | pathlib.Path | ContextKey[pathlib.Path], *, create_parent_dirs: bool = True) -> DirTarget[coco.PendingS]
```

`dir_target` [AST:python/cocoindex/connectors/localfs/_target.py:L523]: the target state itself, for `coco.mount_target()`. `mount_dir_target` wraps the provider that `coco.mount_target()` returns in a `DirTarget` [SRC:python/cocoindex/connectors/localfs/_target.py:L576].

```python
def dir_target(path: FilePath | pathlib.Path | ContextKey[pathlib.Path], *, create_parent_dirs: bool = True) -> coco.TargetState[_EntryHandler]
```

Two types in these signatures are private to `_target.py`. `_EntrySpec` is a frozen dataclass with `entry_spec` (the file's bytes, or a directory marker) and `create_parent_dirs` [SRC:python/cocoindex/connectors/localfs/_target.py:L91]. `_EntryHandler` is the `coco.TargetHandler` for the entries of one directory [SRC:python/cocoindex/connectors/localfs/_target.py:L312].

### What the calls do

- The walk stays in the given directory unless `recursive=True` [SRC:python/cocoindex/connectors/localfs/_source.py:L158].
- A root that is not a directory raises `ValueError` when the iteration starts, not when `walk_dir` is called [SRC:python/cocoindex/connectors/localfs/_source.py:L132].
- A directory the process cannot read is skipped without an error [SRC:python/cocoindex/connectors/localfs/_source.py:L145].
- `items()` keys a file by its path relative to the root, with `/` separators [SRC:python/cocoindex/connectors/localfs/_source.py:L200]. `file.file_path.path` starts with the root you passed, so under `pathlib.Path("./data")` it is `data/a.md`; under a bare `ContextKey` it is `a.md` [SRC:python/cocoindex/connectors/localfs/_source.py:L179].
- `FilePath.resolve()` with a `base_dir` reads the key with `coco.use_context()`, so it works only inside a component [SRC:python/cocoindex/connectors/localfs/_common.py:L60].
- A memoized function counts a file with an unchanged modification time as unchanged and does not hash it [SRC:python/cocoindex/resources/file.py:L197].
- `live=True` only changes what `items()` returns: a live view instead of a plain async iterable [SRC:python/cocoindex/connectors/localfs/_source.py:L193]. Changes are followed in `app.update(live=True)`; in any other update the watch ends after the first scan [SRC:python/cocoindex/_internal/live_component.py:L544].
- In live mode a file is processed after it has been quiet for `debounce`, and at the latest after `debounce_max_wait`, which defaults to ten times `debounce` [SRC:python/cocoindex/connectors/localfs/_source.py:L72]. `debounce=None` processes a change at once [SRC:python/cocoindex/connectors/localfs/_source.py:L112]. A negative `debounce` raises `ValueError` [SRC:python/cocoindex/connectors/localfs/_source.py:L116], and so does a `debounce_max_wait` below `debounce` [SRC:python/cocoindex/connectors/localfs/_source.py:L121].
- A live walk scans the whole directory again every `rescan_interval`, one hour by default; `None` turns that off [SRC:python/cocoindex/connectors/localfs/_source.py:L69].
- A file that is no longer declared is deleted [SRC:python/cocoindex/connectors/localfs/_target.py:L103]. A directory target that is no longer declared is removed with everything in it, files the pipeline did not write included [SRC:python/cocoindex/connectors/localfs/_target.py:L106].
- `create_parent_dirs` is `True` for the three directory functions and `False` for `declare_file` and for both `DirTarget` methods. Without it, a write under a missing parent fails [SRC:python/cocoindex/connectors/localfs/_target.py:L113].
- A name given to a `DirTarget` must stay inside its directory. `ValueError` is raised for an absolute name [SRC:python/cocoindex/connectors/localfs/_target.py:L68], for one that leaves the directory [SRC:python/cocoindex/connectors/localfs/_target.py:L77], and for one that names the directory itself [SRC:python/cocoindex/connectors/localfs/_target.py:L79].
- A file whose declared content did not change is not written again. The check compares with the tracking record, not with the file on disk, so it does not repair a hand edit to an output file [SRC:python/cocoindex/connectors/localfs/_target.py:L287].
- Two root directory targets that overlap log a warning: a file under both is managed twice [SRC:python/cocoindex/connectors/localfs/_target.py:L220].

**Internal names**: no `__all__` lists `to_file_path`.

- `from cocoindex.connectors.localfs._common import to_file_path`: `def to_file_path(path: FilePath | pathlib.Path | ContextKey[pathlib.Path]) -> FilePath`, the conversion that `walk_dir` and the module's target functions apply to `path` [AST:python/cocoindex/connectors/localfs/_common.py:L69].

## Amazon S3 — `cocoindex.connectors.amazon_s3`

Source only. `pip install "cocoindex[amazon_s3]"`, which brings `aiobotocore` [SRC:pyproject.toml:L104]. Every call takes an open aiobotocore S3 client. Its type, `AioBaseClient`, is aiobotocore's own [SRC:python/cocoindex/connectors/amazon_s3/_source.py:L27]. The pipeline opens the client in the lifespan and puts it in the `ContextKey`.

```python
import pathlib
from typing import AsyncIterator
import aiobotocore.session
from aiobotocore.client import AioBaseClient
import cocoindex as coco
from cocoindex.connectors import amazon_s3, localfs

S3_CLIENT = coco.ContextKey[AioBaseClient]("s3_client")

@coco.lifespan
async def coco_lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    async with aiobotocore.session.get_session().create_client("s3") as client:
        builder.provide(S3_CLIENT, client)
        yield

@coco.fn(memo=True)
async def process_file(file: amazon_s3.S3File, out: localfs.DirTarget) -> None:
    out.declare_file(f"{file.file_path.path}.txt", await file.read_text(), create_parent_dirs=True)

@coco.fn
async def app_main() -> None:
    out = await localfs.mount_dir_target(pathlib.Path("./out"))
    files = amazon_s3.list_objects(coco.use_context(S3_CLIENT), "my-bucket", prefix="docs/")
    await coco.mount_each(process_file, files.items(), out)
```

### List objects

`list_objects` [AST:python/cocoindex/connectors/amazon_s3/_source.py:L357]

```python
def list_objects(
    client: AioBaseClient,
    bucket_name: str,
    *,
    prefix: str = "",
    path_matcher: file.FilePathMatcher | None = None,
    max_file_size: int | None = None,
) -> S3Walker
```

`S3Walker` [AST:python/cocoindex/connectors/amazon_s3/_source.py:L266]: what `list_objects` returns.

```python
class S3Walker:
    def __init__(self, client: AioBaseClient, bucket_name: str, *, prefix: str = "", path_matcher: file.FilePathMatcher | None = None, max_file_size: int | None = None) -> None
    async def items(self) -> AsyncIterator[tuple[str, S3File]]
    async def __aiter__(self) -> AsyncIterator[S3File]
```

`file` in these signatures is the module `cocoindex.resources.file`. `FilePathMatcher` there is a Protocol with `is_dir_included(path)` and `is_file_included(path)`; `PatternFilePathMatcher(included_patterns=None, excluded_patterns=None)` implements it with glob patterns [AST:python/cocoindex/resources/file.py:L229].

### Get or read one object

`get_object` [AST:python/cocoindex/connectors/amazon_s3/_source.py:L175]: one `S3File`. Pass an S3 URI, or a bucket and a key, as positional arguments.

```python
@overload
async def get_object(client: AioBaseClient, uri: str, /) -> S3File
@overload
async def get_object(client: AioBaseClient, bucket_name: str, key: str, /) -> S3File
async def get_object(client: AioBaseClient, bucket_name_or_uri: str, key: str | None = None) -> S3File
```

`read` [AST:python/cocoindex/connectors/amazon_s3/_source.py:L237]: the bytes of one object, with no metadata request. `size=-1` reads the whole object.

```python
async def read(client: AioBaseClient, uri: str, size: int = -1) -> bytes
```

### File types

`S3File` [AST:python/cocoindex/connectors/amazon_s3/_source.py:L102]: the file the calls above yield or return.

```python
class S3File(file.FileLike[str]):
    def __init__(self, client: AioBaseClient, file_path: S3FilePath, *, _metadata: file.FileMetadata | None = None) -> None
```

It inherits `await file.read(size=-1)`, `await file.read_text(encoding=None, errors="replace")`, `await file.size()`, `await file.content_fingerprint()` and the property `file_path` from `FileLike` [SRC:python/cocoindex/resources/file.py:L143]. `FileMetadata` is a `NamedTuple` of `size`, `modified_time` and `content_fingerprint: bytes | None = None` [AST:python/cocoindex/resources/file.py:L39].

`S3FilePath` [AST:python/cocoindex/connectors/amazon_s3/_source.py:L66]

```python
class S3FilePath(ObjectStoreFilePath):
    def __init__(self, bucket_name: str, path: str | PurePath, *, object_key: str) -> None
    @property
    def bucket_name(self) -> str
```

`ObjectStoreFilePath` is a shared base class in `cocoindex.connectorkits._object_store`. `resolve()` returns the full object key, and `path` is the key relative to the prefix [SRC:python/cocoindex/connectorkits/_object_store.py:L55].

### What the calls do

- Importing the package without `aiobotocore` raises `ImportError` with the install hint [SRC:python/cocoindex/connectors/amazon_s3/_source.py:L29].
- `prefix` names a folder: `"docs"` and `"docs/"` both list `docs/...`, and neither lists `docsa.md` [SRC:python/cocoindex/connectorkits/_object_store.py:L24].
- `items()` keys an object by its key relative to the prefix, exactly as stored. A folder marker (a key that ends with `/`) is skipped [SRC:python/cocoindex/connectorkits/_object_store.py:L33].
- `path_matcher` gets that relative key. It also gets each parent folder as a directory, so an excluded folder excludes everything under it [SRC:python/cocoindex/connectorkits/_object_store.py:L46].
- `max_file_size` is in bytes; only larger objects are skipped [SRC:python/cocoindex/connectors/amazon_s3/_source.py:L327].
- There is no live mode. `items()` is a plain async generator, so a new object is seen at the next update [SRC:python/cocoindex/connectors/amazon_s3/_source.py:L296].
- `get_object` sends a `head_object` request at once [SRC:python/cocoindex/connectors/amazon_s3/_source.py:L160]. It raises `ValueError` for a URI with a separate key [SRC:python/cocoindex/connectors/amazon_s3/_source.py:L223], and for a bucket name without a key [SRC:python/cocoindex/connectors/amazon_s3/_source.py:L232].
- `read` takes an `s3://bucket/key` URI only, and raises `ValueError` for anything else [SRC:python/cocoindex/connectors/amazon_s3/_source.py:L58].
- The object's ETag is its content fingerprint [SRC:python/cocoindex/connectors/amazon_s3/_source.py:L52]. A memoized function compares it even when the modification time is unchanged [SRC:python/cocoindex/resources/file.py:L197].
- `S3FilePath` raises `ValueError` when `object_key` does not end with `path` [SRC:python/cocoindex/connectorkits/_object_store.py:L73].

## Azure Blob Storage — `cocoindex.connectors.azure_blob`

Source only. `pip install "cocoindex[azure_blob]" aiohttp`: the extra brings `azure-identity` and `azure-storage-blob` [SRC:pyproject.toml:L105] but not `aiohttp`, which the async client below needs. Every call takes a container client. Use the async `ContainerClient` of `azure.storage.blob.aio`, which is the Azure SDK's type [SRC:docs/src/content/docs/connectors/azure_blob.mdx:L68]. The pipeline opens it in the lifespan and puts it in the `ContextKey`.

```python
import pathlib
from typing import AsyncIterator
from azure.identity.aio import DefaultAzureCredential
from azure.storage.blob.aio import ContainerClient
import cocoindex as coco
from cocoindex.connectors import azure_blob, localfs

CONTAINER = coco.ContextKey[ContainerClient]("azure_container")

@coco.lifespan
async def coco_lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    credential = DefaultAzureCredential()
    try:
        async with ContainerClient(account_url="https://myaccount.blob.core.windows.net", container_name="docs", credential=credential) as client:
            builder.provide(CONTAINER, client)
            yield
    finally:
        await credential.close()

@coco.fn(memo=True)
async def process_file(file: azure_blob.AzureBlobFile, out: localfs.DirTarget) -> None:
    out.declare_file(f"{file.file_path.path}.txt", await file.read_text(), create_parent_dirs=True)

@coco.fn
async def app_main() -> None:
    out = await localfs.mount_dir_target(pathlib.Path("./out"))
    files = azure_blob.list_blobs(coco.use_context(CONTAINER), prefix="reports/")
    await coco.mount_each(process_file, files.items(), out)
```

### List blobs

`list_blobs` [AST:python/cocoindex/connectors/azure_blob/_source.py:L313]

```python
def list_blobs(
    container_client: _ContainerClient,
    *,
    prefix: str = "",
    path_matcher: file.FilePathMatcher | None = None,
    max_file_size: int | None = None,
) -> AzureBlobWalker
```

`AzureBlobWalker` [AST:python/cocoindex/connectors/azure_blob/_source.py:L247]: what `list_blobs` returns.

```python
class AzureBlobWalker:
    def __init__(self, container_client: _ContainerClient, *, prefix: str = "", path_matcher: file.FilePathMatcher | None = None, max_file_size: int | None = None) -> None
    async def items(self) -> AsyncIterator[tuple[str, AzureBlobFile]]
    async def __aiter__(self) -> AsyncIterator[AzureBlobFile]
```

`file` in these signatures is the module `cocoindex.resources.file`. `FilePathMatcher` there is a Protocol with `is_dir_included(path)` and `is_file_included(path)`; `PatternFilePathMatcher(included_patterns=None, excluded_patterns=None)` implements it with glob patterns [AST:python/cocoindex/resources/file.py:L229].

### Get or read one blob

`get_blob` [AST:python/cocoindex/connectors/azure_blob/_source.py:L216]: one `AzureBlobFile`, with its metadata fetched.

```python
async def get_blob(container_client: _ContainerClient, blob_name: str) -> AzureBlobFile
```

`read` [AST:python/cocoindex/connectors/azure_blob/_source.py:L234]: the bytes of one blob, with no metadata request. `size=-1` reads the whole blob.

```python
async def read(container_client: _ContainerClient, blob_name: str, size: int = -1) -> bytes
```

### File types

`AzureBlobFile` [AST:python/cocoindex/connectors/azure_blob/_source.py:L177]

```python
class AzureBlobFile(file.FileLike[str]):
    def __init__(self, container_client: _ContainerClient, file_path: AzureBlobFilePath, *, _metadata: file.FileMetadata | None = None) -> None
    @property
    def file_path(self) -> AzureBlobFilePath
```

It inherits `await file.read(size=-1)`, `await file.read_text(encoding=None, errors="replace")`, `await file.size()` and `await file.content_fingerprint()` from `FileLike` [SRC:python/cocoindex/resources/file.py:L143]. `FileMetadata` is a `NamedTuple` of `size`, `modified_time` and `content_fingerprint: bytes | None = None` [AST:python/cocoindex/resources/file.py:L39].

`AzureBlobFilePath` [AST:python/cocoindex/connectors/azure_blob/_source.py:L128]

```python
class AzureBlobFilePath(ObjectStoreFilePath):
    def __init__(self, account_name: str, container_name: str, path: str | PurePath, *, blob_name: str) -> None
    @property
    def account_name(self) -> str
    @property
    def container_name(self) -> str
    @property
    def blob_name(self) -> str
```

`ObjectStoreFilePath` is a shared base class in `cocoindex.connectorkits._object_store`. `resolve()` and `blob_name` return the full blob name, and `path` is the name relative to the prefix [SRC:python/cocoindex/connectors/azure_blob/_source.py:L162].

`_ContainerClient` is a Protocol private to `_source.py` [SRC:python/cocoindex/connectors/azure_blob/_source.py:L55]. A client needs these members:

```python
class _ContainerClient(Protocol):
    @property
    def account_name(self) -> str | None
    @property
    def container_name(self) -> str | None
    @property
    def url(self) -> str
    def list_blobs(self, *, name_starts_with: str | None = None) -> AsyncIterable[_BlobProperties]
    def get_blob_client(self, blob: str, snapshot: str | None = None, *, version_id: str | None = None) -> object
```

`_BlobProperties` is a Protocol with the properties `name: str`, `size: int`, `last_modified: datetime` and `etag: str | None` [SRC:python/cocoindex/connectors/azure_blob/_source.py:L29].

### What the calls do

- The client must be an async one: the connector iterates its `list_blobs()` with `async for` [SRC:python/cocoindex/connectors/azure_blob/_source.py:L277] and awaits the blob client's `download_blob()` [SRC:python/cocoindex/connectors/azure_blob/_source.py:L212].
- `list_blobs` and `get_blob` raise `ValueError` when the client gives no account and container name, neither as attributes nor in its `url` [SRC:python/cocoindex/connectors/azure_blob/_source.py:L107].
- `prefix` names a folder: `"docs"` and `"docs/"` both list `docs/...`, and neither lists `docsa.md` [SRC:python/cocoindex/connectorkits/_object_store.py:L24].
- `items()` keys a blob by its name relative to the prefix, exactly as stored. A folder marker (a name that ends with `/`) is skipped [SRC:python/cocoindex/connectorkits/_object_store.py:L33].
- `path_matcher` gets that relative name. It also gets each parent folder as a directory, so an excluded folder excludes everything under it [SRC:python/cocoindex/connectorkits/_object_store.py:L46].
- `max_file_size` is in bytes; only larger blobs are skipped [SRC:python/cocoindex/connectors/azure_blob/_source.py:L290].
- There is no live mode. `items()` is a plain async generator, so a new blob is seen at the next update [SRC:python/cocoindex/connectors/azure_blob/_source.py:L271].
- The blob's ETag is its content fingerprint [SRC:python/cocoindex/connectors/azure_blob/_source.py:L117]. A memoized function compares it even when the modification time is unchanged [SRC:python/cocoindex/resources/file.py:L197].
- `AzureBlobFilePath` raises `ValueError` when `blob_name` does not end with `path` [SRC:python/cocoindex/connectorkits/_object_store.py:L73].

## OCI Object Storage — `cocoindex.connectors.oci_object_storage`

Source only, with an optional live mode. `pip install "cocoindex[oci]"`; the extra is named `oci`, not after the package [SRC:pyproject.toml:L112]. Live mode over OCI Streaming also needs the `kafka` extra [SRC:pyproject.toml:L110]. Every call takes the SDK's synchronous `oci.object_storage.ObjectStorageClient` [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L624]. The pipeline builds it in the lifespan and puts it in the `ContextKey`.

```python
import pathlib
from typing import AsyncIterator
import oci
from confluent_kafka.aio import AIOConsumer
from oci.object_storage import ObjectStorageClient
import cocoindex as coco
from cocoindex.connectors import kafka, localfs, oci_object_storage

OCI_CLIENT = coco.ContextKey[ObjectStorageClient]("oci_client")
CONSUMER_CONFIG = {"bootstrap.servers": "my-stream-pool:9092", "group.id": "docs-index",
                   "auto.offset.reset": "earliest", "enable.auto.commit": False}

@coco.lifespan
async def coco_lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    builder.provide(OCI_CLIENT, ObjectStorageClient(oci.config.from_file()))
    yield

@coco.fn(memo=True)
async def process_file(file: oci_object_storage.OCIFile, out: localfs.DirTarget) -> None:
    out.declare_file(f"{file.file_path.path}.txt", await file.read_text(), create_parent_dirs=True)

@coco.fn
async def app_main() -> None:
    out = await localfs.mount_dir_target(pathlib.Path("./out"))
    events = kafka.topic_as_stream(AIOConsumer(CONSUMER_CONFIG), ["bucket-events"]).payloads()
    files = oci_object_storage.list_objects(
        coco.use_context(OCI_CLIENT), "my-namespace", "my-bucket", prefix="docs/", live_stream=events)
    await coco.mount_each(process_file, files.items(), out)
```

Leave `live_stream` out for a pipeline that only scans. `AIOConsumer` is confluent-kafka's type [SRC:python/cocoindex/connectors/kafka/_source.py:L27]; pass one that is not subscribed yet. A real stream pool also needs its SASL settings in the consumer's configuration [SRC:examples/oci_object_storage_embedding/main.py:L103].

### List objects

`list_objects` [AST:python/cocoindex/connectors/oci_object_storage/_source.py:L648]

```python
def list_objects(
    client: Any,
    namespace: str,
    bucket_name: str,
    *,
    prefix: str = "",
    path_matcher: file.FilePathMatcher | None = None,
    max_file_size: int | None = None,
    live_stream: LiveStream[bytes] | None = None,
    logic_version: str | None = None,
) -> OCIWalker
```

`OCIWalker` [AST:python/cocoindex/connectors/oci_object_storage/_source.py:L258]: what `list_objects` returns.

```python
class OCIWalker:
    def __init__(self, client: Any, namespace: str, bucket_name: str, *, prefix: str = "", path_matcher: file.FilePathMatcher | None = None, max_file_size: int | None = None, live_stream: LiveStream[bytes] | None = None, logic_version: str | None = None) -> None
    @property
    def namespace(self) -> str
    @property
    def bucket_name(self) -> str
    def items(self) -> AsyncIterable[tuple[str, OCIFile]]
    async def __aiter__(self) -> AsyncIterator[OCIFile]
```

- `LiveStream` is a Protocol with one method, `async def watch(self, subscriber: LiveStreamSubscriber[_M_co]) -> None`. It is in `cocoindex._internal.live_component`, not in `cocoindex` itself [AST:python/cocoindex/_internal/live_component.py:L164]. `kafka.topic_as_stream(consumer, topics).payloads()` returns one [SRC:python/cocoindex/connectors/kafka/_source.py:L267].
- `file` is the module `cocoindex.resources.file`. `FilePathMatcher` there is a Protocol with `is_dir_included(path)` and `is_file_included(path)`; `PatternFilePathMatcher(included_patterns=None, excluded_patterns=None)` implements it with glob patterns [AST:python/cocoindex/resources/file.py:L229].

### Get or read one object

`get_object` [AST:python/cocoindex/connectors/oci_object_storage/_source.py:L598]: one `OCIFile`, with its metadata fetched.

```python
async def get_object(client: Any, namespace: str, bucket_name: str, object_name: str) -> OCIFile
```

`read` [AST:python/cocoindex/connectors/oci_object_storage/_source.py:L614]: the bytes of one object, with no metadata request. `size=-1` reads the whole object.

```python
async def read(client: Any, namespace: str, bucket_name: str, object_name: str, size: int = -1) -> bytes
```

### File types

`OCIFile` [AST:python/cocoindex/connectors/oci_object_storage/_source.py:L144]

```python
class OCIFile(file.FileLike[str]):
    def __init__(self, client: Any, file_path: OCIFilePath, *, _metadata: file.FileMetadata | None = None) -> None
    @property
    def file_path(self) -> OCIFilePath
    async def exists(self) -> bool
```

It inherits `await file.read(size=-1)`, `await file.read_text(encoding=None, errors="replace")`, `await file.size()` and `await file.content_fingerprint()` from `FileLike` [SRC:python/cocoindex/resources/file.py:L143]. `FileMetadata` is a `NamedTuple` of `size`, `modified_time` and `content_fingerprint: bytes | None = None` [AST:python/cocoindex/resources/file.py:L39].

`OCIFilePath` [AST:python/cocoindex/connectors/oci_object_storage/_source.py:L91]

```python
class OCIFilePath(ObjectStoreFilePath):
    def __init__(self, namespace: str, bucket_name: str, path: str | PurePath, *, object_name: str) -> None
    @property
    def namespace(self) -> str
    @property
    def bucket_name(self) -> str
    @property
    def object_name(self) -> str
```

`ObjectStoreFilePath` is a shared base class in `cocoindex.connectorkits._object_store`. `resolve()` and `object_name` return the full object name, and `path` is the name relative to the prefix [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L129]. The constructor raises `ValueError` when `object_name` does not end with `path` [SRC:python/cocoindex/connectorkits/_object_store.py:L73].

### What the calls do

- `prefix` names a folder: `"logs"` and `"logs/"` both list `logs/...`, and neither lists `logsa.txt` [SRC:python/cocoindex/connectorkits/_object_store.py:L24].
- `items()` keys an object by its name relative to the prefix, exactly as stored; folder markers are skipped. The scan and the live events use the same keys [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L307].
- With `live_stream`, `items()` returns a live view: a full scan, then the changes that events report [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L367]. Events are followed in `app.update(live=True)`; in any other update the watch ends after the first scan [SRC:python/cocoindex/_internal/live_component.py:L544].
- The stream must carry OCI Object Storage events as JSON. A message it cannot parse is logged and skipped [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L520]. Events of another namespace or bucket are ignored [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L531].
- An event only says which object to look at. The connector asks OCI whether the object exists, then updates it or deletes it [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L562].
- When that request fails with another status than 404, the event is logged and skipped [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L565].
- `max_file_size` applies to the scan and to events. An event for an object that is now too large is ignored; it does not delete what the earlier version produced [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L587].
- `logic_version` skips the startup scan when the last completed scan recorded the same string [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L423]. Change it whenever the processing code changes, and use a durable stream (a stable `group.id` with committed offsets) [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L685].
- A listed object has its MD5 as content fingerprint [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L248]. An object from `get_object` or from an event has its ETag [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L235]. A memoized function compares the two values, so it can run once more for an unchanged object that arrives the other way [SRC:python/cocoindex/resources/file.py:L203].
- `get_object` raises `oci.exceptions.ServiceError` for a missing object, because it fetches the metadata at once [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L610]. `exists()` returns `False` on a 404 and raises on any other status; the answer is cached on that `OCIFile` [SRC:python/cocoindex/connectors/oci_object_storage/_source.py:L219].

## Google Drive — `cocoindex.connectors.google_drive`

Source only: the package `cocoindex.connectors.google_drive` [SRC:python/cocoindex/connectors/google_drive/__init__.py:L1]. `pip install "cocoindex[google_drive]"` [SRC:pyproject.toml:L90]. There is no client to provide and no `ContextKey` to fill. The source takes the path of a service account's JSON key, or a signed-in `UserAccount` (experimental), and builds its own Drive client [SRC:python/cocoindex/connectors/google_drive/_source.py:L216].

```python
import pathlib
import cocoindex as coco
from cocoindex.connectors import google_drive, localfs

@coco.fn(memo=True)
async def process_file(file: google_drive.DriveFile, out: localfs.DirTarget) -> None:
    out.declare_file(f"{file.info.file_id}.md", await file.read_text())

@coco.fn
async def app_main() -> None:
    out = await localfs.mount_dir_target(pathlib.Path("./out"))
    source = google_drive.GoogleDriveSource(
        service_account_credential_path="./service_account.json",
        root_folder_ids=["1AbCdEfGh"],
        mime_types=["application/vnd.google-apps.document", "text/markdown"],
    )
    await coco.mount_each(process_file, source.items(), out)
```

To read a personal Drive, pass `user_account=google_drive.UserAccount()` instead of the key path, after one sign-in.

### List files

`GoogleDriveSource` [AST:python/cocoindex/connectors/google_drive/_source.py:L317]

```python
class GoogleDriveSource:
    def __init__(
        self,
        *,
        root_folder_ids: Sequence[str],
        service_account_credential_path: str | None = None,
        user_account: UserAccount | None = None,
        mime_types: Sequence[str] | None = None,
    ) -> None
    async def files(self) -> AsyncIterator[DriveFile]
    async def items(self) -> AsyncIterator[tuple[str, DriveFile]]
```

`list_files` [AST:python/cocoindex/connectors/google_drive/_source.py:L286]: the same listing as a synchronous, blocking iterator. `GoogleDriveSource.files()` runs it in a thread [SRC:python/cocoindex/connectors/google_drive/_source.py:L344].

```python
def list_files(spec: GoogleDriveSourceSpec) -> Iterator[DriveFile]
```

`GoogleDriveSourceSpec` [AST:python/cocoindex/connectors/google_drive/_source.py:L184]: the argument of `list_files`. The first field has no default: pass `None` there when you use `user_account` [SRC:python/cocoindex/connectors/google_drive/_source.py:L191].

```python
@dataclass
class GoogleDriveSourceSpec:
    service_account_credential_path: str | None
    root_folder_ids: Sequence[str]
    mime_types: Sequence[str] | None = None
    user_account: UserAccount | None = None
```

### File types

`DriveFile` [AST:python/cocoindex/connectors/google_drive/_source.py:L113]

```python
class DriveFile(file.FileLike[str]):
    def __init__(self, service: Any, info: DriveFileInfo) -> None
    @property
    def info(self) -> DriveFileInfo
```

It inherits `await file.read()`, `await file.read_text(encoding=None, errors="replace")`, `await file.size()`, `await file.content_fingerprint()` and the property `file_path` from `cocoindex.resources.file.FileLike` [SRC:python/cocoindex/resources/file.py:L143].

`DriveFileInfo` [AST:python/cocoindex/connectors/google_drive/_source.py:L103]: what the listing said about the file.

```python
@dataclass
class DriveFileInfo:
    file_id: str
    name: str
    mime_type: str
    size: int
    modified_time: datetime
    path: str | None = None
    md5_checksum: str | None = None
```

### Personal account (experimental)

`UserAccount` [AST:python/cocoindex/connectors/google_drive/_oauth.py:L863]: a Google account signed in with the `drive.readonly` scope and kept in a token file. Its members come from the internal `UserAccountBase`:

```python
class UserAccount(UserAccountBase):
    def __init__(self, token_path: str | os.PathLike[str] | None = None) -> None
    @property
    def token_path(self) -> Path
    def sign_in(self, client_secrets_path: str | os.PathLike[str] | None = None) -> str
    def sign_out(self) -> bool
    @property
    def email(self) -> str
    def is_signed_in(self) -> bool
```

`SignInError` [AST:python/cocoindex/connectors/google_drive/_oauth.py:L88] and `SignInRequiredError` [AST:python/cocoindex/connectors/google_drive/_oauth.py:L92]:

```python
class SignInError(Exception)            # a sign-in, sign-out or token refresh failed
class SignInRequiredError(SignInError)  # a run has no usable sign-in: sign in again
```

Sign in once, outside any run: `cocoindex auth sign-in google-drive client_secret.json` in a shell [SRC:python/cocoindex/cli.py:L1463], or `google_drive.UserAccount().sign_in("client_secret.json")` in Python [SRC:python/cocoindex/connectors/google_drive/_oauth.py:L797].

### What the calls do

- Exactly one of `service_account_credential_path` and `user_account` is required; none or both raises `ValueError` [SRC:python/cocoindex/connectors/google_drive/_source.py:L201].
- `root_folder_ids` are walked with all their subfolders [SRC:python/cocoindex/connectors/google_drive/_source.py:L307]. A file reached twice is listed once, with the first path found [SRC:python/cocoindex/connectors/google_drive/_source.py:L311].
- `items()` keys a file by its Drive ID, because names are not unique [SRC:python/cocoindex/connectors/google_drive/_source.py:L353]. `file.file_path.path` is the folder path below the root folder [SRC:python/cocoindex/connectors/google_drive/_source.py:L305].
- `mime_types` compares exact MIME types. A Google Doc is `application/vnd.google-apps.document` there, not the type it is exported as [SRC:python/cocoindex/connectors/google_drive/_source.py:L309].
- Google's own formats are exported when read: Docs as Markdown [SRC:python/cocoindex/connectors/google_drive/_source.py:L96], Sheets as CSV [SRC:python/cocoindex/connectors/google_drive/_source.py:L97], Slides as plain text [SRC:python/cocoindex/connectors/google_drive/_source.py:L98]. Every other file is downloaded as it is.
- A partial read such as `file.read(100)` raises `ValueError`, unless the whole file was read before [SRC:python/cocoindex/connectors/google_drive/_source.py:L163].
- The MD5 checksum is the content fingerprint. Docs, Sheets and Slides have none, so their exported text is hashed [SRC:python/cocoindex/connectors/google_drive/_source.py:L242].
- There is no live mode: `items()` is a plain async generator [SRC:python/cocoindex/connectors/google_drive/_source.py:L347]. A Drive request that fails with a server or rate-limit error is retried up to five times [SRC:python/cocoindex/connectors/google_drive/_source.py:L89].
- `sign_in()` needs the JSON of a Desktop app OAuth client. Without an argument it uses the client built into the release, and raises `SignInError` when the build has none [SRC:python/cocoindex/connectors/google_drive/_oauth.py:L208]. It waits up to 300 seconds for the person at the browser [SRC:python/cocoindex/connectors/google_drive/_oauth.py:L70].
- The token file is `cocoindex/google_drive_token.json` under `$XDG_CONFIG_HOME` or `~/.config`, and under `%APPDATA%` on Windows [SRC:python/cocoindex/connectors/google_drive/_oauth.py:L143]. On Linux and macOS a file that other users can access is refused with `SignInError` [SRC:python/cocoindex/connectors/google_drive/_oauth.py:L244].
- Without a stored sign-in, listing with a `UserAccount` raises `SignInRequiredError` [SRC:python/cocoindex/connectors/google_drive/_oauth.py:L851]. `is_signed_in()` reads only the token file, so a sign-in that Google has revoked still counts [SRC:python/cocoindex/connectors/google_drive/_oauth.py:L840]. `sign_out()` revokes the sign-in at Google and deletes the token file, even when Google cannot be reached [SRC:python/cocoindex/connectors/google_drive/_oauth.py:L831].

**Internal names**: no `__all__` lists these.

`from cocoindex.connectors.google_drive._source import DriveFilePath`

- `class DriveFilePath(file.FilePath[str])`, built as `DriveFilePath(path: str | PurePath, *, file_id: str)`: the type of `DriveFile.file_path`; `resolve()` returns the Drive file ID [AST:python/cocoindex/connectors/google_drive/_source.py:L37].

`from cocoindex.connectors.google_drive._oauth import Grant, UserAccountBase, default_token_path, has_browser, run_sign_in`

- `Grant`: a frozen dataclass with the scope a sign-in asks for and the name of its token file [AST:python/cocoindex/connectors/google_drive/_oauth.py:L107].
- `UserAccountBase`: the base class of this `UserAccount` and of the one in `google_docs` [AST:python/cocoindex/connectors/google_drive/_oauth.py:L773].
- `default_token_path(grant: Grant = DRIVE_READONLY_GRANT) -> Path`: where the token file is when no path is given [AST:python/cocoindex/connectors/google_drive/_oauth.py:L136].
- `has_browser(environ: Mapping[str, str] | None = None, platform: str = sys.platform) -> bool`: whether the sign-in can open a browser here, or prints a link instead [AST:python/cocoindex/connectors/google_drive/_oauth.py:L441].
- `run_sign_in`: the sign-in flow behind `UserAccount.sign_in()` [AST:python/cocoindex/connectors/google_drive/_oauth.py:L700].

## Google Docs — `cocoindex.connectors.google_docs`

Target only, experimental: it keeps a Google Doc in step with declared Markdown, and reads back what people changed in it. `pip install "cocoindex[google_docs]"` [SRC:pyproject.toml:L97]. There is no client object. The pipeline puts a signed-in `google_docs.UserAccount` in the `ContextKey`, and the calls take the key itself, not the account.

```python
from typing import AsyncIterator
import cocoindex as coco
from cocoindex.connectors import google_docs

GDOCS = coco.ContextKey[google_docs.UserAccount]("gdocs")

@coco.lifespan
async def coco_lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    builder.provide(GDOCS, google_docs.UserAccount())
    yield

@coco.fn
async def app_main() -> None:
    report = await write_report()  # your function; returns Markdown
    last = coco.use_state("brief", initial_value=None)  # what the doc was last declared with
    if last.value is not None:
        doc = await google_docs.read_doc_edits(GDOCS, "Weekly brief", last_declared=last.value)
        if doc is not None and doc.edits:
            report = merge_edits(report, doc.edits)  # your function; your own policy
    google_docs.declare_doc(GDOCS, "Weekly brief", report)
    last.value = report

app = coco.App(coco.AppConfig(name="WeeklyBrief"), app_main)
```

### Sign in

`UserAccount` [AST:python/cocoindex/connectors/google_docs/_auth.py:L26]: a Google account signed in with the `drive.file` scope, which covers only the files CocoIndex creates. It is a different class from `google_drive.UserAccount`, with its own token file. Its members come from the internal `cocoindex.connectors.google_drive._oauth.UserAccountBase` [AST:python/cocoindex/connectors/google_drive/_oauth.py:L773].

```python
class UserAccount(_oauth.UserAccountBase):
    def __init__(self, token_path: str | os.PathLike[str] | None = None) -> None
    @property
    def token_path(self) -> Path
    def sign_in(self, client_secrets_path: str | os.PathLike[str] | None = None) -> str
    def sign_out(self) -> bool
    @property
    def email(self) -> str
    def is_signed_in(self) -> bool
```

Sign in once, outside any run: `cocoindex auth sign-in google-docs client_secret.json` in a shell [SRC:python/cocoindex/cli.py:L1502], or `google_docs.UserAccount().sign_in("client_secret.json")` in Python.

The package also exports `SignInError` [SRC:python/cocoindex/connectors/google_docs/__init__.py:L9] and its subclass `SignInRequiredError` [SRC:python/cocoindex/connectors/google_docs/__init__.py:L11]. They are the classes of `cocoindex.connectors.google_drive`.

### Declare a doc

`declare_doc` [AST:python/cocoindex/connectors/google_docs/_target.py:L457]

```python
@coco.fn
def declare_doc(account: ContextKey[UserAccount], name: str, content: str) -> None
```

### Read back what people changed

`read_doc_edits` [AST:python/cocoindex/connectors/google_docs/_reader.py:L203]

```python
@coco.fn
async def read_doc_edits(account: ContextKey[UserAccount], name: str, *, last_declared: str) -> DocEdits | None
```

`DocEdits` [AST:python/cocoindex/connectors/google_docs/_reader.py:L72]: `content` is `last_declared` with the edits applied. Declare it to take the edits in.

```python
@dataclass(frozen=True)
class DocEdits:
    url: str
    edits: tuple[BlockEdit, ...]
    content: str
```

`BlockEdit` [AST:python/cocoindex/connectors/google_docs/_reader.py:L51]: one changed block. `heading_path` is `()` for the text before the first heading, and `current` is `None` when people deleted the block.

```python
@dataclass(frozen=True)
class BlockEdit:
    heading_path: tuple[str, ...]
    declared: str
    current: str | None
```

### What the calls do

- The context key's name and `name` together identify the doc [SRC:python/cocoindex/connectors/google_docs/_target.py:L106]. People may rename or move the doc [SRC:python/cocoindex/connectors/google_docs/_target.py:L470]. If you change `name` or the key's name, the old doc goes to the trash and a new one is created [SRC:python/cocoindex/connectors/google_docs/_target.py:L361]. After you rename the key, keep providing the old key too until one update has succeeded: the old doc's account is looked up under the old name, and a missing key raises `KeyError` [SRC:python/cocoindex/connectors/google_docs/_target.py:L443].
- `declare_doc` raises `ValueError` for an empty `name` [SRC:python/cocoindex/connectors/google_docs/_target.py:L475].
- When the declaration goes away, the doc is moved to the trash, not deleted [SRC:python/cocoindex/connectors/google_docs/_target.py:L295].
- When the content is the same as last time, the target makes no request to Google [SRC:python/cocoindex/connectors/google_docs/_target.py:L161]. So a doc that a person moved to the trash is created again only when the content changes [SRC:python/cocoindex/connectors/google_docs/_target.py:L370].
- Writes go block by block. A block is a heading and its paragraphs up to the next heading [SRC:python/cocoindex/connectors/google_docs/_markdown.py:L9].
- A block that a person edited keeps the person's text. The newer version is not written, and a warning names the block [SRC:python/cocoindex/connectors/google_docs/_target.py:L401].
- `content` is a subset of Markdown: headings, paragraphs, bullet lists, links, bold, italic, inline code and fenced code. A table, a quote or a numbered list is written as the text it is [SRC:python/cocoindex/connectors/google_docs/_markdown.py:L6].
- If people edit the doc during three write attempts in a row, the write raises `RuntimeError` [SRC:python/cocoindex/connectors/google_docs/_target.py:L389].
- The OAuth client's project needs both the Google Docs API and the Google Drive API. Without one of them a request raises `RuntimeError` [SRC:python/cocoindex/connectors/google_docs/_target.py:L197].
- The value under the key must be a `google_docs.UserAccount`; another type raises `TypeError` [SRC:python/cocoindex/_internal/context_keys.py:L266] when the doc is written [SRC:python/cocoindex/connectors/google_docs/_target.py:L443]. An account with no stored sign-in raises `SignInRequiredError` [SRC:python/cocoindex/connectors/google_drive/_oauth.py:L851].
- The token file is `cocoindex/google_docs_token.json` under the same config directory as the Google Drive one [SRC:python/cocoindex/connectors/google_docs/_auth.py:L12]. Signing out also ends a Google Drive sign-in made with the same OAuth client [SRC:python/cocoindex/connectors/google_docs/_auth.py:L33].
- `read_doc_edits` returns `None` when there is no such doc, or it is in the trash [SRC:python/cocoindex/connectors/google_docs/_reader.py:L137]. A pending suggestion is not an edit until someone accepts it [SRC:python/cocoindex/connectors/google_docs/_reader.py:L216].
- `last_declared` must be the Markdown of the run that last wrote the doc. With other text, deleted blocks are not reported, and a warning says so [SRC:python/cocoindex/connectors/google_docs/_reader.py:L150].
- The read is a data dependency: a memoized caller runs again after a person's edit, not after the target's own writes [SRC:python/cocoindex/connectors/google_docs/_reader.py:L220].

**Internal names**: no `__all__` lists these.

`from cocoindex.connectors.google_docs._reader import read_back`

- `read_back(state: _docs.DocState, last_declared: str, url: str, *, deletions: bool) -> DocEdits`: compares a doc already read with `last_declared` [AST:python/cocoindex/connectors/google_docs/_reader.py:L101].

`from cocoindex.connectors.google_docs._target import Found, Stamp, declared_fingerprint, doc_url, short, tag_of`

- `doc_url(doc_id: str) -> str`: the edit link of a doc [AST:python/cocoindex/connectors/google_docs/_target.py:L82].
- `tag_of(account_key: str, name: str) -> str`: the id the target stores on the doc to find it again [AST:python/cocoindex/connectors/google_docs/_target.py:L97].
- `short(revision_id: str) -> str`: a shortened digest of a revision id [AST:python/cocoindex/connectors/google_docs/_target.py:L110].
- `declared_fingerprint(content: str) -> str`: the fingerprint of declared content that is stored on the doc [AST:python/cocoindex/connectors/google_docs/_target.py:L134].
- `Stamp`: a `NamedTuple` (`base`, `after`, `observed`) that records the target's last write [AST:python/cocoindex/connectors/google_docs/_target.py:L219].
- `Found`: a `NamedTuple` (`doc_id`, `stamp`, `declared`) for a doc found by its tag [AST:python/cocoindex/connectors/google_docs/_target.py:L235].
