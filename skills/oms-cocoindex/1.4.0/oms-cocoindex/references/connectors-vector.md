# Connectors: vector stores

Five target connectors that write vectors and their data: Qdrant, LanceDB, Turbopuffer, Valkey and zvec.
Each one takes a client from a `ContextKey`, mounts a container (collection, table, namespace or index), then declares the items it holds.

Contents: [Qdrant](#qdrant--cocoindexconnectorsqdrant) · [LanceDB](#lancedb--cocoindexconnectorslancedb) · [Turbopuffer](#turbopuffer--cocoindexconnectorsturbopuffer) · [Valkey](#valkey--cocoindexconnectorsvalkey) · [zvec](#zvec--cocoindexconnectorszvec). Which package to take, and what they share: [connectors.md](connectors.md).

## Qdrant — `cocoindex.connectors.qdrant`

Target only. Install with `pip install "cocoindex[qdrant]"`. [SRC:pyproject.toml:L82] The `ContextKey` holds a synchronous `qdrant_client.QdrantClient`; the connector runs its calls in a thread. [SRC:python/cocoindex/connectors/qdrant/_target.py:L29] [SRC:python/cocoindex/connectors/qdrant/_target.py:L279]

```python
import uuid
from typing import AsyncIterator
from qdrant_client import QdrantClient
import cocoindex as coco
from cocoindex.connectors import qdrant
from cocoindex.ops.sentence_transformers import SentenceTransformerEmbedder

QDRANT_DB = coco.ContextKey[QdrantClient]("qdrant_db")
EMBEDDER = coco.ContextKey[SentenceTransformerEmbedder]("embedder", detect_change=True)

@coco.lifespan
async def coco_lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    builder.provide(QDRANT_DB, qdrant.create_client("http://localhost:6334"))
    builder.provide(EMBEDDER, SentenceTransformerEmbedder("sentence-transformers/all-MiniLM-L6-v2"))
    yield

@coco.fn(memo=True)
async def index_doc(name: str, text: str, target: qdrant.CollectionTarget) -> None:
    vec = await coco.use_context(EMBEDDER).embed(text)
    point_id = str(uuid.uuid5(uuid.NAMESPACE_URL, f"doc/{name}"))
    target.declare_point(qdrant.PointStruct(id=point_id, vector={"embedding": vec.tolist()}, payload={"text": text}))

@coco.fn
async def app_main(docs: dict[str, str]) -> None:
    schema = await qdrant.CollectionSchema.create(vectors={"embedding": qdrant.QdrantVectorDef(schema=EMBEDDER)})
    target = await qdrant.mount_collection_target(QDRANT_DB, "docs", schema)
    for name, text in docs.items():
        await coco.mount(coco.component_subpath("doc", name), index_doc, name, text, target)
```

### Connect

**`create_client`** [AST:python/cocoindex/connectors/qdrant/_target.py:L355]

```python
def create_client(url: str, *, prefer_grpc: bool = True, **kwargs: Any) -> QdrantClient
```

`**kwargs` go to the `QdrantClient` constructor. [SRC:python/cocoindex/connectors/qdrant/_target.py:L366]

### Schema

**`QdrantVectorDef`**, a dense vector or a multivector [AST:python/cocoindex/connectors/qdrant/_target.py:L53]

```python
class QdrantVectorDef(NamedTuple):
    schema: (
        res_schema.VectorSchemaProvider | res_schema.MultiVectorSchemaProvider
        | coco.ContextKey[res_schema.VectorSchemaProvider | res_schema.MultiVectorSchemaProvider]
    )
    distance: Literal["cosine", "dot", "euclid"] = "cosine"
    multivector_comparator: Literal["max_sim"] = "max_sim"
```

`res_schema` is `cocoindex.resources.schema`. An embedder is a `VectorSchemaProvider`; so is `VectorSchema(dtype=np.dtype(np.float32), size=384)`. `MultiVectorSchema(vector_schema=VectorSchema(dtype=np.dtype(np.float32), size=128))` is a `MultiVectorSchemaProvider`. [AST:python/cocoindex/ops/sentence_transformers.py:L53] [AST:python/cocoindex/resources/schema.py:L23] [AST:python/cocoindex/resources/schema.py:L49]

**`QdrantSparseVectorDef`**, a sparse vector [AST:python/cocoindex/connectors/qdrant/_target.py:L74]

```python
class QdrantSparseVectorDef(NamedTuple):
    modifier: Literal["idf"] | None = None
```

**`CollectionSchema`** [AST:python/cocoindex/connectors/qdrant/_target.py:L139]

```python
@classmethod
async def create(
    cls,
    vectors: QdrantVectorDef | dict[str, QdrantVectorDef | QdrantSparseVectorDef] | None = None,
) -> "CollectionSchema"

def __init__(self, vectors: _ResolvedQdrantVectorDef | _ResolvedQdrantNamedVectorsDef) -> None

@property
def vectors(self) -> _ResolvedQdrantVectorDef | _ResolvedQdrantNamedVectorsDef
```

Use `create()`: one `QdrantVectorDef` makes an unnamed vector, a `dict` makes named vectors. [SRC:python/cocoindex/connectors/qdrant/_target.py:L181] The constructor takes resolved definitions and checks nothing. [SRC:python/cocoindex/connectors/qdrant/_target.py:L178] The resolved types are private structs: `_ResolvedQdrantVectorDef` holds a `VectorSchema` or `MultiVectorSchema`, the distance and the comparator; `_ResolvedQdrantNamedVectorsDef` holds a dict of name to resolved dense or sparse definition. [SRC:python/cocoindex/connectors/qdrant/_target.py:L85] [SRC:python/cocoindex/connectors/qdrant/_target.py:L103]

### Mount, declare, target factory

- **`mount_collection_target`** creates the collection, then returns a target ready for points. [AST:python/cocoindex/connectors/qdrant/_target.py:L634]
- **`declare_collection_target`** declares it in the current component and returns a pending target; `declare_point` is typed for a resolved one. [AST:python/cocoindex/connectors/qdrant/_target.py:L610] [SRC:python/cocoindex/connectors/qdrant/_target.py:L558]
- **`collection_target`** returns the bare `TargetState` for `coco.mount_target()`. `_PointHandler` is the private handler that writes the points. [AST:python/cocoindex/connectors/qdrant/_target.py:L583]
- `target.ManagedBy` is `cocoindex.connectorkits.target.ManagedBy`, a `StrEnum` with `SYSTEM` and `USER`. [SRC:python/cocoindex/connectorkits/target.py:L10]

```python
async def mount_collection_target(
    db: ContextKey[QdrantClient], collection_name: str, schema: CollectionSchema,
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> "CollectionTarget[coco.ResolvedS]"

def declare_collection_target(
    db: ContextKey[QdrantClient], collection_name: str, schema: CollectionSchema,
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> "CollectionTarget[coco.PendingS]"

def collection_target(
    db: ContextKey[QdrantClient], collection_name: str, schema: CollectionSchema,
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> "coco.TargetState[_PointHandler]"
```

### Write points

**`CollectionTarget`** [AST:python/cocoindex/connectors/qdrant/_target.py:L522]

```python
def declare_point(self: "CollectionTarget[coco.ResolvedS]", point: qdrant_models.PointStruct) -> None
```

**`PointStruct`** is qdrant-client's own model, re-exported. Pass `id`, `vector` and `payload`. With named vectors, `vector` is a dict of name to vector. [SRC:python/cocoindex/connectors/qdrant/_target.py:L45] [SRC:python/cocoindex/connectors/qdrant/_target.py:L538]

```python
PointStruct = qdrant_models.PointStruct
```

### Behaviour

- A point ID is an integer from 0 to `2**63 - 1` or a UUID (a `uuid.UUID` or any UUID text). Any other value makes `declare_point` raise: `OverflowError` for an integer from `2**63` to `2**64 - 1`, which Qdrant would take but CocoIndex cannot keep as a key, else `ValueError`. For a string key, derive one with `uuid.uuid5`. [SRC:python/cocoindex/connectors/qdrant/_target.py:L775] [SRC:python/cocoindex/connectors/qdrant/_target.py:L787] [SRC:python/cocoindex/connectors/qdrant/_target.py:L745] [SRC:rust/py/src/stable_path.rs:L54]
- All text forms of one UUID name the same point. Declaring two of them in one run fails as a duplicate declaration. [SRC:python/cocoindex/connectors/qdrant/_target.py:L568]
- A sparse vector is always named: `create()` raises `ValueError` for a `QdrantSparseVectorDef` outside a dict. Dense and sparse names share one dict. [SRC:python/cocoindex/connectors/qdrant/_target.py:L202] [SRC:python/cocoindex/connectors/qdrant/_target.py:L193]
- `create()` also raises `ValueError` for no vectors, an empty dict or an empty vector name. [SRC:python/cocoindex/connectors/qdrant/_target.py:L222] [SRC:python/cocoindex/connectors/qdrant/_target.py:L208] [SRC:python/cocoindex/connectors/qdrant/_target.py:L738]
- A `ContextKey` in `QdrantVectorDef.schema` is read with `coco.use_context`, so call `create()` inside a running component. [SRC:python/cocoindex/resources/schema.py:L36] [SRC:python/cocoindex/_internal/component_ctx.py:L407]
- Any change to the vector definitions deletes the collection and creates it again, which destroys all points. A collection no longer declared is deleted. [SRC:python/cocoindex/connectors/qdrant/_target.py:L405] [SRC:python/cocoindex/connectors/qdrant/_target.py:L502] [SRC:python/cocoindex/connectors/qdrant/_target.py:L402]
- On the first run the connector calls `create_collection` without checking whether the collection exists. [SRC:python/cocoindex/connectorkits/statediff.py:L182] [SRC:python/cocoindex/connectors/qdrant/_target.py:L421] [SRC:python/cocoindex/connectors/qdrant/_target.py:L460]
- For a collection made elsewhere, pass `managed_by=target.ManagedBy.USER`: the connector then neither creates nor drops it, and writes points only. [SRC:python/cocoindex/connectorkits/statediff.py:L126] [SRC:python/cocoindex/connectorkits/statediff.py:L132]
- A point is written again only when its vector or payload changes. [SRC:python/cocoindex/connectors/qdrant/_target.py:L313]

## LanceDB — `cocoindex.connectors.lancedb`

Target only. Install with `pip install "cocoindex[lancedb]"`, which brings `lancedb` and `pyarrow`. [SRC:pyproject.toml:L80] The `ContextKey` holds an async LanceDB connection, opened with `connect_async()`. [AST:python/cocoindex/connectors/lancedb/_target.py:L1575]

```python
from dataclasses import dataclass
from typing import Annotated, AsyncIterator
from numpy.typing import NDArray
import cocoindex as coco
from cocoindex.connectors import lancedb
from cocoindex.ops.sentence_transformers import SentenceTransformerEmbedder

LANCE_DB = coco.ContextKey[lancedb.LanceAsyncConnection]("lance_db")
EMBEDDER = coco.ContextKey[SentenceTransformerEmbedder]("embedder", detect_change=True)

@dataclass
class DocRow:
    name: str
    text: str
    embedding: Annotated[NDArray, EMBEDDER]

@coco.lifespan
async def coco_lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    builder.provide(LANCE_DB, await lancedb.connect_async("./lancedb_data"))
    builder.provide(EMBEDDER, SentenceTransformerEmbedder("sentence-transformers/all-MiniLM-L6-v2"))
    yield

@coco.fn
async def app_main(docs: dict[str, str]) -> None:
    schema = await lancedb.TableSchema.from_class(DocRow, primary_key=["name"])
    table = await lancedb.mount_table_target(LANCE_DB, "docs", schema)
    table.declare_fts_index(column="text")
    for name, text in docs.items():
        table.declare_row(row=DocRow(name, text, await coco.use_context(EMBEDDER).embed(text)))
```

### Connect

- **`connect_async`** opens the connection a pipeline needs. `uri` is a local path or a cloud URI such as `s3://bucket/path`; `**options` go to `lancedb.connect_async()`. [AST:python/cocoindex/connectors/lancedb/_target.py:L1575] [SRC:python/cocoindex/connectors/lancedb/_target.py:L1582]
- **`connect`** opens a synchronous `lancedb.DBConnection`. The targets need the async one: any other type in the `ContextKey` raises `TypeError`. [AST:python/cocoindex/connectors/lancedb/_target.py:L1596] [SRC:python/cocoindex/connectors/lancedb/_target.py:L1100] [SRC:python/cocoindex/_internal/context_keys.py:L265]
- **`LanceAsyncConnection`** is LanceDB's own type: `from lancedb.db import AsyncConnection as LanceAsyncConnection`. [SRC:python/cocoindex/connectors/lancedb/_target.py:L40]

```python
async def connect_async(uri: str, **options: Any) -> LanceAsyncConnection
def connect(uri: str, **options: Any) -> lancedb.DBConnection
```

### Schema

**`TableSchema`** here is `cocoindex.connectors.lancedb.TableSchema`. [AST:python/cocoindex/connectors/lancedb/_target.py:L223]

```python
@classmethod
async def from_class(
    cls, record_type: type[RowT], primary_key: list[str],
    *, column_specs: dict[str, LanceType | res_schema.VectorSchemaProvider] | None = None,
) -> "TableSchema[RowT]"

def __init__(
    self, columns: dict[str, ColumnDef], primary_key: list[str],
    *, row_type: type[RowT] | None = None,
) -> None
```

`RowT` is the row type; it defaults to `dict[str, Any]`. [SRC:python/cocoindex/connectors/lancedb/_target.py:L219] `res_schema` is `cocoindex.resources.schema`. `from_class` takes a dataclass, NamedTuple or Pydantic model and raises `TypeError` for anything else. [SRC:python/cocoindex/connectors/lancedb/_target.py:L281]

- **`ColumnDef`** describes one column for the `TableSchema` constructor. `type` is a PyArrow type. [AST:python/cocoindex/connectors/lancedb/_target.py:L208]
- **`LanceType`** overrides a column's type, in `Annotated[int, LanceType(pa.int32())]` or in `column_specs`. [AST:python/cocoindex/connectors/lancedb/_target.py:L83]
- **`ValueEncoder`** converts a value before it is sent. It is not called for `None`. [SRC:python/cocoindex/connectors/lancedb/_target.py:L80] [SRC:python/cocoindex/connectors/lancedb/_target.py:L1389]

```python
ValueEncoder = Callable[[Any], Any]

class ColumnDef(NamedTuple):
    type: pa.DataType
    nullable: bool = True
    encoder: ValueEncoder | None = None

class LanceType(NamedTuple):
    pa_type: pa.DataType
    encoder: ValueEncoder | None = None
```

### Mount, declare, target factory

- **`mount_table_target`** creates or updates the table, then returns a target ready for rows. [AST:python/cocoindex/connectors/lancedb/_target.py:L1543]
- **`declare_table_target`** declares it in the current component and returns a pending target; `declare_row` is typed for a resolved one. [AST:python/cocoindex/connectors/lancedb/_target.py:L1512] [SRC:python/cocoindex/connectors/lancedb/_target.py:L1364]
- **`table_target`** returns the bare `TargetState` for `coco.mount_target()`. `_RowHandler` is the private handler that writes the rows. [AST:python/cocoindex/connectors/lancedb/_target.py:L1482]
- `target.ManagedBy` is `cocoindex.connectorkits.target.ManagedBy`, a `StrEnum` with `SYSTEM` and `USER`. [SRC:python/cocoindex/connectorkits/target.py:L10]

```python
async def mount_table_target(
    db: ContextKey[LanceAsyncConnection], table_name: str, table_schema: TableSchema[RowT],
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> TableTarget[RowT]

def declare_table_target(
    db: ContextKey[LanceAsyncConnection], table_name: str, table_schema: TableSchema[RowT],
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> TableTarget[RowT, coco.PendingS]

def table_target(
    db: ContextKey[LanceAsyncConnection], table_name: str, table_schema: TableSchema[RowT],
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> coco.TargetState[_RowHandler]
```

### Write rows and declare indexes

**`TableTarget`** [AST:python/cocoindex/connectors/lancedb/_target.py:L1341]

```python
def declare_row(self: "TableTarget[RowT]", *, row: RowT) -> None

def declare_vector_index(
    self: "TableTarget[RowT]", *, name: str | None = None, column: str,
    metric: Literal["cosine", "l2", "dot"] = "cosine",
    index_type: Literal["ivf_pq", "hnsw_pq"] = "ivf_pq",
    num_partitions: int | None = None, num_sub_vectors: int | None = None, num_bits: int | None = None,
    m: int | None = None, ef_construction: int | None = None,
) -> None

def declare_fts_index(
    self: "TableTarget[RowT]", *, name: str | None = None, column: str,
    language: str = "English", with_position: bool = True,
) -> None
```

`row` may be a dict, dataclass, NamedTuple or Pydantic model. A column missing from a dict row is written as null. [SRC:python/cocoindex/connectors/lancedb/_target.py:L1364] [SRC:python/cocoindex/connectors/lancedb/_target.py:L1369] [SRC:python/cocoindex/connectors/lancedb/_target.py:L1385] Both index calls take any column of the schema. [SRC:python/cocoindex/connectors/lancedb/_target.py:L1394] [SRC:python/cocoindex/connectors/lancedb/_target.py:L1443]

### Behaviour

- Type mapping: `bool` becomes bool, `int` int64, `float` float64, `str` string, `bytes` binary. `np.int8` to `np.int64`, `np.uint8` to `np.uint64` and `np.float16` to `np.float64` keep their width. [SRC:python/cocoindex/connectors/lancedb/_target.py:L124] [SRC:python/cocoindex/connectors/lancedb/_target.py:L126] [SRC:python/cocoindex/connectors/lancedb/_target.py:L127] [SRC:python/cocoindex/connectors/lancedb/_target.py:L146] [SRC:python/cocoindex/connectors/lancedb/_target.py:L147] [SRC:python/cocoindex/connectors/lancedb/_target.py:L131]
- Every type outside that map (`list`, `dict`, `datetime`, `UUID`, nested [records](connectors.md#what-they-share)) is stored as a JSON string, so a `datetime` or `UUID` keeps its JSON quotes. Use `LanceType` for another type. [SRC:python/cocoindex/connectors/lancedb/_target.py:L205] [SRC:python/cocoindex/connectors/lancedb/_target.py:L110]
- Without `LanceType`, a vector column must be a NumPy `ndarray` with a vector schema, from `Annotated` or `column_specs`. Without the schema, or with the schema on another type such as `list[float]`, `from_class` raises `ValueError`. It is stored as float16 when the schema's dtype is float16, else as float32. [SRC:python/cocoindex/connectors/lancedb/_target.py:L179] [SRC:python/cocoindex/connectors/lancedb/_target.py:L195] [SRC:python/cocoindex/connectors/lancedb/_target.py:L187]
- A primary key column must map to string, binary, boolean, integer, float32, float64 or decimal, and its name can't contain a backtick. Otherwise `TableSchema` raises `ValueError`, as it does for a key that is not a column. [SRC:python/cocoindex/connectors/lancedb/_target.py:L411] [SRC:python/cocoindex/connectors/lancedb/_target.py:L405] [SRC:python/cocoindex/connectors/lancedb/_target.py:L255]
- On the first run, a table that already has this name is dropped and created empty. Use `managed_by=target.ManagedBy.USER` to write into a table made elsewhere. [SRC:python/cocoindex/connectors/lancedb/_target.py:L1136] [SRC:python/cocoindex/connectors/lancedb/_target.py:L1182] [SRC:python/cocoindex/connectors/lancedb/_target.py:L1527]
- A new non-key column is added in place: it is nullable, and old rows get null. [SRC:python/cocoindex/connectors/lancedb/_target.py:L1250] A removed column, a changed type or nullability, or a new primary key drops the table and creates it again, which destroys all rows. A table no longer declared is dropped. [SRC:python/cocoindex/connectors/lancedb/_target.py:L1318] [SRC:python/cocoindex/connectors/lancedb/_target.py:L1307] [SRC:python/cocoindex/connectors/lancedb/_target.py:L1123]
- An index `name` defaults to the column name; an unknown `column` raises `ValueError`. A changed definition replaces the index, and a definition no longer declared drops it. [SRC:python/cocoindex/connectors/lancedb/_target.py:L1424] [SRC:python/cocoindex/connectors/lancedb/_target.py:L1426] [SRC:python/cocoindex/connectors/lancedb/_target.py:L870] [SRC:python/cocoindex/connectors/lancedb/_target.py:L838] `ivf_pq` ignores `m` and `ef_construction`, and `hnsw_pq` ignores `num_partitions`. [SRC:python/cocoindex/connectors/lancedb/_target.py:L1417] [SRC:python/cocoindex/connectors/lancedb/_target.py:L1420] [SRC:python/cocoindex/connectors/lancedb/_target.py:L1421]
- The connector calls `table.optimize()` itself after writes, when table statistics pass a threshold (200 small fragments, for example). A failure there is logged, not raised. [SRC:python/cocoindex/connectors/lancedb/_target.py:L612] [SRC:python/cocoindex/connectors/lancedb/_target.py:L634] [SRC:python/cocoindex/connectors/lancedb/_target.py:L620]

## Turbopuffer — `cocoindex.connectors.turbopuffer`

Target only. Install with `pip install "cocoindex[turbopuffer]"`. [SRC:pyproject.toml:L88] The `ContextKey` holds an `AsyncTurbopuffer` client, which is the `turbopuffer` package's own class. [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L31]

```python
import os
from typing import AsyncIterator
import cocoindex as coco
from cocoindex.connectors import turbopuffer
from cocoindex.ops.sentence_transformers import SentenceTransformerEmbedder

TPUF = coco.ContextKey[turbopuffer.AsyncTurbopuffer]("turbopuffer")
EMBEDDER = coco.ContextKey[SentenceTransformerEmbedder]("embedder", detect_change=True)

@coco.lifespan
async def coco_lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    client = turbopuffer.AsyncTurbopuffer(region="gcp-us-central1", api_key=os.environ["TURBOPUFFER_API_KEY"])
    builder.provide(TPUF, client)
    builder.provide(EMBEDDER, SentenceTransformerEmbedder("sentence-transformers/all-MiniLM-L6-v2"))
    yield

@coco.fn(memo=True)
async def index_doc(name: str, text: str, target: turbopuffer.NamespaceTarget) -> None:
    vec = await coco.use_context(EMBEDDER).embed(text)
    target.declare_row(turbopuffer.Row(id=name, vector=vec, attributes={"text": text}))

@coco.fn
async def app_main(docs: dict[str, str]) -> None:
    schema = await turbopuffer.NamespaceSchema.create(turbopuffer.VectorDef(schema=EMBEDDER))
    target = await turbopuffer.mount_namespace_target(TPUF, "docs", schema)
    for name, text in docs.items():
        await coco.mount(coco.component_subpath("doc", name), index_doc, name, text, target)
```

### Connect

**`AsyncTurbopuffer`** is the driver's client, re-exported by `from turbopuffer import AsyncTurbopuffer, NotFoundError`. The connector has no connect function: build the client and provide it. `NotFoundError` is not in `__all__`. [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L31] [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L581]

### Schema

**`VectorDef`** here is `cocoindex.connectors.turbopuffer.VectorDef`. It has one field; the distance belongs to the namespace. [AST:python/cocoindex/connectors/turbopuffer/_target.py:L55]

```python
class VectorDef(NamedTuple):
    schema: res_schema.VectorSchemaProvider | coco.ContextKey[res_schema.VectorSchemaProvider]
```

`res_schema` is `cocoindex.resources.schema`. An embedder is a `VectorSchemaProvider`; so is `VectorSchema(dtype=np.dtype(np.float32), size=384)`. [AST:python/cocoindex/ops/sentence_transformers.py:L53] [AST:python/cocoindex/resources/schema.py:L23]

**`DistanceMetric`** [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L52]

```python
DistanceMetric = Literal["cosine_distance", "euclidean_squared"]
```

**`NamespaceSchema`** [AST:python/cocoindex/connectors/turbopuffer/_target.py:L101]

```python
@classmethod
async def create(
    cls, vectors: VectorDef | dict[str, VectorDef], *, distance: DistanceMetric = "cosine_distance",
) -> "NamespaceSchema"

def __init__(self, vectors: _ResolvedVectorDef | _ResolvedNamedVectorsDef, distance: DistanceMetric) -> None

@property
def vectors(self) -> _ResolvedVectorDef | _ResolvedNamedVectorsDef

@property
def distance(self) -> DistanceMetric
```

Use `create()`. [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L128] The constructor takes resolved definitions, which are private structs: `_ResolvedVectorDef` holds one `VectorSchema`, and `_ResolvedNamedVectorsDef` holds a dict of name to `_ResolvedVectorDef`. [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L70] [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L76]

### Mount, declare, target factory

- **`mount_namespace_target`** returns a target ready for rows. [AST:python/cocoindex/connectors/turbopuffer/_target.py:L564]
- **`declare_namespace_target`** declares it in the current component and returns a pending target; `declare_row` is typed for a resolved one. [AST:python/cocoindex/connectors/turbopuffer/_target.py:L543] [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L506]
- **`namespace_target`** returns the bare `TargetState` for `coco.mount_target()`. `_RowHandler` is the private handler that writes the rows. [AST:python/cocoindex/connectors/turbopuffer/_target.py:L520]
- `target.ManagedBy` is `cocoindex.connectorkits.target.ManagedBy`, a `StrEnum` with `SYSTEM` and `USER`. [SRC:python/cocoindex/connectorkits/target.py:L10]

```python
async def mount_namespace_target(
    db: ContextKey[AsyncTurbopuffer], namespace_name: str, schema: NamespaceSchema,
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> "NamespaceTarget[coco.ResolvedS]"

def declare_namespace_target(
    db: ContextKey[AsyncTurbopuffer], namespace_name: str, schema: NamespaceSchema,
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> "NamespaceTarget[coco.PendingS]"

def namespace_target(
    db: ContextKey[AsyncTurbopuffer], namespace_name: str, schema: NamespaceSchema,
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> "coco.TargetState[_RowHandler]"
```

### Write rows

**`NamespaceTarget`** [AST:python/cocoindex/connectors/turbopuffer/_target.py:L479]

```python
def declare_row(self: "NamespaceTarget[coco.ResolvedS]", row: Row) -> None
```

**`Row`** is a dataclass. `_RowId` is `str | int`. [AST:python/cocoindex/connectors/turbopuffer/_target.py:L176] [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L47]

```python
@dataclass(slots=True)
class Row:
    id: _RowId
    vector: Sequence[float] | np.ndarray | dict[str, Sequence[float] | np.ndarray]
    attributes: dict[str, Any] | None = None
```

### Behaviour

- `vector` must match the schema: one sequence for a single `VectorDef`, a dict for named vectors. A mismatch or a missing vector name raises `ValueError`. [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L220] [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L206] [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L212]
- A single `VectorDef` is stored in the field `vector`. [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L93]
- An attribute named `id`, or named like a vector field, raises `ValueError`. [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L230]
- These row checks run when the row is reconciled, not inside `declare_row`. [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L334]
- `create()` raises `ValueError` for an empty dict, a vector named `id`, or a dtype other than float32 and float16. [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L148] [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L153] [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L244]
- A `ContextKey` in `VectorDef.schema` is read with `coco.use_context`, so call `create()` inside a running component. [SRC:python/cocoindex/resources/schema.py:L36] [SRC:python/cocoindex/_internal/component_ctx.py:L407]
- One distance metric applies to every vector field in the namespace. [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L105]
- There is no create call: Turbopuffer creates the namespace on the first write. Each write sends the distance metric and the vector types. [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L9] [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L307]
- A change to the vectors or the distance clears the namespace with `delete_all()`; so does removing the target. [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L411] [SRC:python/cocoindex/connectors/turbopuffer/_target.py:L414]
- With `managed_by=target.ManagedBy.USER` the connector never clears the namespace; it writes and deletes rows only. [SRC:python/cocoindex/connectorkits/statediff.py:L126] [SRC:python/cocoindex/connectorkits/statediff.py:L132]

## Valkey — `cocoindex.connectors.valkey`

Target only. Install with `pip install "cocoindex[valkey]"`, which brings `valkey-glide`. [SRC:pyproject.toml:L89] The server needs the valkey-search module. [SRC:docs/src/content/docs/connectors/valkey.mdx:L45] The `ContextKey` holds a `GlideClient`, which is valkey-glide's own async client. [SRC:python/cocoindex/connectors/valkey/_target.py:L31]

```python
from typing import AsyncIterator
import cocoindex as coco
from cocoindex.connectors import valkey
from cocoindex.ops.sentence_transformers import SentenceTransformerEmbedder

VALKEY_DB = coco.ContextKey[valkey.GlideClient]("valkey_db")
EMBEDDER = coco.ContextKey[SentenceTransformerEmbedder]("embedder", detect_change=True)

@coco.lifespan
async def coco_lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    client = await valkey.GlideClient.create(valkey.create_client_config("localhost", 6379))
    builder.provide(VALKEY_DB, client)
    builder.provide(EMBEDDER, SentenceTransformerEmbedder("sentence-transformers/all-MiniLM-L6-v2"))
    yield
    await client.close()

@coco.fn(memo=True)
async def index_doc(doc_id: str, text: str, index: valkey.IndexTarget) -> None:
    vec = await coco.use_context(EMBEDDER).embed(text)
    index.declare_document(valkey.Document(id=doc_id, vector=vec, payload={"text": text}))

@coco.fn
async def app_main(docs: dict[str, str]) -> None:
    fields = [valkey.FieldDef("text", "text")]
    schema = await valkey.IndexSchema.create(valkey.VectorDef(schema=EMBEDDER), fields)
    index = await valkey.mount_index_target(VALKEY_DB, "docs", schema)
    for doc_id, text in docs.items():
        await coco.mount(coco.component_subpath("doc", doc_id), index_doc, doc_id, text, index)
```

### Connect

**`create_client_config`** builds a configuration; it does not connect. Open the client with the driver's `await GlideClient.create(config)`. [AST:python/cocoindex/connectors/valkey/_target.py:L744] [SRC:docs/src/content/docs/connectors/valkey.mdx:L142]

```python
def create_client_config(
    host: str = "localhost", port: int = 6379, *, password: str | None = None, use_tls: bool = False,
    client_name: str | None = "cocoindex_vector_store", **kwargs: Any,
) -> "GlideClientConfiguration"
```

`**kwargs` go to `GlideClientConfiguration`; `client_info_tag` defaults to `"cocoindex"`. `client_name=None` sets no name. [SRC:python/cocoindex/connectors/valkey/_target.py:L787] [SRC:python/cocoindex/connectors/valkey/_target.py:L776] [SRC:python/cocoindex/connectors/valkey/_target.py:L784]

**`GlideClient`** [SRC:python/cocoindex/connectors/valkey/_target.py:L31] and **`GlideClientConfiguration`** [SRC:python/cocoindex/connectors/valkey/_target.py:L32] are valkey-glide's own types, imported from `glide` and re-exported.

### Schema

**`VectorDef`** here is `cocoindex.connectors.valkey.VectorDef`. [AST:python/cocoindex/connectors/valkey/_target.py:L66]

```python
class VectorDef(NamedTuple):
    schema: res_schema.VectorSchemaProvider | coco.ContextKey[res_schema.VectorSchemaProvider]
    distance: Literal["cosine", "l2", "ip"] = "cosine"
    algorithm: Literal["hnsw", "flat"] = "hnsw"
```

`res_schema` is `cocoindex.resources.schema`. An embedder is a `VectorSchemaProvider`; so is `VectorSchema(dtype=np.dtype(np.float32), size=384)`. [AST:python/cocoindex/ops/sentence_transformers.py:L53] [AST:python/cocoindex/resources/schema.py:L23]

**`FieldDef`** indexes one payload field: `text` for full-text search, `tag` for exact match, `numeric` for ranges. `name` must match the payload key. A payload field without a `FieldDef` is stored but not indexed. [AST:python/cocoindex/connectors/valkey/_target.py:L83] [SRC:python/cocoindex/connectors/valkey/_target.py:L90] [SRC:python/cocoindex/connectors/valkey/_target.py:L92] [SRC:python/cocoindex/connectors/valkey/_target.py:L93] [SRC:python/cocoindex/connectors/valkey/_target.py:L539]

```python
class FieldDef(NamedTuple):
    name: str
    type: Literal["text", "tag", "numeric"]
    sortable: bool = False
```

**`IndexSchema`** [AST:python/cocoindex/connectors/valkey/_target.py:L124]

```python
@classmethod
async def create(cls, vectors: VectorDef, fields: list[FieldDef] | None = None) -> "IndexSchema"

def __init__(self, vectors: _ResolvedVectorDef, fields: tuple[FieldDef, ...] = ()) -> None

@property
def vectors(self) -> _ResolvedVectorDef

@property
def fields(self) -> tuple[FieldDef, ...]
```

Use `create()`. [SRC:python/cocoindex/connectors/valkey/_target.py:L157] `_ResolvedVectorDef` is a private struct with the resolved `VectorSchema`, the distance and the algorithm. [SRC:python/cocoindex/connectors/valkey/_target.py:L102]

### Mount, declare, target factory

- **`mount_index_target`** creates the index, then returns a target ready for documents. [AST:python/cocoindex/connectors/valkey/_target.py:L718]
- **`declare_index_target`** declares it in the current component and returns a pending target; `declare_document` is typed for a resolved one. [AST:python/cocoindex/connectors/valkey/_target.py:L694] [SRC:python/cocoindex/connectors/valkey/_target.py:L653]
- **`index_target`** returns the bare `TargetState` for `coco.mount_target()`. `_DocumentHandler` is the private handler that writes the documents. [AST:python/cocoindex/connectors/valkey/_target.py:L667]
- `target.ManagedBy` is `cocoindex.connectorkits.target.ManagedBy`, a `StrEnum` with `SYSTEM` and `USER`. [SRC:python/cocoindex/connectorkits/target.py:L10]

```python
async def mount_index_target(
    db: ContextKey[GlideClient], index_name: str, schema: IndexSchema,
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> "IndexTarget[coco.ResolvedS]"

def declare_index_target(
    db: ContextKey[GlideClient], index_name: str, schema: IndexSchema,
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> "IndexTarget[coco.PendingS]"

def index_target(
    db: ContextKey[GlideClient], index_name: str, schema: IndexSchema,
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> "coco.TargetState[_DocumentHandler]"
```

### Write documents

**`IndexTarget`** [AST:python/cocoindex/connectors/valkey/_target.py:L628]

```python
def declare_document(self: "IndexTarget[coco.ResolvedS]", document: Document) -> None
```

**`Document`** is a dataclass. [AST:python/cocoindex/connectors/valkey/_target.py:L183]

```python
@dataclass(slots=True)
class Document:
    id: str
    vector: list[float] | np.ndarray
    payload: dict[str, str | int | float] | None = None
```

### Behaviour

- Index names and document ids may hold only letters, digits, `-` and `_`. Anything else raises `ValueError`, so a file path or a name with a dot is not a valid id. An id that is not a string raises `TypeError`. [SRC:python/cocoindex/connectors/valkey/_target.py:L257] [SRC:python/cocoindex/connectors/valkey/_target.py:L349] [SRC:python/cocoindex/connectors/valkey/_target.py:L688] [SRC:python/cocoindex/connectors/valkey/_target.py:L347]
- The name `vector` is reserved. A `FieldDef` or a payload key with that name raises `ValueError`. [SRC:python/cocoindex/connectors/valkey/_target.py:L152] [SRC:python/cocoindex/connectors/valkey/_target.py:L364]
- These document checks run when the document is reconciled, not inside `declare_document`. [SRC:python/cocoindex/connectors/valkey/_target.py:L661] [SRC:python/cocoindex/connectors/valkey/_target.py:L349]
- A document is the hash `<index_name>:<id>`. Its vector is stored as float32 and every payload value as `str(value)`. [SRC:python/cocoindex/connectors/valkey/_target.py:L287] [SRC:python/cocoindex/connectors/valkey/_target.py:L276] [SRC:python/cocoindex/connectors/valkey/_target.py:L384] An update replaces the whole hash, so old payload fields do not remain. [SRC:python/cocoindex/connectors/valkey/_target.py:L329]
- Any change to the vector definition or the fields, even one added `FieldDef`, drops the index and creates it again. All documents are destroyed. [SRC:python/cocoindex/connectors/valkey/_target.py:L584] [SRC:python/cocoindex/connectors/valkey/_target.py:L599]
- That drop, and the removal of the target, delete every key that starts with `<index_name>:`, including keys another program wrote. [SRC:python/cocoindex/connectors/valkey/_target.py:L445] [SRC:python/cocoindex/connectors/valkey/_target.py:L477]
- With `managed_by=target.ManagedBy.USER` the connector neither creates nor drops the index; it writes documents only. [SRC:python/cocoindex/connectorkits/statediff.py:L126] [SRC:python/cocoindex/connectorkits/statediff.py:L132]

## zvec — `cocoindex.connectors.zvec`

Target only. Install with `pip install "cocoindex[zvec]"`. [SRC:pyproject.toml:L87] zvec is an embedded, in-process vector database, so there is no server. The `ContextKey` holds a `ManagedConnection` on a base directory; each collection is a subdirectory. [SRC:python/cocoindex/connectors/zvec/_target.py:L4] [SRC:python/cocoindex/connectors/zvec/_target.py:L10]

```python
from dataclasses import dataclass
from typing import Annotated, Iterator
from numpy.typing import NDArray
import cocoindex as coco
from cocoindex.connectors import zvec
from cocoindex.ops.sentence_transformers import SentenceTransformerEmbedder

ZVEC_DB = coco.ContextKey[zvec.ManagedConnection]("zvec_db")
EMBEDDER = coco.ContextKey[SentenceTransformerEmbedder]("embedder", detect_change=True)

@dataclass
class DocRow:
    name: str
    text: Annotated[str, zvec.ZvecFtsType()]
    embedding: Annotated[NDArray, EMBEDDER, zvec.ZvecVectorDef(metric="cosine")]

@coco.lifespan
def coco_lifespan(builder: coco.EnvironmentBuilder) -> Iterator[None]:
    builder.provide_with(ZVEC_DB, zvec.managed_connection("./zvec_data"))
    builder.provide(EMBEDDER, SentenceTransformerEmbedder("sentence-transformers/all-MiniLM-L6-v2"))
    yield

@coco.fn
async def app_main(docs: dict[str, str]) -> None:
    schema = await zvec.CollectionSchema.from_class(DocRow, primary_key=["name"])
    target = await zvec.mount_collection_target(ZVEC_DB, "docs", schema)
    for name, text in docs.items():
        target.declare_row(row=DocRow(name, text, await coco.use_context(EMBEDDER).embed(text)))
```

### Connect

- **`managed_connection`** is a context manager for `builder.provide_with()`. It closes the open collections on exit. [AST:python/cocoindex/connectors/zvec/_target.py:L191]
- **`connect`** returns the connection itself and creates `base_path` if it is missing. Call `close()` when done. [AST:python/cocoindex/connectors/zvec/_target.py:L178]
- **`ManagedConnection`** caches one open handle per collection. [AST:python/cocoindex/connectors/zvec/_target.py:L113]

```python
@contextmanager
def managed_connection(base_path: str | Path, *, enable_mmap: bool = True) -> Iterator[ManagedConnection]
def connect(base_path: str | Path, *, enable_mmap: bool = True) -> ManagedConnection

@dataclass
class ManagedConnection:
    base_path: Path
    enable_mmap: bool = True
    def collection_path(self, name: str) -> Path
    def open_or_create(self, name: str, schema: Any) -> Any
    def open_existing(self, name: str) -> Any
    def destroy(self, name: str) -> None
    def close(self) -> None
```

The connector only writes. To query, use the zvec collection that `open_existing` returns. `open_or_create` takes a schema of the `zvec` package, not this connector's `CollectionSchema`. `destroy` deletes the collection from disk. [SRC:python/cocoindex/connectors/zvec/_target.py:L253] [SRC:python/cocoindex/connectors/zvec/_target.py:L148] [SRC:python/cocoindex/connectors/zvec/_target.py:L142] [SRC:python/cocoindex/connectors/zvec/_target.py:L162]

### Schema

**`CollectionSchema`** here is `cocoindex.connectors.zvec.CollectionSchema`. [AST:python/cocoindex/connectors/zvec/_target.py:L446]

```python
@classmethod
async def from_class(
    cls, record_type: type[RowT], primary_key: list[str], *,
    column_overrides: dict[str, ZvecType | ZvecVectorDef | ZvecFtsType | res_schema.VectorSchemaProvider] | None = None,
) -> "CollectionSchema[RowT]"

def __init__(self, columns: dict[str, _Column], primary_key: str, *, row_type: type[RowT] | None = None) -> None
```

Use `from_class` with a dataclass, NamedTuple or Pydantic model; anything else raises `TypeError`. [SRC:python/cocoindex/connectors/zvec/_target.py:L480] [SRC:python/cocoindex/connectors/zvec/_target.py:L501] `_Column` is the private dataclass of one resolved column: its name, its kind (`"scalar"`, `"dense"`, `"sparse"` or `"fts"`), its zvec type and its index settings. [SRC:python/cocoindex/connectors/zvec/_target.py:L274] `RowT` defaults to `dict[str, Any]`. [SRC:python/cocoindex/connectors/zvec/_target.py:L76] `res_schema` is `cocoindex.resources.schema`.

- **`ZvecVectorDef`** tunes a vector field. Put it in `Annotated` next to the vector schema, or alone with `sparse=True` on a `dict[int, float]` field. `metric` and `quantize` are not passed to zvec for a sparse field. [AST:python/cocoindex/connectors/zvec/_target.py:L233] [SRC:python/cocoindex/connectors/zvec/_target.py:L588]
- **`ZvecFtsType`** marks a `str` field as full-text indexed. On another type, or together with `ZvecType`, `from_class` raises `ValueError`. [AST:python/cocoindex/connectors/zvec/_target.py:L248] [SRC:python/cocoindex/connectors/zvec/_target.py:L409] [SRC:python/cocoindex/connectors/zvec/_target.py:L405]
- **`ZvecType`** overrides a scalar field's type. `data_type` is a `zvec.DataType` of the `zvec` package; `indexed=False` leaves out the filter index. [AST:python/cocoindex/connectors/zvec/_target.py:L211] [SRC:python/cocoindex/connectors/zvec/_target.py:L550]
- **`ValueEncoder`** converts a scalar value before it is written. It is not called for `None`. [SRC:python/cocoindex/connectors/zvec/_target.py:L69] [SRC:python/cocoindex/connectors/zvec/_target.py:L975]

```python
ValueEncoder = Callable[[Any], Any]

class ZvecVectorDef(NamedTuple):
    metric: Literal["cosine", "ip", "l2"] = "cosine"
    quantize: Literal["none", "fp16", "int8", "int4"] = "none"
    sparse: bool = False

class ZvecFtsType(NamedTuple):
    tokenizer_name: str = "standard"
    filters: tuple[str, ...] = ("lowercase",)
    extra_params: str = ""

class ZvecType(NamedTuple):
    data_type: Any
    encoder: ValueEncoder | None = None
    indexed: bool = True
```

### Mount, declare, target factory

- **`mount_collection_target`** creates the collection, then returns a target ready for rows. [AST:python/cocoindex/connectors/zvec/_target.py:L1042]
- **`declare_collection_target`** declares it in the current component and returns a pending target; `declare_row` is typed for a resolved one. [AST:python/cocoindex/connectors/zvec/_target.py:L1028] [SRC:python/cocoindex/connectors/zvec/_target.py:L947]
- **`collection_target`** returns the bare `TargetState` for `coco.mount_target()`. `_DocHandler` is the private handler that writes the documents. [AST:python/cocoindex/connectors/zvec/_target.py:L989]
- `target.ManagedBy` is `cocoindex.connectorkits.target.ManagedBy`, a `StrEnum` with `SYSTEM` and `USER`. [SRC:python/cocoindex/connectorkits/target.py:L10]

```python
async def mount_collection_target(
    db: ContextKey[ManagedConnection], collection_name: str, schema: CollectionSchema[RowT],
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> "CollectionTarget[RowT]"

def declare_collection_target(
    db: ContextKey[ManagedConnection], collection_name: str, schema: CollectionSchema[RowT],
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> "CollectionTarget[RowT, coco.PendingS]"

def collection_target(
    db: ContextKey[ManagedConnection], collection_name: str, schema: CollectionSchema[RowT],
    *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM,
) -> "coco.TargetState[_DocHandler]"
```

### Write rows

**`CollectionTarget`** takes rows as instances of the record type or as dicts. A failed zvec write raises `RuntimeError`. [AST:python/cocoindex/connectors/zvec/_target.py:L931] [SRC:python/cocoindex/connectors/zvec/_target.py:L920] [SRC:python/cocoindex/connectors/zvec/_target.py:L626]

```python
def declare_row(self: "CollectionTarget[RowT]", *, row: RowT) -> None
```

### Behaviour

- `primary_key` is a list with exactly one name. The document id is `str(value)` of that column, and the column is not stored as a field. A `None` value raises `ValueError`. [SRC:python/cocoindex/connectors/zvec/_target.py:L505] [SRC:python/cocoindex/connectors/zvec/_target.py:L958] [SRC:python/cocoindex/connectors/zvec/_target.py:L548] [SRC:python/cocoindex/connectors/zvec/_target.py:L955] A new collection rejects a key column typed `Any`, `object`, a union or `bytes`, with `ValueError`. Use a `str` or `int` column. [SRC:python/cocoindex/connectors/zvec/_target.py:L873]
- A collection name has at least 3 characters. Collection and field names start with a letter or `_` and hold only letters, digits and `_`. [SRC:python/cocoindex/connectors/zvec/_target.py:L86] [SRC:python/cocoindex/connectors/zvec/_target.py:L83] [SRC:python/cocoindex/connectors/zvec/_target.py:L1012]
- A collection needs at least one vector field, dense or sparse. [SRC:python/cocoindex/connectors/zvec/_target.py:L1019] A dense vector is an `ndarray` field with a vector schema; without one `from_class` raises `ValueError`. The dtype must be float32 or float16. [SRC:python/cocoindex/connectors/zvec/_target.py:L397] [SRC:python/cocoindex/connectors/zvec/_target.py:L322]
- Scalars: `bool` becomes BOOL, `int` INT64, `float` and `timedelta` DOUBLE, `str` STRING. `bytes` become base64 text; `UUID`, `Decimal`, dates and times become text. A list of `str`, `int`, `float` or `bool` becomes an array; any other type is stored as a JSON string. [SRC:python/cocoindex/connectors/zvec/_target.py:L290] [SRC:python/cocoindex/connectors/zvec/_target.py:L291] [SRC:python/cocoindex/connectors/zvec/_target.py:L300] [SRC:python/cocoindex/connectors/zvec/_target.py:L294] [SRC:python/cocoindex/connectors/zvec/_target.py:L295] [SRC:python/cocoindex/connectors/zvec/_target.py:L304] [SRC:python/cocoindex/connectors/zvec/_target.py:L339]
- Any schema change destroys the collection with all its documents, then creates it again. A collection no longer declared is destroyed. [SRC:python/cocoindex/connectors/zvec/_target.py:L893] [SRC:python/cocoindex/connectors/zvec/_target.py:L805] On the first run, a collection directory that already exists is opened as it is; its schema is not compared with yours. [SRC:python/cocoindex/connectors/zvec/_target.py:L137]
- zvec takes an exclusive write lock on each open collection, and a second open fails even in one process. To query in the pipeline's process, use `open_existing()` on the same connection. [SRC:python/cocoindex/connectors/zvec/_target.py:L116]
- With `managed_by=target.ManagedBy.USER` the collection must already exist; the connector neither creates nor destroys it. [SRC:python/cocoindex/connectors/zvec/_target.py:L1007] [SRC:python/cocoindex/connectorkits/statediff.py:L126]
