# Connectors: SQL databases and warehouses

Postgres, SQLite, Doris, BigQuery and Snowflake: you describe a table with a `TableSchema`, mount it as a target, and declare rows; cocoindex runs the DDL, the upserts and the deletes.
Postgres can also be read as a source. Each package has its own `TableSchema`, `ColumnDef` and target class: never pass one package's object to another.

Contents: [Postgres](#postgres--cocoindexconnectorspostgres) · [SQLite](#sqlite--cocoindexconnectorssqlite) · [Doris](#doris--cocoindexconnectorsdoris) · [BigQuery](#bigquery--cocoindexconnectorsbigquery) · [Snowflake](#snowflake--cocoindexconnectorssnowflake). Which package to take, and what they share: [connectors.md](connectors.md).

## Postgres — `cocoindex.connectors.postgres`

Source and target. Install `pip install "cocoindex[postgres]"` (asyncpg) [SRC:pyproject.toml:L81]. The `ContextKey` holds an `asyncpg.Pool`, which you create with `asyncpg.create_pool()`. Importing the package without asyncpg raises `ImportError` [SRC:python/cocoindex/connectors/postgres/_target.py:L41].

```python
from dataclasses import dataclass
from typing import Annotated, AsyncIterator
import asyncpg, numpy as np
from numpy.typing import NDArray
import cocoindex as coco
from cocoindex.connectors import postgres
from cocoindex.resources.schema import VectorSchema
PG_DB = coco.ContextKey[asyncpg.Pool]("pg_db")
@dataclass
class Doc:
    id: str
    embedding: Annotated[NDArray, VectorSchema(dtype=np.dtype("float32"), size=384)]
@coco.lifespan
async def lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    async with asyncpg.create_pool("postgres://localhost/app") as pool:
        builder.provide(PG_DB, pool)
        yield

@coco.fn
async def app_main(docs: list[Doc]) -> None:
    schema = await postgres.TableSchema.from_class(Doc, primary_key=["id"])
    table = await postgres.mount_table_target(PG_DB, "docs", schema, pg_schema_name="app")
    table.declare_vector_index(column="embedding", method="hnsw")
    for doc in docs:
        table.declare_row(row=doc)
```

### Connect

```python
async def create_pool(dsn: str | None = None, **kwargs: Any) -> asyncpg.Pool
```

`create_pool` [AST:python/cocoindex/connectors/postgres/_target.py:L1793] is deprecated: call `asyncpg.create_pool()` directly [SRC:python/cocoindex/connectors/postgres/_target.py:L1797].

### Schema

```python
class TableSchema(Generic[RowT]):
    columns: dict[str, ColumnDef]
    primary_key: list[str]
    row_type: type[RowT] | None
    def __init__(self, columns: dict[str, ColumnDef], primary_key: list[str], *, row_type: type[RowT] | None = None) -> None
    @classmethod
    async def from_class(cls, record_type: type[RowT], primary_key: list[str], *, column_overrides: dict[str, PgType | res_schema.VectorSchemaProvider] | None = None) -> "TableSchema[RowT]"
class ColumnDef(NamedTuple):
    type: str
    nullable: bool = True
    encoder: ValueEncoder | None = None
class PgType(NamedTuple):
    pg_type: str
    encoder: ValueEncoder | None = None
ValueEncoder = Callable[[Any], Any]
```

`TableSchema` [AST:python/cocoindex/connectors/postgres/_target.py:L350], `from_class` [SRC:python/cocoindex/connectors/postgres/_target.py:L387] · `ColumnDef` [AST:python/cocoindex/connectors/postgres/_target.py:L335] · `PgType` [AST:python/cocoindex/connectors/postgres/_target.py:L121] · `ValueEncoder` [SRC:python/cocoindex/connectors/postgres/_target.py:L73]

Types in these signatures:

- `RowT` is the row type, a `TypeVar` that defaults to `dict[str, Any]` [SRC:python/cocoindex/connectors/postgres/_target.py:L346].
- `res_schema` is `cocoindex.resources.schema`. `VectorSchemaProvider` is a Protocol with one method, `__coco_vector_schema__(self) -> Awaitable[VectorSchema]` [SRC:python/cocoindex/resources/schema.py:L20]. A `VectorSchema(dtype=..., size=...)` is itself a provider [SRC:python/cocoindex/resources/schema.py:L29]. So is a `ContextKey` whose value is one, for example an embedder [SRC:python/cocoindex/resources/schema.py:L36].

### Mount or declare the table

```python
async def mount_table_target(db: ContextKey[asyncpg.Pool], table_name: str, table_schema: TableSchema[RowT], *, pg_schema_name: str | None = None, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> TableTarget[RowT]
def declare_table_target(db: ContextKey[asyncpg.Pool], table_name: str, table_schema: TableSchema[RowT], *, pg_schema_name: str | None = None, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> TableTarget[RowT, coco.PendingS]
def table_target(db: ContextKey[asyncpg.Pool], table_name: str, table_schema: TableSchema[RowT], *, pg_schema_name: str | None = None, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> coco.TargetState[_RowHandler]
```

- `mount_table_target` [AST:python/cocoindex/connectors/postgres/_target.py:L1757] applies the table, then returns a target that takes rows at once. Use this one in most pipelines.
- `declare_table_target` [AST:python/cocoindex/connectors/postgres/_target.py:L1722] returns the target in the pending state (`coco.PendingS`). `declare_row` is typed for a resolved target only [SRC:python/cocoindex/connectors/postgres/_target.py:L1545].
- `table_target` [AST:python/cocoindex/connectors/postgres/_target.py:L1679] builds the `TargetState` to pass to `coco.mount_target()` yourself. `_RowHandler` is the private row handler [SRC:python/cocoindex/connectors/postgres/_target.py:L816]; you never build it.
- `TableSchema` here is `cocoindex.connectors.postgres.TableSchema`. `ContextKey` is `coco.ContextKey`.
- `target.ManagedBy` is a string enum in `cocoindex.connectorkits.target`: `SYSTEM` (`"system"`) or `USER` (`"user"`) [SRC:python/cocoindex/connectorkits/target.py:L10].

### The target's methods

```python
class TableTarget(Generic[RowT, coco.MaybePendingS], coco.ResolvesTo["TableTarget[RowT]"]):
    def __init__(self, provider: coco.TargetStateProvider[_RowValue, None, coco.MaybePendingS], table_name: str | TableSchema[RowT] | None = None, table_schema: TableSchema[RowT] | None = None) -> None
    def declare_row(self, *, row: RowT) -> None
    def declare_vector_index(self, *, name: str | None = None, column: str, metric: Literal["cosine", "l2", "ip"] = "cosine", method: Literal["ivfflat", "hnsw"] = "ivfflat", lists: int | None = None, m: int | None = None, ef_construction: int | None = None) -> None
    def declare_sql_command_attachment(self, *, name: str, setup_sql: str, teardown_sql: str | None = None) -> None
```

`TableTarget` [AST:python/cocoindex/connectors/postgres/_target.py:L1477] · `declare_row` [SRC:python/cocoindex/connectors/postgres/_target.py:L1545] · `declare_vector_index` [SRC:python/cocoindex/connectors/postgres/_target.py:L1579] · `declare_sql_command_attachment` [SRC:python/cocoindex/connectors/postgres/_target.py:L1649]. `_RowValue` is `dict[str, Any]`, column name to value [SRC:python/cocoindex/connectors/postgres/_target.py:L71]. Build a `TableTarget` yourself only after `coco.mount_target(table_target(...))`, as `TableTarget(provider, table_name, table_schema)`. The form without the table name, `TableTarget(provider, table_schema)`, is deprecated: it warns and skips the vector index name check [SRC:python/cocoindex/connectors/postgres/_target.py:L1539].

### Source side

```python
class PgTableSource(Generic[RowT]):
    def __init__(self, pool: asyncpg.Pool, *, table_name: str, columns: Sequence[str] | None = None, pg_schema_name: str | None = None, row_factory: Callable[[dict[str, Any]], RowT] | None = None, row_type: type[RowT] | None = None) -> None
    def fetch_rows(self) -> RowFetcher[RowT]
class RowFetcher(Generic[RowT]):
    def __init__(self, pool: asyncpg.Pool, spec: PgSourceSpec, row_factory: Callable[[dict[str, Any]], RowT] | None) -> None
    async def __aiter__(self) -> AsyncIterator[RowT]
    def __iter__(self) -> Iterator[RowT]
    async def items(self, key: Callable[[RowT], StableKey]) -> AsyncIterator[tuple[StableKey, RowT]]
@dataclass
class PgSourceSpec:
    table_name: str
    columns: Sequence[str] | None = None
    pg_schema_name: str | None = None
```

`PgTableSource` [AST:python/cocoindex/connectors/postgres/_source.py:L156], `fetch_rows` [SRC:python/cocoindex/connectors/postgres/_source.py:L241] · `RowFetcher` [AST:python/cocoindex/connectors/postgres/_source.py:L80], `items` [SRC:python/cocoindex/connectors/postgres/_source.py:L144] · `PgSourceSpec` [AST:python/cocoindex/connectors/postgres/_source.py:L72]. You get a `RowFetcher` from `fetch_rows()`, which builds the `PgSourceSpec` for you. `StableKey` is `None | bool | int | str | bytes | uuid.UUID | Symbol | tuple[StableKey, ...]` [SRC:python/cocoindex/_internal/stable_path.py:L10].

```python
source = postgres.PgTableSource(coco.use_context(PG_DB), table_name="products", row_type=Product)
await coco.mount_each(process_product, source.fetch_rows().items(lambda p: p.id), table)
```

- The source takes the pool itself, not the `ContextKey` [SRC:python/cocoindex/connectors/postgres/_source.py:L197]. There are no change notifications: each update reads the whole table [SRC:python/cocoindex/connectors/postgres/_source.py:L3]. `items()` is a plain async iterator, not a live feed [SRC:python/cocoindex/connectors/postgres/_source.py:L146].
- With `row_type`, only the fields of that type are selected [SRC:python/cocoindex/connectors/postgres/_source.py:L229]. Without it and without `columns`, the query is `SELECT *` and each row is a `dict` [SRC:python/cocoindex/connectors/postgres/_source.py:L126].
- `row_type` and `row_factory` together raise `ValueError` [SRC:python/cocoindex/connectors/postgres/_source.py:L206]. So does a name in `columns` that `row_type` lacks [SRC:python/cocoindex/connectors/postgres/_source.py:L224].
- A read holds one pool connection, in a read-only `repeatable_read` transaction, until the loop ends [SRC:python/cocoindex/connectors/postgres/_source.py:L136].
- Plain `for row in source.fetch_rows()` raises `RuntimeError` when an event loop is running; use `async for` in async code [SRC:python/cocoindex/connectorkits/async_adapters.py:L158].

### What to know

- A field that is not `Optional` becomes `NOT NULL` at table creation [SRC:python/cocoindex/connectors/postgres/_target.py:L1301]. A column added later is always created nullable, whatever the schema says [SRC:python/cocoindex/connectors/postgres/_target.py:L1360].
- Put the annotation inside the optional: `Annotated[int, PgType("integer")] | None`. In `Annotated[int | None, PgType("integer")]` the annotation is lost [SRC:python/cocoindex/_internal/datatype.py:L259]. `column_overrides` works in both cases.
- Default types: `int` is `bigint`, `float` is `double precision`, `datetime` is `timestamp with time zone` [SRC:python/cocoindex/connectors/postgres/_target.py:L267]. Lists, dicts, [records](connectors.md#what-they-share) and unions become `jsonb` [SRC:python/cocoindex/connectors/postgres/_target.py:L279].
- An `ndarray` field needs a `VectorSchemaProvider`, else `from_class` raises `ValueError` [SRC:python/cocoindex/connectors/postgres/_target.py:L310]. Write the type as `numpy.typing.NDArray`: a bare `np.ndarray` raises `ValueError` too [SRC:python/cocoindex/_internal/datatype.py:L35]. The column is `vector(n)`, or `halfvec(n)` for a float16 dtype [SRC:python/cocoindex/connectors/postgres/_target.py:L315]. cocoindex then runs `CREATE EXTENSION IF NOT EXISTS vector` [SRC:python/cocoindex/connectors/postgres/_target.py:L1274].
- Primary key values must be valid stable keys: None, bool, int, str, bytes, tuple, list, UUID or Symbol. A `date`, `Decimal` or `float` key raises `TypeError` [SRC:rust/py/src/stable_path.rs:L73].
- Table, schema and column names must match `[A-Za-z_][A-Za-z0-9_]*`, else `ValueError` [SRC:python/cocoindex/connectors/postgres/_target.py:L92]. The schema in `pg_schema_name` is created if missing [SRC:python/cocoindex/connectors/postgres/_target.py:L1289].
- On the first run, `CREATE TABLE` has no `IF NOT EXISTS`, so it fails on a table that something else made [SRC:python/cocoindex/connectors/postgres/_target.py:L1236]. For such a table pass `managed_by=ManagedBy.USER`: cocoindex then never creates or alters it [SRC:python/cocoindex/connectorkits/statediff.py:L126], and never drops it [SRC:python/cocoindex/connectorkits/statediff.py:L132]. The upsert is `ON CONFLICT` on the primary key columns, so that table needs a unique constraint on them [SRC:python/cocoindex/connectors/postgres/_target.py:L860].
- A primary key change drops and recreates the table; a table that you stop declaring is dropped [SRC:python/cocoindex/connectors/postgres/_target.py:L1222]. A column type change tries `ALTER COLUMN ... TYPE`; if Postgres refuses, the column is dropped and added again, and its data is lost [SRC:python/cocoindex/connectors/postgres/_target.py:L1387].
- `declare_vector_index` defaults to `ivfflat`. It raises `ValueError` for a column that is not in the schema [SRC:python/cocoindex/connectors/postgres/_target.py:L1611] or is not a pgvector type [SRC:python/cocoindex/connectors/postgres/_target.py:L492]. `lists` is used only by `ivfflat` [SRC:python/cocoindex/connectors/postgres/_target.py:L569]; `m` and `ef_construction` only by `hnsw` [SRC:python/cocoindex/connectors/postgres/_target.py:L571].
- The index is named `{table_name}__vector__{name}` [SRC:python/cocoindex/connectors/postgres/_target.py:L118], and `name` defaults to the column [SRC:python/cocoindex/connectors/postgres/_target.py:L1608]. Two indexes whose names are equal after Postgres cuts them to 63 bytes raise `ValueError` [SRC:python/cocoindex/connectors/postgres/_target.py:L1643].
- `setup_sql` runs when the attachment is new or changed [SRC:python/cocoindex/connectors/postgres/_target.py:L672]; the previous `teardown_sql` runs first [SRC:python/cocoindex/connectors/postgres/_target.py:L669].
- A dict row that lacks a column, the primary key included, gets `None` for it; nothing raises at `declare_row` [SRC:python/cocoindex/connectors/postgres/_target.py:L1566]. NUL characters are removed from every string [SRC:python/cocoindex/connectors/postgres/_target.py:L1575].
- One batch of rows is split into chunks that run in parallel, each on its own pool connection, so a batch is not one transaction [SRC:python/cocoindex/connectors/postgres/_target.py:L954].

## SQLite — `cocoindex.connectors.sqlite`

Target only. Plain tables need no extra. Vector columns and `vec0` tables need `pip install "cocoindex[sqlite]"` (sqlite-vec) [SRC:pyproject.toml:L85]. The `ContextKey` holds a `sqlite.ManagedConnection`, which `connect()` or `managed_connection()` makes; a bare `sqlite3.Connection` does not work [SRC:python/cocoindex/connectors/sqlite/_target.py:L1550].

```python
from dataclasses import dataclass
from typing import Iterator
import cocoindex as coco
from cocoindex.connectors import sqlite

SQLITE_DB = coco.ContextKey[sqlite.ManagedConnection]("sqlite_db")

@dataclass
class Note:
    id: int
    title: str
    body: str

@coco.lifespan
def lifespan(builder: coco.EnvironmentBuilder) -> Iterator[None]:
    builder.provide_with(SQLITE_DB, sqlite.managed_connection("notes.sqlite"))
    yield

@coco.fn
async def app_main(notes: list[Note]) -> None:
    schema = await sqlite.TableSchema.from_class(Note, primary_key=["id"])
    table = await sqlite.mount_table_target(SQLITE_DB, "notes", schema)
    table.declare_fts_index(name="notes_fts", columns=["title", "body"])
    for note in notes:
        table.declare_row(row=note)
```

### Connect

```python
def connect(database: str | Path, *, timeout: float = 5.0, load_vec: bool | Literal["auto"] = "auto", **kwargs: Any) -> ManagedConnection
@contextmanager
def managed_connection(database: str | Path, *, timeout: float = 5.0, load_vec: bool | Literal["auto"] = "auto", **kwargs: Any) -> Iterator[ManagedConnection]
@dataclass
class ManagedConnection:
    @property
    def loaded_extensions(self) -> Set[str]
    @contextmanager
    def transaction(self) -> Iterator[sqlite3.Connection]
    @contextmanager
    def readonly(self) -> Iterator[sqlite3.Connection]
    def close(self) -> None
```

- `connect` [AST:python/cocoindex/connectors/sqlite/_target.py:L2058] returns an open connection that you close. `managed_connection` [AST:python/cocoindex/connectors/sqlite/_target.py:L2113] is the context manager that closes it on exit; pass it to `builder.provide_with()`.
- `ManagedConnection` [AST:python/cocoindex/connectors/sqlite/_target.py:L75] · `loaded_extensions` [SRC:python/cocoindex/connectors/sqlite/_target.py:L92] · `transaction` [SRC:python/cocoindex/connectors/sqlite/_target.py:L97] · `readonly` [SRC:python/cocoindex/connectors/sqlite/_target.py:L114] · `close` [SRC:python/cocoindex/connectors/sqlite/_target.py:L124].
- Use `with conn.readonly() as c:` for your own queries and `with conn.transaction() as c:` for your own writes. `transaction()` takes the write lock, commits on success, and rolls back on an exception [SRC:python/cocoindex/connectors/sqlite/_target.py:L110].
- `load_vec="auto"` ignores a missing `sqlite_vec` package [SRC:python/cocoindex/connectors/sqlite/_target.py:L2156] and an `sqlite3.OperationalError` while loading [SRC:python/cocoindex/connectors/sqlite/_target.py:L2169]. Any other error is raised. `load_vec=True` raises on all of them.
- `**kwargs` go to `sqlite3.connect()`. `isolation_level` and `check_same_thread` are already set, so passing either one raises `TypeError` [SRC:python/cocoindex/connectors/sqlite/_target.py:L2097].

### Schema

```python
class TableSchema(Generic[RowT]):
    columns: dict[str, ColumnDef]
    primary_key: list[str]
    row_type: type[RowT] | None
    def __init__(self, columns: dict[str, ColumnDef], primary_key: list[str], *, row_type: type[RowT] | None = None) -> None
    @classmethod
    async def from_class(cls, record_type: type[RowT], primary_key: list[str], *, column_overrides: dict[str, SqliteType | res_schema.VectorSchemaProvider] | None = None) -> "TableSchema[RowT]"
class ColumnDef(NamedTuple):
    type: str
    nullable: bool = True
    encoder: ValueEncoder | None = None
    is_vector: bool = False
class SqliteType(NamedTuple):
    sqlite_type: str
    encoder: ValueEncoder | None = None
class Vec0TableDef(msgspec.Struct, frozen=True):
    partition_key_columns: list[str] = []
    auxiliary_columns: list[str] = []
    @property
    def module_name(self) -> str
ValueEncoder = Callable[[Any], Any]
```

`TableSchema` [AST:python/cocoindex/connectors/sqlite/_target.py:L308], `from_class` [SRC:python/cocoindex/connectors/sqlite/_target.py:L345] · `ColumnDef` [AST:python/cocoindex/connectors/sqlite/_target.py:L292] · `SqliteType` [AST:python/cocoindex/connectors/sqlite/_target.py:L178] · `Vec0TableDef` [AST:python/cocoindex/connectors/sqlite/_target.py:L129] · `ValueEncoder` [SRC:python/cocoindex/connectors/sqlite/_target.py:L66]

- `RowT` is the row type, a `TypeVar` that defaults to `dict[str, Any]` [SRC:python/cocoindex/connectors/sqlite/_target.py:L304].
- `res_schema` is `cocoindex.resources.schema`. `VectorSchemaProvider` is a Protocol with one method, `__coco_vector_schema__(self) -> Awaitable[VectorSchema]` [SRC:python/cocoindex/resources/schema.py:L20]. A `VectorSchema(dtype=..., size=...)` is one [SRC:python/cocoindex/resources/schema.py:L29]. So is a `ContextKey` whose value is one [SRC:python/cocoindex/resources/schema.py:L36].

### Mount or declare the table

```python
async def mount_table_target(db: ContextKey[ManagedConnection], table_name: str, table_schema: TableSchema[RowT], *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM, virtual_table_def: Vec0TableDef | None = None) -> "TableTarget[RowT]"
def declare_table_target(db: ContextKey[ManagedConnection], table_name: str, table_schema: TableSchema[RowT], *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM, virtual_table_def: Vec0TableDef | None = None) -> "TableTarget[RowT, coco.PendingS]"
def table_target(db: ContextKey[ManagedConnection], table_name: str, table_schema: TableSchema[RowT], *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM, virtual_table_def: Vec0TableDef | None = None) -> "coco.TargetState[_RowHandler]"
```

- `mount_table_target` [AST:python/cocoindex/connectors/sqlite/_target.py:L2023] applies the table, then returns a target that takes rows at once. Use this one in most pipelines.
- `declare_table_target` [AST:python/cocoindex/connectors/sqlite/_target.py:L1976] returns the target in the pending state (`coco.PendingS`). `declare_row` is typed for a resolved target only [SRC:python/cocoindex/connectors/sqlite/_target.py:L1723].
- `table_target` [AST:python/cocoindex/connectors/sqlite/_target.py:L1935] builds the `TargetState` to pass to `coco.mount_target()` yourself. `_RowHandler` is the private row handler [SRC:python/cocoindex/connectors/sqlite/_target.py:L980]; you never build it.
- `TableSchema` here is `cocoindex.connectors.sqlite.TableSchema`, and `ManagedConnection` is `cocoindex.connectors.sqlite.ManagedConnection`. `ContextKey` is `coco.ContextKey`.
- `target.ManagedBy` is a string enum in `cocoindex.connectorkits.target`: `SYSTEM` (`"system"`) or `USER` (`"user"`) [SRC:python/cocoindex/connectorkits/target.py:L10].

### The target's methods

```python
class TableTarget(Generic[RowT, coco.MaybePendingS], coco.ResolvesTo["TableTarget[RowT]"]):
    def __init__(self, provider: coco.TargetStateProvider[_RowValue, None, coco.MaybePendingS], table_schema: TableSchema[RowT]) -> None
    def declare_row(self, *, row: RowT) -> None
    def declare_index(self, *, name: str | None = None, columns: Sequence[str], unique: bool = False) -> None
    def declare_fts_index(self, *, name: str, columns: Sequence[str], tokenize: str = "unicode61", prefix: Sequence[int] = ()) -> None
    def declare_sql_command_attachment(self, *, name: str, setup_sql: str, teardown_sql: str | None = None) -> None
```

`TableTarget` [AST:python/cocoindex/connectors/sqlite/_target.py:L1700] · `declare_row` [SRC:python/cocoindex/connectors/sqlite/_target.py:L1723] · `declare_index` [SRC:python/cocoindex/connectors/sqlite/_target.py:L1782] · `declare_fts_index` [SRC:python/cocoindex/connectors/sqlite/_target.py:L1813] · `declare_sql_command_attachment` [SRC:python/cocoindex/connectors/sqlite/_target.py:L1862]. `_RowValue` is `dict[str, Any]`, column name to value [SRC:python/cocoindex/connectors/sqlite/_target.py:L64].

### What to know

- A primary key that a dict row lacks, or that is `None`, raises `ValueError` at `declare_row` [SRC:python/cocoindex/connectors/sqlite/_target.py:L1740]. Other columns that a dict row omits are written as NULL [SRC:python/cocoindex/connectors/sqlite/_target.py:L1754].
- Default types: `bool` and `int` are `INTEGER`; `datetime`, `date`, `time`, `UUID` and `Decimal` are stored as `TEXT` [SRC:python/cocoindex/connectors/sqlite/_target.py:L227]; lists, dicts, [records](connectors.md#what-they-share) and unions are JSON `TEXT` [SRC:python/cocoindex/connectors/sqlite/_target.py:L232].
- Put the annotation inside the optional: `Annotated[int, SqliteType("INTEGER")] | None`. In `Annotated[int | None, SqliteType("INTEGER")]` the annotation is lost [SRC:python/cocoindex/_internal/datatype.py:L259].
- An `ndarray` field needs a `VectorSchemaProvider`, else `from_class` raises `ValueError` [SRC:python/cocoindex/connectors/sqlite/_target.py:L265]. Write the type as `numpy.typing.NDArray`: a bare `np.ndarray` raises `ValueError` too [SRC:python/cocoindex/_internal/datatype.py:L35]. The column type is `float[N]`, and `from_class` imports `sqlite_vec` for it [SRC:python/cocoindex/connectors/sqlite/_target.py:L271]. Creating the table without sqlite-vec loaded raises `RuntimeError` [SRC:python/cocoindex/connectors/sqlite/_target.py:L1344]. In a hand-written `ColumnDef`, set `is_vector=True` to get that check [SRC:python/cocoindex/connectors/sqlite/_target.py:L1342].
- `virtual_table_def=sqlite.Vec0TableDef(...)` makes a `vec0` table. It needs sqlite-vec loaded [SRC:python/cocoindex/connectors/sqlite/_target.py:L1903], at least one `float[N]` column [SRC:python/cocoindex/connectors/sqlite/_target.py:L1911], and exactly one primary key column [SRC:python/cocoindex/connectors/sqlite/_target.py:L1921] of type `INTEGER` [SRC:python/cocoindex/connectors/sqlite/_target.py:L1928]. The check reads the connection from the context, so call it inside a component function [SRC:python/cocoindex/connectors/sqlite/_target.py:L1964]. `partition_key_columns` and `auxiliary_columns` name columns of the schema [SRC:python/cocoindex/connectors/sqlite/_target.py:L1917]; auxiliary columns cannot be used in KNN `WHERE` filters [SRC:python/cocoindex/connectors/sqlite/_target.py:L140].
- A `vec0` table takes no `declare_index` and no `declare_fts_index`: with either one the update fails with `ValueError` [SRC:python/cocoindex/connectors/sqlite/_target.py:L526]. Any column change drops and recreates it [SRC:python/cocoindex/connectors/sqlite/_target.py:L1571].
- On a plain table, a primary key change drops and recreates the table; a table that you stop declaring is dropped [SRC:python/cocoindex/connectors/sqlite/_target.py:L1575]. A column type change drops the column and adds it again [SRC:python/cocoindex/connectors/sqlite/_target.py:L1503].
- On the first run, `CREATE TABLE` has no `IF NOT EXISTS`, so it fails on a table that something else made [SRC:python/cocoindex/connectors/sqlite/_target.py:L1598]. For such a table pass `managed_by=ManagedBy.USER`: cocoindex then never creates or alters it [SRC:python/cocoindex/connectorkits/statediff.py:L126], and never drops it [SRC:python/cocoindex/connectorkits/statediff.py:L132].
- `declare_index` creates `{table_name}__index__{name}` [SRC:python/cocoindex/connectors/sqlite/_target.py:L579]; `name` defaults to the column names joined by `_` [SRC:python/cocoindex/connectors/sqlite/_target.py:L1806]. `columns` must be a sequence: a single string raises `TypeError` [SRC:python/cocoindex/connectors/sqlite/_target.py:L1766].
- `declare_fts_index` makes an FTS5 table called `name`, kept in sync by triggers. Its `rowid` is the row's `rowid`, so join with `ON t.rowid = fts.rowid` [SRC:python/cocoindex/connectors/sqlite/_target.py:L1829]. The name must differ from the table's name [SRC:python/cocoindex/connectors/sqlite/_target.py:L828].
- `setup_sql` can run again, so write it to be safe to repeat. Dropping the table does not run `teardown_sql` [SRC:python/cocoindex/connectors/sqlite/_target.py:L1881]. Each script may hold several statements separated by `;` [SRC:python/cocoindex/connectors/sqlite/_target.py:L1875].
- Table, column and index names must match `[A-Za-z_][A-Za-z0-9_]*`, else `ValueError` [SRC:python/cocoindex/connectors/sqlite/_target.py:L169].

## Doris — `cocoindex.connectors.doris`

Target only. Install `pip install "cocoindex[doris]"` (aiohttp, pymysql, aiomysql) [SRC:pyproject.toml:L106]. The `ContextKey` holds a `doris.ManagedConnection`, which `connect()` makes from a `DorisConnectionConfig`. Vector indexes need Doris 4.0 or later [SRC:python/cocoindex/connectors/doris/_target.py:L16].

```python
from dataclasses import dataclass
from typing import Annotated, Iterator
import numpy as np
from numpy.typing import NDArray
import cocoindex as coco
from cocoindex.connectors import doris
from cocoindex.resources.schema import VectorSchema
DORIS_DB = coco.ContextKey[doris.ManagedConnection]("doris_db")
@dataclass
class Chunk:
    id: str
    text: str
    embedding: Annotated[NDArray, VectorSchema(dtype=np.dtype("float32"), size=384)]
@coco.lifespan
def lifespan(builder: coco.EnvironmentBuilder) -> Iterator[None]:
    builder.provide(DORIS_DB, doris.connect(doris.DorisConnectionConfig(fe_host="localhost", database="filings")))
    yield

@coco.fn
async def app_main(chunks: list[Chunk]) -> None:
    schema = await doris.TableSchema.from_class(Chunk, primary_key=["id"])
    table = await doris.mount_table_target(DORIS_DB, "chunks", schema,
        vector_indexes=[doris.VectorIndexDef("embedding")], inverted_indexes=[doris.InvertedIndexDef("text")])
    for chunk in chunks:
        table.declare_row(row=chunk)
```

### Connect

```python
def connect(config: DorisConnectionConfig) -> ManagedConnection

@dataclass
class ManagedConnection:
    config: DorisConnectionConfig
    async def close(self) -> None

@dataclass
class DorisConnectionConfig:
    fe_host: str
    database: str
    fe_http_port: int = 8080
    query_port: int = 9030
    username: str = "root"
    password: str = field(default="", repr=False)
    enable_https: bool = False
    be_load_host: str | None = None
    batch_size: int = 10000
    stream_load_timeout: int = 600
    max_retries: int = 3
    retry_base_delay: float = 1.0
    retry_max_delay: float = 30.0
    schema_change_timeout: int = 60
    index_build_timeout: int = 300
    replication_num: int = 1
    buckets: int | str = "auto"

@dataclass
class RetryConfig:
    max_retries: int = 3
    base_delay: float = 1.0
    max_delay: float = 30.0
    exponential_base: float = 2.0
```

- `connect` [AST:python/cocoindex/connectors/doris/_target.py:L482] only wraps the config; it opens nothing [SRC:python/cocoindex/connectors/doris/_target.py:L484]. `ManagedConnection` [AST:python/cocoindex/connectors/doris/_target.py:L461], `close` [SRC:python/cocoindex/connectors/doris/_target.py:L476].
- `DorisConnectionConfig` [AST:python/cocoindex/connectors/doris/_target.py:L438]: DDL and deletes go to `query_port` over the MySQL protocol [SRC:python/cocoindex/connectors/doris/_target.py:L528]; rows go to `fe_http_port` by Stream Load [SRC:python/cocoindex/connectors/doris/_target.py:L591]. Set `be_load_host` when the backend address that the frontend redirects to is not reachable from your machine: it replaces the host in that redirect [SRC:python/cocoindex/connectors/doris/_target.py:L642].
- `RetryConfig` [AST:python/cocoindex/connectors/doris/_target.py:L182] is exported, but no public call takes one. Set `max_retries`, `retry_base_delay` and `retry_max_delay` on the config instead [SRC:python/cocoindex/connectors/doris/_target.py:L678].
- Nothing in the package reads `schema_change_timeout` [SRC:python/cocoindex/connectors/doris/_target.py:L454] or `index_build_timeout` [SRC:python/cocoindex/connectors/doris/_target.py:L455]; changing them has no effect.

### Schema

```python
class TableSchema(Generic[RowT]):
    columns: dict[str, ColumnDef]
    primary_key: list[str]
    row_type: type[RowT] | None

    def __init__(self, columns: dict[str, ColumnDef], primary_key: list[str], *, row_type: type[RowT] | None = None) -> None

    @classmethod
    async def from_class(cls, record_type: type[RowT], primary_key: list[str], *, column_overrides: dict[str, DorisType | res_schema.VectorSchemaProvider] | None = None) -> "TableSchema[RowT]"

class ColumnDef(NamedTuple):
    type: str
    nullable: bool = True
    encoder: ValueEncoder | None = None
    is_vector: bool = False
    vector_dimension: int | None = None

class DorisType(NamedTuple):
    doris_type: str
    encoder: ValueEncoder | None = None

@dataclass
class VectorIndexDef:
    field_name: str
    index_type: str = "HNSW"
    metric_type: str = "l2_distance"
    max_degree: int | None = None
    ef_construction: int | None = None
    nlist: int | None = None

@dataclass
class InvertedIndexDef:
    field_name: str
    parser: str | None = None

ValueEncoder = Callable[[Any], Any]
```

`TableSchema` [AST:python/cocoindex/connectors/doris/_target.py:L343], `from_class` [SRC:python/cocoindex/connectors/doris/_target.py:L365] · `ColumnDef` [AST:python/cocoindex/connectors/doris/_target.py:L334] · `DorisType` [AST:python/cocoindex/connectors/doris/_target.py:L286] · `VectorIndexDef` [AST:python/cocoindex/connectors/doris/_target.py:L733] · `InvertedIndexDef` [AST:python/cocoindex/connectors/doris/_target.py:L747] · `ValueEncoder` [SRC:python/cocoindex/connectors/doris/_target.py:L79]

- `RowT` is the row type, a `TypeVar` that defaults to `dict[str, Any]` [SRC:python/cocoindex/connectors/doris/_target.py:L80].
- `res_schema` is `cocoindex.resources.schema`. `VectorSchemaProvider` is a Protocol with one method, `__coco_vector_schema__(self) -> Awaitable[VectorSchema]` [SRC:python/cocoindex/resources/schema.py:L20]. A `VectorSchema(dtype=..., size=...)` is one [SRC:python/cocoindex/resources/schema.py:L29]. So is a `ContextKey` whose value is one [SRC:python/cocoindex/resources/schema.py:L36].
- `index_type` is `"HNSW"` or `"IVF"` [SRC:python/cocoindex/connectors/doris/_target.py:L737]. `metric_type` is `"l2_distance"`, `"inner_product"` or `"cosine_distance"` [SRC:python/cocoindex/connectors/doris/_target.py:L739].

### Mount or declare the table

```python
async def mount_table_target(db: ContextKey[ManagedConnection], table_name: str, table_schema: TableSchema[RowT], *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM, vector_indexes: list[VectorIndexDef] | None = None, inverted_indexes: list[InvertedIndexDef] | None = None) -> "DorisTableTarget[RowT]"

def declare_table_target(db: ContextKey[ManagedConnection], table_name: str, table_schema: TableSchema[RowT], *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM, vector_indexes: list[VectorIndexDef] | None = None, inverted_indexes: list[InvertedIndexDef] | None = None) -> "DorisTableTarget[RowT, coco.PendingS]"

def table_target(db: ContextKey[ManagedConnection], table_name: str, table_schema: TableSchema[RowT], *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM, vector_indexes: list[VectorIndexDef] | None = None, inverted_indexes: list[InvertedIndexDef] | None = None) -> coco.TargetState[_RowHandler]

class DorisTableTarget(Generic[RowT, coco.MaybePendingS], coco.ResolvesTo["DorisTableTarget[RowT]"]):
    def __init__(self, provider: coco.TargetStateProvider[_RowValue, None, coco.MaybePendingS], table_schema: TableSchema[RowT]) -> None
    def declare_row(self, *, row: RowT) -> None
```

- `mount_table_target` [AST:python/cocoindex/connectors/doris/_target.py:L1387] applies the table, then returns a target that takes rows at once. Use this one in most pipelines.
- `declare_table_target` [AST:python/cocoindex/connectors/doris/_target.py:L1365] returns the target in the pending state (`coco.PendingS`). `declare_row` is typed for a resolved target only [SRC:python/cocoindex/connectors/doris/_target.py:L1425].
- `table_target` [AST:python/cocoindex/connectors/doris/_target.py:L1346] builds the `TargetState` to pass to `coco.mount_target()` yourself. `_RowHandler` is the private row handler [SRC:python/cocoindex/connectors/doris/_target.py:L866]; you never build it.
- `DorisTableTarget` [AST:python/cocoindex/connectors/doris/_target.py:L1409] has one method for you, `declare_row`. Indexes are arguments of the mount call, not methods. `_RowValue` is `dict[str, Any]`, column name to value [SRC:python/cocoindex/connectors/doris/_target.py:L77].
- `TableSchema` here is `cocoindex.connectors.doris.TableSchema`, and `ManagedConnection` is `cocoindex.connectors.doris.ManagedConnection`. `ContextKey` is `coco.ContextKey`.
- `target.ManagedBy` is a string enum in `cocoindex.connectorkits.target`: `SYSTEM` (`"system"`) or `USER` (`"user"`) [SRC:python/cocoindex/connectorkits/target.py:L10].

### Query helpers

```python
async def connect_async(fe_host: str, query_port: int = 9030, username: str = "root", password: str = "", database: str | None = None) -> Any

def build_vector_search_query(table: str, vector_field: str, query_vector: list[float], metric: str = "l2_distance", limit: int = 10, select_columns: list[str] | None = None, where_clause: str | None = None) -> str
```

- `connect_async` [AST:python/cocoindex/connectors/doris/_target.py:L1451] returns an `aiomysql` connection [SRC:python/cocoindex/connectors/doris/_target.py:L1466].
- `build_vector_search_query` [AST:python/cocoindex/connectors/doris/_target.py:L1476] returns the SQL text only; run it yourself. `table` may be `"db.table"`. The score column is `_distance` [SRC:python/cocoindex/connectors/doris/_target.py:L1522]. Only `"l2_distance"` [SRC:python/cocoindex/connectors/doris/_target.py:L1500] and `"inner_product"` [SRC:python/cocoindex/connectors/doris/_target.py:L1503] use an `_approximate` function; any other metric name is called as it is [SRC:python/cocoindex/connectors/doris/_target.py:L1508].
- `where_clause` goes into the SQL as it is, with no escaping: never build it from user input [SRC:python/cocoindex/connectors/doris/_target.py:L1526].

### What to know

- The database must exist: the connector connects to it and never creates it [SRC:python/cocoindex/connectors/doris/_target.py:L531].
- The table uses the `DUPLICATE KEY` model, which does not enforce a unique key [SRC:python/cocoindex/connectors/doris/_target.py:L849]. An upsert deletes the old rows, then loads the new ones, as two separate requests, not one transaction [SRC:python/cocoindex/connectors/doris/_target.py:L923].
- On the first run, `CREATE TABLE IF NOT EXISTS` accepts a table that exists already [SRC:python/cocoindex/connectors/doris/_target.py:L845], and its columns are not compared with the schema [SRC:python/cocoindex/connectors/doris/_target.py:L1246].
- A change to a vector or inverted index, or to the primary key, drops and recreates the table [SRC:python/cocoindex/connectors/doris/_target.py:L1211].
- A new type or nullability on an existing column runs no DDL: only added and removed columns are altered [SRC:python/cocoindex/connectors/doris/_target.py:L1164]. The table keeps the old type. To change a type, use a new column name.
- A table that you stop declaring is dropped [SRC:python/cocoindex/connectors/doris/_target.py:L1220]. With `managed_by=ManagedBy.USER` cocoindex never creates or alters the table [SRC:python/cocoindex/connectorkits/statediff.py:L126], and never drops it [SRC:python/cocoindex/connectorkits/statediff.py:L132].
- A `str` primary key column is created as `VARCHAR(512)` [SRC:python/cocoindex/connectors/doris/_target.py:L499]. A vector column is created `NOT NULL`, even when the field is optional [SRC:python/cocoindex/connectors/doris/_target.py:L803].
- A `bytes` field has no encoder [SRC:python/cocoindex/connectors/doris/_target.py:L273] and rows are sent as JSON [SRC:python/cocoindex/connectors/doris/_target.py:L614], so writing one raises `TypeError`. Give it an encoder: `Annotated[bytes, doris.DorisType("STRING", encoder=lambda b: b.decode())]`.
- Put the annotation inside the optional: `Annotated[int, DorisType("INT")] | None`. In `Annotated[int | None, DorisType("INT")]` the annotation is lost [SRC:python/cocoindex/_internal/datatype.py:L259].
- An `ndarray` field needs a `VectorSchemaProvider`, else `from_class` raises `ValueError` [SRC:python/cocoindex/connectors/doris/_target.py:L309]. Write the type as `numpy.typing.NDArray`: a bare `np.ndarray` raises `ValueError` too [SRC:python/cocoindex/_internal/datatype.py:L35]. In a hand-written `ColumnDef`, set `is_vector` and `vector_dimension`: the index takes its `dim` from there [SRC:python/cocoindex/connectors/doris/_target.py:L772].
- Only Stream Load is retried, and only on timeouts and connection errors [SRC:python/cocoindex/connectors/doris/_target.py:L232]. A load that Doris rejects raises at once [SRC:python/cocoindex/connectors/doris/_target.py:L669].

**Internal names**

No `__all__` lists the error classes. Import them from the module:

```python
from cocoindex.connectors.doris._target import DorisError, DorisConnectionError, DorisAuthError, DorisStreamLoadError, DorisSchemaError
```

- `DorisError(Exception)` [AST:python/cocoindex/connectors/doris/_target.py:L136]: base class of the four others.
- `DorisConnectionError(message: str, host: str, port: int, cause: Exception | None = None)` [AST:python/cocoindex/connectors/doris/_target.py:L140]: Stream Load still failed after the last retry.
- `DorisAuthError` [AST:python/cocoindex/connectors/doris/_target.py:L150]: a `DorisConnectionError`, raised when Stream Load answers HTTP 401 or 403.
- `DorisStreamLoadError(message: str, status: str, error_url: str | None = None, loaded_rows: int = 0, filtered_rows: int = 0)` [AST:python/cocoindex/connectors/doris/_target.py:L154]: Doris rejected the load; `error_url` points to the details.
- `DorisSchemaError(message: str, field_name: str | None = None)` [AST:python/cocoindex/connectors/doris/_target.py:L170]: a database, table or column name is not `[a-zA-Z_][a-zA-Z0-9_]*`.

## BigQuery — `cocoindex.connectors.bigquery`

Target only. Install `pip install "cocoindex[bigquery]"` (google-cloud-bigquery, google-auth) [SRC:pyproject.toml:L83]. The `ContextKey` holds a `bigquery.ConnectionConfig`, not a client: the connector opens a `google.cloud.bigquery.Client` from it for each batch [SRC:python/cocoindex/connectors/bigquery/_target.py:L418].

```python
from dataclasses import dataclass
from typing import Iterator
import cocoindex as coco
from cocoindex.connectors import bigquery

BIGQUERY = coco.ContextKey[bigquery.ConnectionConfig]("bigquery")

@dataclass
class Order:
    order_id: str
    quantity: int
    attributes: dict[str, object]

@coco.lifespan
def lifespan(builder: coco.EnvironmentBuilder) -> Iterator[None]:
    builder.provide(BIGQUERY, bigquery.ConnectionConfig(project="my-project", location="EU"))
    yield

@coco.fn
async def app_main(orders: list[Order]) -> None:
    schema = await bigquery.TableSchema.from_class(Order, primary_key=["order_id"])
    table = await bigquery.mount_table_target(BIGQUERY, "orders", schema, dataset="sales")
    for order in orders:
        table.declare_row(row=order)
```

### Connect

```python
@dataclass(frozen=True)
class ConnectionConfig:
    project: str | None = None
    credentials_path: str | None = None
    location: str | None = None
```

`ConnectionConfig` [AST:python/cocoindex/connectors/bigquery/_target.py:L59]. `credentials_path` is a service account file [SRC:python/cocoindex/connectors/bigquery/_target.py:L414]. Without it, the client is built with `credentials=None` [SRC:python/cocoindex/connectors/bigquery/_target.py:L412].

### Schema

```python
class TableSchema(Generic[RowT]):
    columns: dict[str, ColumnDef]
    primary_key: list[str]
    row_type: type[RowT] | None

    def __init__(self, columns: dict[str, ColumnDef], primary_key: list[str], *, row_type: type[RowT] | None = None) -> None

    @classmethod
    async def from_class(cls, record_type: type[RowT], primary_key: list[str], *, column_overrides: dict[str, BigQueryType] | None = None) -> "TableSchema[RowT]"

class ColumnDef(NamedTuple):
    type: str
    nullable: bool = True
    encoder: ValueEncoder | None = None
    use_parse_json: bool = False

class BigQueryType(NamedTuple):
    bigquery_type: str
    encoder: ValueEncoder | None = None
    use_parse_json: bool = False

ValueEncoder = Callable[[Any], Any]
```

`TableSchema` [AST:python/cocoindex/connectors/bigquery/_target.py:L108], `from_class` [SRC:python/cocoindex/connectors/bigquery/_target.py:L133] · `ColumnDef` [AST:python/cocoindex/connectors/bigquery/_target.py:L87] · `BigQueryType` [AST:python/cocoindex/connectors/bigquery/_target.py:L67] · `ValueEncoder` [SRC:python/cocoindex/connectors/bigquery/_target.py:L52]

`RowT` is the row type, a `TypeVar` that defaults to `dict[str, Any]` [SRC:python/cocoindex/connectors/bigquery/_target.py:L104].

### Mount or declare the table

```python
async def mount_table_target(db: ContextKey[ConnectionConfig], table_name: str, table_schema: TableSchema[RowT], *, dataset: str, project: str | None = None, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> TableTarget[RowT]

def declare_table_target(db: ContextKey[ConnectionConfig], table_name: str, table_schema: TableSchema[RowT], *, dataset: str, project: str | None = None, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> TableTarget[RowT, coco.PendingS]

def table_target(db: ContextKey[ConnectionConfig], table_name: str, table_schema: TableSchema[RowT], *, dataset: str, project: str | None = None, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> coco.TargetState[_RowHandler]

class TableTarget(Generic[RowT, coco.MaybePendingS], coco.ResolvesTo["TableTarget[RowT]"]):
    def __init__(self, provider: coco.TargetStateProvider[_RowValue, None, coco.MaybePendingS], table_schema: TableSchema[RowT]) -> None
    def declare_row(self, *, row: RowT) -> None
```

- `mount_table_target` [AST:python/cocoindex/connectors/bigquery/_target.py:L972] applies the table, then returns a target that takes rows at once. Use this one in most pipelines.
- `declare_table_target` [AST:python/cocoindex/connectors/bigquery/_target.py:L949] returns the target in the pending state (`coco.PendingS`). `declare_row` is typed for a resolved target only [SRC:python/cocoindex/connectors/bigquery/_target.py:L896].
- `table_target` [AST:python/cocoindex/connectors/bigquery/_target.py:L915] builds the `TargetState` to pass to `coco.mount_target()` yourself. `_RowHandler` is the private row handler [SRC:python/cocoindex/connectors/bigquery/_target.py:L470]; you never build it.
- `TableTarget` [AST:python/cocoindex/connectors/bigquery/_target.py:L880] has one method for you, `declare_row`. `_RowValue` is `dict[str, Any]`, column name to value [SRC:python/cocoindex/connectors/bigquery/_target.py:L50].
- `TableSchema` here is `cocoindex.connectors.bigquery.TableSchema`, and `ConnectionConfig` is `cocoindex.connectors.bigquery.ConnectionConfig`. `ContextKey` is `coco.ContextKey`.
- `target.ManagedBy` is a string enum in `cocoindex.connectorkits.target`: `SYSTEM` (`"system"`) or `USER` (`"user"`) [SRC:python/cocoindex/connectorkits/target.py:L10].

### What to know

- `dataset` is required and keyword-only [SRC:python/cocoindex/connectors/bigquery/_target.py:L920]. A missing dataset is created [SRC:python/cocoindex/connectors/bigquery/_target.py:L667]. Without `project`, the table name carries no project [SRC:python/cocoindex/connectors/bigquery/_target.py:L258]; the query still runs in `ConnectionConfig.project` [SRC:python/cocoindex/connectors/bigquery/_target.py:L419].
- Each upserted row is its own `MERGE` query job, not part of a bulk load [SRC:python/cocoindex/connectors/bigquery/_target.py:L513]. Deletes of one batch share one `DELETE` [SRC:python/cocoindex/connectors/bigquery/_target.py:L523].
- The primary key is declared `NOT ENFORCED` [SRC:python/cocoindex/connectors/bigquery/_target.py:L676]. Its values must be valid stable keys: None, bool, int, str, bytes, tuple, list, UUID or Symbol. A `date`, `Decimal` or `float` key raises `TypeError` [SRC:rust/py/src/stable_path.rs:L73].
- Deletes bind the key value without the column's encoder [SRC:python/cocoindex/connectors/bigquery/_target.py:L396], while upserts use it [SRC:python/cocoindex/connectors/bigquery/_target.py:L340]. Use key fields that need no encoder, such as `str` or `int`; turn a `UUID` into `str` yourself.
- Default types: `int` is `INT64`, `float` is `FLOAT64`, `datetime` is `TIMESTAMP` [SRC:python/cocoindex/connectors/bigquery/_target.py:L211]. Lists, dicts, [records](connectors.md#what-they-share) and unions are `JSON`, written with `PARSE_JSON` [SRC:python/cocoindex/connectors/bigquery/_target.py:L280].
- In a column with `use_parse_json=True`, a `str` value is sent as it is, so it must already be JSON text [SRC:python/cocoindex/connectors/bigquery/_target.py:L336]. The column's `encoder` is never called [SRC:python/cocoindex/connectors/bigquery/_target.py:L335].
- There is no vector type. An `ndarray` field becomes a `JSON` column [SRC:python/cocoindex/connectors/bigquery/_target.py:L237] that holds the `str()` text of the array [SRC:python/cocoindex/connectors/bigquery/_target.py:L198]. Use `list[float]`, alone or with `BigQueryType("ARRAY<FLOAT64>")`, which is bound as an array parameter [SRC:python/cocoindex/connectors/bigquery/_target.py:L442].
- A type outside the plain scalar names and `ARRAY<...>`, such as `NUMERIC(10,2)`, is bound as a `STRING` parameter [SRC:python/cocoindex/connectors/bigquery/_target.py:L375].
- Put the annotation inside the optional: `Annotated[int, BigQueryType("INT64")] | None`. In `Annotated[int | None, BigQueryType("INT64")]` the annotation is lost [SRC:python/cocoindex/_internal/datatype.py:L259]. A field that is not optional is created `NOT NULL` [SRC:python/cocoindex/connectors/bigquery/_target.py:L649].
- On the first run, `CREATE TABLE` has no `IF NOT EXISTS`, so it fails on a table that something else made [SRC:python/cocoindex/connectors/bigquery/_target.py:L798]. For such a table pass `managed_by=ManagedBy.USER`: cocoindex then never creates or alters it [SRC:python/cocoindex/connectorkits/statediff.py:L126], and never drops it [SRC:python/cocoindex/connectorkits/statediff.py:L132].
- A primary key change drops and recreates the table; a table that you stop declaring is dropped [SRC:python/cocoindex/connectors/bigquery/_target.py:L785]. A column type change drops the column and adds it again [SRC:python/cocoindex/connectors/bigquery/_target.py:L736].
- The package imports without the extra. The `ImportError` comes the first time the connector connects [SRC:python/cocoindex/connectors/bigquery/_target.py:L407].

**Internal names**

No `__all__` lists `QueryParam` [AST:python/cocoindex/connectors/bigquery/_target.py:L96]. It is the `NamedTuple` (`name: str`, `type: str`, `value: Any`) that the connector uses for one query parameter. A pipeline does not need it.

```python
from cocoindex.connectors.bigquery._target import QueryParam
```

## Snowflake — `cocoindex.connectors.snowflake`

Target only. Install `pip install "cocoindex[snowflake]"` (snowflake-connector-python) [SRC:pyproject.toml:L84]. The `ContextKey` holds a `snowflake.ConnectionConfig`, not a connection: the connector opens one from it for each batch [SRC:python/cocoindex/connectors/snowflake/_target.py:L353].

```python
import os
from dataclasses import dataclass
from typing import Iterator
import cocoindex as coco
from cocoindex.connectors import snowflake
SNOWFLAKE = coco.ContextKey[snowflake.ConnectionConfig]("snowflake")
@dataclass
class Order:
    order_id: str
    quantity: int
    attributes: dict[str, object]

@coco.lifespan
def lifespan(builder: coco.EnvironmentBuilder) -> Iterator[None]:
    builder.provide(SNOWFLAKE, snowflake.ConnectionConfig(
        account=os.environ["SNOWFLAKE_ACCOUNT"], user=os.environ["SNOWFLAKE_USER"],
        password=os.environ["SNOWFLAKE_PASSWORD"], warehouse="COMPUTE_WH"))
    yield

@coco.fn
async def app_main(orders: list[Order]) -> None:
    columns = await snowflake.TableSchema.from_class(Order, primary_key=["order_id"])
    table = await snowflake.mount_table_target(SNOWFLAKE, "ORDERS", columns, database="SALES", schema="PUBLIC")
    for order in orders:
        table.declare_row(row=order)
```

### Connect

```python
@dataclass(frozen=True)
class ConnectionConfig:
    account: str
    user: str
    password: str = field(repr=False)
    warehouse: str | None = None
    role: str | None = None
```

`ConnectionConfig` [AST:python/cocoindex/connectors/snowflake/_target.py:L58]. `account`, `user` and `password` are required; these five values are all that reach the driver [SRC:python/cocoindex/connectors/snowflake/_target.py:L343]. No other sign-in option can be passed.

### Schema

```python
class TableSchema(Generic[RowT]):
    columns: dict[str, ColumnDef]
    primary_key: list[str]
    row_type: type[RowT] | None

    def __init__(self, columns: dict[str, ColumnDef], primary_key: list[str], *, row_type: type[RowT] | None = None) -> None

    @classmethod
    async def from_class(cls, record_type: type[RowT], primary_key: list[str], *, column_overrides: dict[str, SnowflakeType] | None = None) -> "TableSchema[RowT]"

class ColumnDef(NamedTuple):
    type: str
    nullable: bool = True
    encoder: ValueEncoder | None = None
    use_parse_json: bool = False

class SnowflakeType(NamedTuple):
    snowflake_type: str
    encoder: ValueEncoder | None = None
    use_parse_json: bool = False

ValueEncoder = Callable[[Any], Any]
```

`TableSchema` [AST:python/cocoindex/connectors/snowflake/_target.py:L101], `from_class` [SRC:python/cocoindex/connectors/snowflake/_target.py:L126] · `ColumnDef` [AST:python/cocoindex/connectors/snowflake/_target.py:L88] · `SnowflakeType` [AST:python/cocoindex/connectors/snowflake/_target.py:L68] · `ValueEncoder` [SRC:python/cocoindex/connectors/snowflake/_target.py:L52]

`RowT` is the row type, a `TypeVar` that defaults to `dict[str, Any]` [SRC:python/cocoindex/connectors/snowflake/_target.py:L97].

### Mount or declare the table

```python
async def mount_table_target(db: ContextKey[ConnectionConfig], table_name: str, table_schema: TableSchema[RowT], *, database: str | None = None, schema: str | None = None, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> TableTarget[RowT]

def declare_table_target(db: ContextKey[ConnectionConfig], table_name: str, table_schema: TableSchema[RowT], *, database: str | None = None, schema: str | None = None, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> TableTarget[RowT, coco.PendingS]

def table_target(db: ContextKey[ConnectionConfig], table_name: str, table_schema: TableSchema[RowT], *, database: str | None = None, schema: str | None = None, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> coco.TargetState[_RowHandler]

class TableTarget(Generic[RowT, coco.MaybePendingS], coco.ResolvesTo["TableTarget[RowT]"]):
    def __init__(self, provider: coco.TargetStateProvider[_RowValue, None, coco.MaybePendingS], table_schema: TableSchema[RowT]) -> None
    def declare_row(self, *, row: RowT) -> None
```

- `mount_table_target` [AST:python/cocoindex/connectors/snowflake/_target.py:L877] applies the table, then returns a target that takes rows at once. Use this one in most pipelines.
- `declare_table_target` [AST:python/cocoindex/connectors/snowflake/_target.py:L854] returns the target in the pending state (`coco.PendingS`). `declare_row` is typed for a resolved target only [SRC:python/cocoindex/connectors/snowflake/_target.py:L800].
- `table_target` [AST:python/cocoindex/connectors/snowflake/_target.py:L819] builds the `TargetState` to pass to `coco.mount_target()` yourself. `_RowHandler` is the private row handler [SRC:python/cocoindex/connectors/snowflake/_target.py:L367]; you never build it.
- `TableTarget` [AST:python/cocoindex/connectors/snowflake/_target.py:L784] has one method for you, `declare_row`. `_RowValue` is `dict[str, Any]`, column name to value [SRC:python/cocoindex/connectors/snowflake/_target.py:L50].
- `TableSchema` here is `cocoindex.connectors.snowflake.TableSchema`, and `ConnectionConfig` is `cocoindex.connectors.snowflake.ConnectionConfig`. `ContextKey` is `coco.ContextKey`.
- `target.ManagedBy` is a string enum in `cocoindex.connectorkits.target`: `SYSTEM` (`"system"`) or `USER` (`"user"`) [SRC:python/cocoindex/connectorkits/target.py:L10].

### What to know

- `table_schema` is the column definition; the keyword `schema` is the name of the Snowflake schema [SRC:python/cocoindex/connectors/snowflake/_target.py:L825]. Pass both `database` and `schema`: the connection sets neither [SRC:python/cocoindex/connectors/snowflake/_target.py:L343], and without them the table name is not qualified [SRC:python/cocoindex/connectors/snowflake/_target.py:L253].
- A missing database [SRC:python/cocoindex/connectors/snowflake/_target.py:L566] and a missing schema [SRC:python/cocoindex/connectors/snowflake/_target.py:L569] are created when the table is.
- Every name is sent in double quotes, in the case you wrote it [SRC:python/cocoindex/connectors/snowflake/_target.py:L242]. Quote the names in your own queries too: `SELECT "order_id" FROM "SALES"."PUBLIC"."ORDERS"`.
- Each upserted row is its own `MERGE` statement, not part of a bulk load [SRC:python/cocoindex/connectors/snowflake/_target.py:L412]. One batch is committed once at the end [SRC:python/cocoindex/connectors/snowflake/_target.py:L429] and rolled back on an error [SRC:python/cocoindex/connectors/snowflake/_target.py:L431].
- An encoder runs twice on each value: in `declare_row` [SRC:python/cocoindex/connectors/snowflake/_target.py:L812] and again at the write [SRC:python/cocoindex/connectors/snowflake/_target.py:L328]. Write encoders that accept their own output, such as `str`.
- For that reason a `timedelta` field fails at the write with `AttributeError`: its default encoder calls `total_seconds()` on the number it made [SRC:python/cocoindex/connectors/snowflake/_target.py:L205]. Store the seconds in a `float` field instead.
- Default types: `int` and `Decimal` are a bare `NUMBER`, with no precision or scale [SRC:python/cocoindex/connectors/snowflake/_target.py:L198]. For decimals, name the type yourself: `SnowflakeType("NUMBER(38, 10)")`. `datetime` is `TIMESTAMP_TZ` [SRC:python/cocoindex/connectors/snowflake/_target.py:L204].
- Lists, dicts, [records](connectors.md#what-they-share), unions and `ndarray` fields are `VARIANT` [SRC:python/cocoindex/connectors/snowflake/_target.py:L230], written with `PARSE_JSON` [SRC:python/cocoindex/connectors/snowflake/_target.py:L266]. An `ndarray` is stored as its `str()` text [SRC:python/cocoindex/connectors/snowflake/_target.py:L191]; use `list[float]`.
- In a column with `use_parse_json=True`, a `str` value is sent as it is, so it must already be JSON text [SRC:python/cocoindex/connectors/snowflake/_target.py:L318]. The column's `encoder` is never called [SRC:python/cocoindex/connectors/snowflake/_target.py:L317].
- Primary key values must be valid stable keys: None, bool, int, str, bytes, tuple, list, UUID or Symbol. A `date`, `Decimal` or `float` key raises `TypeError` [SRC:rust/py/src/stable_path.rs:L73].
- Put the annotation inside the optional: `Annotated[int, SnowflakeType("INTEGER")] | None`. In `Annotated[int | None, SnowflakeType("INTEGER")]` the annotation is lost [SRC:python/cocoindex/_internal/datatype.py:L259]. A field that is not optional is created `NOT NULL` [SRC:python/cocoindex/connectors/snowflake/_target.py:L549].
- On the first run, `CREATE TABLE` has no `IF NOT EXISTS`, so it fails on a table that something else made [SRC:python/cocoindex/connectors/snowflake/_target.py:L695]. For such a table pass `managed_by=ManagedBy.USER`: cocoindex then never creates or alters it [SRC:python/cocoindex/connectorkits/statediff.py:L126], and never drops it [SRC:python/cocoindex/connectorkits/statediff.py:L132].
- A primary key change drops and recreates the table; a table that you stop declaring is dropped [SRC:python/cocoindex/connectors/snowflake/_target.py:L682]. A column type change drops the column and adds it again [SRC:python/cocoindex/connectors/snowflake/_target.py:L632].
- The package imports without the extra. The `ImportError` comes the first time the connector connects [SRC:python/cocoindex/connectors/snowflake/_target.py:L338].
