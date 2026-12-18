# Connectors: graph databases

Three target connectors that write nodes and edges: Neo4j, FalkorDB and SurrealDB.
Each takes a `ConnectionFactory` from a `ContextKey`, mounts node tables, then mounts edge tables that name two node targets as endpoints.

Contents: [Neo4j](#neo4j--cocoindexconnectorsneo4j) · [FalkorDB](#falkordb--cocoindexconnectorsfalkordb) · [SurrealDB](#surrealdb--cocoindexconnectorssurrealdb). Which package to take, and what they share: [connectors.md](connectors.md).

## Neo4j — `cocoindex.connectors.neo4j`

Target only. Install with `pip install "cocoindex[neo4j]"`. [SRC:pyproject.toml:L109] The `ContextKey` holds a `neo4j.ConnectionFactory`, which opens the driver itself. Needs a Neo4j 5.18 or later server: older ones reject the vector index DDL. [SRC:python/cocoindex/connectors/neo4j/_target.py:L22]

```python
from collections.abc import AsyncIterator
from dataclasses import dataclass
import cocoindex as coco
from cocoindex.connectors import neo4j

KG_DB = coco.ContextKey[neo4j.ConnectionFactory]("kg_db")

@dataclass
class Person:
    name: str

@coco.lifespan
async def lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    factory = neo4j.ConnectionFactory("bolt://localhost:7687", auth=("neo4j", "cocoindex"))
    builder.provide(KG_DB, factory)
    yield
    await factory.close()

@coco.fn
async def app_main() -> None:
    schema = await neo4j.TableSchema.from_class(Person, primary_key="name")
    people = await neo4j.mount_node_target(KG_DB, "Person", schema, primary_key="name")
    tasks = await neo4j.mount_node_target(KG_DB, "Task")  # no schema: dict rows, key "id"
    assigned = await neo4j.mount_relationship_target(KG_DB, "ASSIGNED_TO", people, tasks)
    people.declare_record(row=Person(name="Ada"))
    tasks.declare_record(row={"id": 1, "title": "Write docs"})
    assigned.declare_relationship(from_id="Ada", to_id=1, record={"since": 2024})

app = coco.App("people_graph", app_main)
```

### Connect

**`ConnectionFactory`** [AST:python/cocoindex/connectors/neo4j/_target.py:L163]

```python
class ConnectionFactory:
    def __init__(self, uri: str, *, auth: tuple[str, str] | None = None, database: str = "neo4j") -> None
    @property
    def database(self) -> str
    async def acquire(self) -> _GraphHandle
    async def close(self) -> None
```

- One factory is one database. For a second database, provide a second factory under a second `ContextKey`. [SRC:python/cocoindex/connectors/neo4j/_target.py:L171] `database` must match `[A-Za-z0-9._-]+`, else `ValueError`. [SRC:python/cocoindex/connectors/neo4j/_target.py:L195]
- `acquire()` gives a handle for your own queries. `_GraphHandle` is private: it has a `database` property and `async query(cypher: str, params: dict[str, Any] | None = None) -> list[dict[str, Any]]`, which runs one statement in its own session. [SRC:python/cocoindex/connectors/neo4j/_target.py:L131]
- There is one driver per event loop, opened on first use. `close()` closes only the running loop's driver, so call it in the lifespan after `yield`. [SRC:python/cocoindex/connectors/neo4j/_target.py:L229]

### Schema

**`TableSchema`** [AST:python/cocoindex/connectors/neo4j/_target.py:L433], **`ColumnDef`** [AST:python/cocoindex/connectors/neo4j/_target.py:L411], **`Neo4jType`** [AST:python/cocoindex/connectors/neo4j/_target.py:L274], **`ValueEncoder`** [SRC:python/cocoindex/connectors/neo4j/_target.py:L266]

```python
class TableSchema(Generic[RowT]):
    columns: dict[str, ColumnDef]
    primary_key: str
    row_type: type[RowT] | None
    def __init__(self, columns: dict[str, ColumnDef], *, primary_key: str = "id", row_type: type[RowT] | None = None) -> None
    @property
    def value_field_names(self) -> list[str]  # columns other than the primary key
    @classmethod
    async def from_class(cls, record_type: type[RowT], *, primary_key: str = "id",
                         column_overrides: dict[str, Neo4jType | res_schema.VectorSchemaProvider] | None = None) -> "TableSchema[RowT]"
class ColumnDef(NamedTuple):
    type: str
    nullable: bool = True
    encoder: ValueEncoder | None = None
class Neo4jType(NamedTuple):
    neo4j_type: str
    encoder: ValueEncoder | None = None
ValueEncoder = Callable[[Any], Any]
```

- These are `cocoindex.connectors.neo4j`'s own `TableSchema`, `ColumnDef` and `ValueEncoder`. `RowT` defaults to `dict[str, Any]`. [SRC:python/cocoindex/connectors/neo4j/_target.py:L429] `from_class` takes a dataclass, a NamedTuple or a Pydantic model; anything else raises `TypeError`. [SRC:python/cocoindex/connectors/neo4j/_target.py:L479] The primary key is one field and must be in the columns, else `ValueError`. [SRC:python/cocoindex/connectors/neo4j/_target.py:L453]
- `Neo4jType` overrides one column's type and encoder: `Annotated[float, Neo4jType("STRING", encoder=str)]`, or an entry in `column_overrides`. [SRC:python/cocoindex/connectors/neo4j/_target.py:L513]
- An `ndarray` field needs a vector schema, else `ValueError`. [SRC:python/cocoindex/connectors/neo4j/_target.py:L385] `VectorSchemaProvider` is `cocoindex.resources.schema`'s protocol with one method, `__coco_vector_schema__()`. [AST:python/cocoindex/resources/schema.py:L17] A `ContextKey` whose value is a provider works too. [SRC:python/cocoindex/resources/schema.py:L35]
- `Decimal` and `UUID` are stored as strings. `bytes`, dates, times and `timedelta` go as native Bolt values. [SRC:python/cocoindex/connectors/neo4j/_target.py:L332] An `ndarray` is sent as a list. [SRC:python/cocoindex/connectors/neo4j/_target.py:L389]

### Node tables

**`mount_node_target`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1814], **`declare_node_target`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1793], **`node_target`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1778]

```python
async def mount_node_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> NodeTarget[RowT]
def declare_node_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> NodeTarget[RowT, coco.PendingS]
def node_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> coco.TargetState[_RecordHandler]
```

`table_name` is the node label. Use `mount_node_target` when you write rows. `declare_node_target` returns a pending target, for a table that is only an endpoint of relationships. [SRC:python/cocoindex/connectors/neo4j/_target.py:L1803] `node_target` returns the bare target state for `coco.mount_target`; `_RecordHandler` is the private handler of the table's records. [SRC:python/cocoindex/connectors/neo4j/_target.py:L902] `target.ManagedBy` is `cocoindex.connectorkits.target.ManagedBy`, a string enum: `SYSTEM = "system"`, `USER = "user"`. [SRC:python/cocoindex/connectorkits/target.py:L10]

**`NodeTarget`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1434]

```python
class NodeTarget(Generic[RowT, coco.MaybePendingS], coco.ResolvesTo["NodeTarget[RowT]"]):
    @property
    def table_name(self) -> str
    @property
    def primary_key(self) -> str
    def declare_record(self: NodeTarget[RowT], *, row: RowT) -> None
    declare_row = declare_record
    def declare_vector_index(self: NodeTarget[RowT], *, name: str | None = None, field: str,
                             metric: Literal["cosine", "euclidean"] = "cosine", dimension: int) -> None
```

### Relationship tables

**`mount_relationship_target`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1883], **`declare_relationship_target`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1858], **`relationship_target`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1831]

```python
async def mount_relationship_target(db: ContextKey[ConnectionFactory], table_name: str, from_table: NodeTarget[Any], to_table: NodeTarget[Any],
    table_schema: TableSchema[RowT] | None = None, *, primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> RelationshipTarget[RowT]
def declare_relationship_target(db: ContextKey[ConnectionFactory], table_name: str, from_table: NodeTarget[Any], to_table: NodeTarget[Any],
    table_schema: TableSchema[RowT] | None = None, *, primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> RelationshipTarget[RowT, coco.PendingS]
def relationship_target(db: ContextKey[ConnectionFactory], table_name: str, from_table: NodeTarget[Any], to_table: NodeTarget[Any],
    table_schema: TableSchema[RowT] | None = None, *, primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> coco.TargetState[_RecordHandler]
```

**`RelationshipTarget`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1596]

```python
class RelationshipTarget(Generic[RowT, coco.MaybePendingS], coco.ResolvesTo["RelationshipTarget[RowT]"]):
    def declare_relationship(self: RelationshipTarget[RowT], *, from_id: Any, to_id: Any, record: RowT | None = None) -> None
```

### What the calls do

- **Give a non-default key twice.** `primary_key` in the mount call must equal the schema's, else `ValueError`. [SRC:python/cocoindex/connectors/neo4j/_target.py:L1723] Without a schema, a row that lacks the key raises `ValueError`; [SRC:python/cocoindex/connectors/neo4j/_target.py:L1471] with one, a dict row that lacks it gets `None`. [SRC:python/cocoindex/connectors/neo4j/_target.py:L1482]
- **Names.** Labels, relationship types, columns and index fields must match `[a-zA-Z_][a-zA-Z0-9_]*`. [SRC:python/cocoindex/connectors/neo4j/_cypher.py:L45] A label or relationship type must also not contain `__` or end with `_`. [SRC:python/cocoindex/connectors/neo4j/_cypher.py:L72]
- **A system-managed table owns its label.** When you stop declaring it, every node with the label, or every relationship of the type, is deleted, whoever wrote it. [SRC:python/cocoindex/connectors/neo4j/_target.py:L1353] A new primary key field, or a change of the endpoint tables or their keys, deletes and rebuilds the table the same way. [SRC:python/cocoindex/connectors/neo4j/_target.py:L1071]
- **`managed_by=target.ManagedBy.USER`** skips the table's constraint and index, and never bulk-deletes. [SRC:python/cocoindex/connectorkits/statediff.py:L126] Use it for a label shared with other data. Vector indexes you declare are still created. [SRC:python/cocoindex/connectors/neo4j/_target.py:L940]
- **DDL.** A node table gets a uniqueness constraint on its key; a relationship table gets an index on its key. [SRC:python/cocoindex/connectors/neo4j/_target.py:L1339] [SRC:python/cocoindex/connectors/neo4j/_target.py:L1330] Column types are metadata only: no DDL comes from them. [SRC:python/cocoindex/connectors/neo4j/_target.py:L417] Changing a column's type or nullability only writes the rows again. [SRC:python/cocoindex/connectors/neo4j/_target.py:L1245]
- **Upserts merge.** The write is `SET n += $props`, and no statement removes a property whose column you dropped. [SRC:python/cocoindex/connectors/neo4j/_cypher.py:L127]
- **Encoders run twice**, once when the row is declared and once when it is written, so an encoder must accept its own output. [SRC:python/cocoindex/connectors/neo4j/_target.py:L1486] [SRC:python/cocoindex/connectors/neo4j/_target.py:L950]
- **Endpoint ids are not encoded.** `from_id` and `to_id` go to the query as given. [SRC:python/cocoindex/connectors/neo4j/_target.py:L707] For a `UUID` or `Decimal` key pass `str(value)`, the stored form. A missing endpoint node is created with only its key. [SRC:python/cocoindex/connectors/neo4j/_cypher.py:L185] Deleting a node also deletes its edges. [SRC:python/cocoindex/connectors/neo4j/_cypher.py:L140]
- **Edge identity.** A `record` with a non-`None` primary key names the edge. Otherwise the id comes from the two labels and ids, so there is one edge of a type per node pair. [SRC:python/cocoindex/connectors/neo4j/_target.py:L1583] Derived ids need `int` or `str` endpoints, else `TypeError`. [SRC:python/cocoindex/connectorkits/_graph_relationship_ids.py:L25] An edge whose endpoints change under the same id is moved. [SRC:python/cocoindex/connectors/neo4j/_cypher.py:L188]
- **Batches.** Order is node upserts, edge upserts, edge deletes, node deletes, across all tables of one factory. [SRC:python/cocoindex/connectors/neo4j/_target.py:L603] One transaction holds at most 1000 actions. [SRC:python/cocoindex/connectors/neo4j/_target.py:L97] Transient errors get up to 8 attempts. [SRC:python/cocoindex/connectors/neo4j/_target.py:L93]
- **Vector index.** The server-side name is `coco_vec_<label>__<field>`, not `name`; query it under that name. [SRC:python/cocoindex/connectors/neo4j/_cypher.py:L110] A field takes one index: a second `name` for it raises `ValueError`. [SRC:python/cocoindex/connectors/neo4j/_target.py:L1514] A new metric or dimension drops and recreates it. [SRC:python/cocoindex/connectors/neo4j/_target.py:L814] Relationship targets have no such method.

### Deprecated table and relation API

These emit a `DeprecationWarning`. [SRC:python/cocoindex/connectors/neo4j/_target.py:L1421] Replace `table` with `node` and `relation` with `relationship` in each name: **`TableTarget`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1524], **`RelationTarget`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1651], **`mount_table_target`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1944], **`declare_table_target`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1925], **`table_target`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1909], **`mount_relation_target`** [AST:python/cocoindex/connectors/neo4j/_target.py:L2019], **`declare_relation_target`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1989], **`relation_target`** [AST:python/cocoindex/connectors/neo4j/_target.py:L1963]

```python
class TableTarget(NodeTarget[RowT, coco.MaybePendingS], coco.ResolvesTo["TableTarget[RowT]"])  # NodeTarget's methods
class RelationTarget(Generic[RowT, coco.MaybePendingS], coco.ResolvesTo["RelationTarget[RowT]"]):
    def declare_relation(self: RelationTarget[RowT], *, from_id: Any, to_id: Any, record: RowT | None = None) -> None
async def mount_table_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> TableTarget[RowT]
def declare_table_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> TableTarget[RowT, coco.PendingS]
def table_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> coco.TargetState[_RecordHandler]
async def mount_relation_target(db: ContextKey[ConnectionFactory], table_name: str, from_table: TableTarget[Any], to_table: TableTarget[Any],
    table_schema: TableSchema[RowT] | None = None, *, primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> RelationTarget[RowT]
def declare_relation_target(db: ContextKey[ConnectionFactory], table_name: str, from_table: TableTarget[Any], to_table: TableTarget[Any],
    table_schema: TableSchema[RowT] | None = None, *, primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> RelationTarget[RowT, coco.PendingS]
def relation_target(db: ContextKey[ConnectionFactory], table_name: str, from_table: TableTarget[Any], to_table: TableTarget[Any],
    table_schema: TableSchema[RowT] | None = None, *, primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> coco.TargetState[_RecordHandler]
```

- The old API tracks its tables under a key of its own, so a plain rename is a drop plus a create. [SRC:python/cocoindex/connectors/neo4j/_target.py:L1409] To switch without losing data, first add `managed_by="user"` to the old declaration and run one update. [SRC:docs/src/content/docs/connectors/neo4j.mdx:L1103] Then replace the calls, without `managed_by="user"`, and run a second update. [SRC:docs/src/content/docs/connectors/neo4j.mdx:L1104] The old derived edge id is `{from_label}_{from_id}_{to_label}_{to_id}`, which two different pairs can share. [SRC:python/cocoindex/connectorkits/_graph_relationship_ids.py:L50]

**Internal names** — no `__all__` lists them. `from cocoindex.connectors.neo4j._target import AsyncDriver`
- `AsyncDriver`: the Neo4j driver's own `neo4j.AsyncDriver`, not a cocoindex class. [SRC:python/cocoindex/connectors/neo4j/_target.py:L60] It comes from `import neo4j as _neo4j`. [SRC:python/cocoindex/connectors/neo4j/_target.py:L51]

## FalkorDB — `cocoindex.connectors.falkordb`

Target only. Install with `pip install "cocoindex[falkordb]"`. [SRC:pyproject.toml:L108] The `ContextKey` holds a `falkordb.ConnectionFactory`, which opens the async client itself.

```python
from collections.abc import AsyncIterator
from dataclasses import dataclass
import cocoindex as coco
from cocoindex.connectors import falkordb

KG_DB = coco.ContextKey[falkordb.ConnectionFactory]("kg_db")

@dataclass
class Doc:
    path: str
    title: str

@coco.lifespan
async def lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    factory = falkordb.ConnectionFactory("falkor://localhost:6379", graph="knowledge_graph")
    builder.provide(KG_DB, factory)
    yield
    await factory.close()

@coco.fn
async def app_main() -> None:
    schema = await falkordb.TableSchema.from_class(Doc, primary_key="path")
    docs = await falkordb.mount_node_target(KG_DB, "Doc", schema, primary_key="path")
    links = await falkordb.mount_relationship_target(KG_DB, "LINKS_TO", docs, docs)
    docs.declare_record(row=Doc(path="a.md", title="A"))
    docs.declare_record(row=Doc(path="b.md", title="B"))
    links.declare_relationship(from_id="a.md", to_id="b.md")

app = coco.App("docs_graph", app_main)
```

### Connect

**`ConnectionFactory`** [AST:python/cocoindex/connectors/falkordb/_target.py:L106]

```python
class ConnectionFactory:
    def __init__(self, uri: str, *, graph: str = "default") -> None
    @property
    def graph(self) -> str
    async def acquire(self) -> Any
    async def close(self) -> None
```

- One factory is one graph. For a second graph of the same server, provide a second factory under a second `ContextKey`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L113] `graph` must match `[a-zA-Z_][a-zA-Z0-9_]*`, so a name with a hyphen raises `ValueError`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L127]
- `acquire()` returns the `falkordb` client's own async graph handle, for your own `await graph.query(cypher, params)`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L153]
- There is one client per event loop, opened on first use. `close()` closes only the running loop's client, so call it in the lifespan after `yield`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L159]

### Schema

**`TableSchema`** [AST:python/cocoindex/connectors/falkordb/_target.py:L369], **`ColumnDef`** [AST:python/cocoindex/connectors/falkordb/_target.py:L348], **`FalkorType`** [AST:python/cocoindex/connectors/falkordb/_target.py:L204], **`ValueEncoder`** [SRC:python/cocoindex/connectors/falkordb/_target.py:L196]

```python
class TableSchema(Generic[RowT]):
    columns: dict[str, ColumnDef]
    primary_key: str
    row_type: type[RowT] | None
    def __init__(self, columns: dict[str, ColumnDef], *, primary_key: str = "id", row_type: type[RowT] | None = None) -> None
    @property
    def value_field_names(self) -> list[str]  # columns other than the primary key
    @classmethod
    async def from_class(cls, record_type: type[RowT], *, primary_key: str = "id",
                         column_overrides: dict[str, FalkorType | res_schema.VectorSchemaProvider] | None = None) -> "TableSchema[RowT]"
class ColumnDef(NamedTuple):
    type: str
    nullable: bool = True
    encoder: ValueEncoder | None = None
class FalkorType(NamedTuple):
    falkor_type: str
    encoder: ValueEncoder | None = None
ValueEncoder = Callable[[Any], Any]
```

- These are `cocoindex.connectors.falkordb`'s own `TableSchema`, `ColumnDef` and `ValueEncoder`. `RowT` defaults to `dict[str, Any]`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L365] `from_class` takes a dataclass, a NamedTuple or a Pydantic model; anything else raises `TypeError`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L415] The primary key is one field and must be in the columns, else `ValueError`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L389]
- `FalkorType` overrides one column's type and encoder: `Annotated[float, FalkorType("decimal", encoder=str)]`, or an entry in `column_overrides`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L450]
- An `ndarray` field needs a vector schema, else `ValueError`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L322] `VectorSchemaProvider` is `cocoindex.resources.schema`'s protocol with one method, `__coco_vector_schema__()`. [AST:python/cocoindex/resources/schema.py:L17] A `ContextKey` whose value is a provider works too. [SRC:python/cocoindex/resources/schema.py:L35]
- `bytes` are stored as base64 text; `Decimal` and `UUID` as strings; `date`, `time` and `datetime` as ISO strings. [SRC:python/cocoindex/connectors/falkordb/_target.py:L269] An `ndarray` is sent as a list. [SRC:python/cocoindex/connectors/falkordb/_target.py:L327]

### Node tables

**`mount_node_target`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1771], **`declare_node_target`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1750], **`node_target`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1736]

```python
async def mount_node_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> NodeTarget[RowT]
def declare_node_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> NodeTarget[RowT, coco.PendingS]
def node_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> coco.TargetState[_RecordHandler]
```

`table_name` is the node label. Use `mount_node_target` when you write rows. `declare_node_target` returns a pending target, for a table that is only an endpoint of relationships. [SRC:python/cocoindex/connectors/falkordb/_target.py:L1760] `node_target` returns the bare target state for `coco.mount_target`; `_RecordHandler` is the private handler of the table's records. [SRC:python/cocoindex/connectors/falkordb/_target.py:L783] `target.ManagedBy` is `cocoindex.connectorkits.target.ManagedBy`, a string enum: `SYSTEM = "system"`, `USER = "user"`. [SRC:python/cocoindex/connectorkits/target.py:L10]

**`NodeTarget`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1392]

```python
class NodeTarget(Generic[RowT, coco.MaybePendingS], coco.ResolvesTo["NodeTarget[RowT]"]):
    @property
    def table_name(self) -> str
    @property
    def primary_key(self) -> str
    def declare_record(self: NodeTarget[RowT], *, row: RowT) -> None
    declare_row = declare_record
    def declare_vector_index(self: NodeTarget[RowT], *, name: str | None = None, field: str,
                             metric: Literal["cosine", "euclidean", "ip"] = "cosine", dimension: int) -> None
```

### Relationship tables

**`mount_relationship_target`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1839], **`declare_relationship_target`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1814], **`relationship_target`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1788]

```python
async def mount_relationship_target(db: ContextKey[ConnectionFactory], table_name: str, from_table: NodeTarget[Any], to_table: NodeTarget[Any],
    table_schema: TableSchema[RowT] | None = None, *, primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> RelationshipTarget[RowT]
def declare_relationship_target(db: ContextKey[ConnectionFactory], table_name: str, from_table: NodeTarget[Any], to_table: NodeTarget[Any],
    table_schema: TableSchema[RowT] | None = None, *, primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> RelationshipTarget[RowT, coco.PendingS]
def relationship_target(db: ContextKey[ConnectionFactory], table_name: str, from_table: NodeTarget[Any], to_table: NodeTarget[Any],
    table_schema: TableSchema[RowT] | None = None, *, primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> coco.TargetState[_RecordHandler]
```

**`RelationshipTarget`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1554]

```python
class RelationshipTarget(Generic[RowT, coco.MaybePendingS], coco.ResolvesTo["RelationshipTarget[RowT]"]):
    def declare_relationship(self: RelationshipTarget[RowT], *, from_id: Any, to_id: Any, record: RowT | None = None) -> None
```

### What the calls do

- **Give a non-default key twice.** `primary_key` in the mount call must equal the schema's, else `ValueError`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L1681] Without a schema, a row that lacks the key raises `ValueError`; [SRC:python/cocoindex/connectors/falkordb/_target.py:L1429] with one, a dict row that lacks it gets `None`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L1440]
- **Names.** Labels, relationship types, columns and index fields must match `[a-zA-Z_][a-zA-Z0-9_]*`, else `ValueError`. [SRC:python/cocoindex/connectors/falkordb/_cypher.py:L36]
- **No `timedelta` columns by default.** Encoders run twice, once when the row is declared and once when it is written. [SRC:python/cocoindex/connectors/falkordb/_target.py:L1444] [SRC:python/cocoindex/connectors/falkordb/_target.py:L831] The built-in `timedelta` encoder turns the value into an `int`, then calls `.total_seconds()` on that `int` and raises `AttributeError`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L246] Keep durations in an `int` or `float` field. An encoder of your own must accept its own output.
- **Writes are not atomic.** FalkorDB has no multi-statement transactions, so each record is its own query. [SRC:python/cocoindex/connectors/falkordb/_target.py:L502] Order is node upserts, edge upserts, edge deletes, node deletes, across all tables of one factory. [SRC:python/cocoindex/connectors/falkordb/_target.py:L535]
- **A system-managed table owns its label.** When you stop declaring it, every node with the label, or every relationship of the type, is deleted, whoever wrote it. [SRC:python/cocoindex/connectors/falkordb/_target.py:L1258] Every vector index on the label goes too. [SRC:python/cocoindex/connectors/falkordb/_target.py:L1321] A new primary key field, or a change of the endpoint tables or their keys, deletes and rebuilds the table the same way. [SRC:python/cocoindex/connectors/falkordb/_target.py:L952]
- **`managed_by=target.ManagedBy.USER`** skips the table's index and constraint, and never bulk-deletes. [SRC:python/cocoindex/connectorkits/statediff.py:L126] Use it for a label shared with other data. Vector indexes you declare are still created. [SRC:python/cocoindex/connectors/falkordb/_target.py:L821]
- **DDL is best effort.** A table gets an index and a uniqueness constraint on its key. A failure is only a debug log line, so check the graph if you rely on uniqueness. [SRC:python/cocoindex/connectors/falkordb/_target.py:L1245] Column types are metadata only: no DDL comes from them. [SRC:python/cocoindex/connectors/falkordb/_target.py:L353]
- **Upserts merge.** The write is `SET n += $props`, and no statement removes a property whose column you dropped. [SRC:python/cocoindex/connectors/falkordb/_cypher.py:L82]
- **Endpoint ids are not encoded.** `from_id` and `to_id` go to the query as given. [SRC:python/cocoindex/connectors/falkordb/_target.py:L584] For a `UUID`, `Decimal` or date key pass the stored string. A missing endpoint node is created with only its key. [SRC:python/cocoindex/connectors/falkordb/_cypher.py:L139] Deleting a node also deletes its edges. [SRC:python/cocoindex/connectors/falkordb/_cypher.py:L97]
- **Edge identity.** A `record` with a non-`None` primary key names the edge. Otherwise the id comes from the two labels and ids, so there is one edge of a type per node pair. [SRC:python/cocoindex/connectors/falkordb/_target.py:L1541] Derived ids need `int` or `str` endpoints, else `TypeError`. [SRC:python/cocoindex/connectorkits/_graph_relationship_ids.py:L25] An edge whose endpoints change under the same id is moved. [SRC:python/cocoindex/connectors/falkordb/_cypher.py:L143]
- **Vector index.** FalkorDB finds an index by label and field; `name` is only cocoindex's tracking key. [SRC:python/cocoindex/connectors/falkordb/_target.py:L647] A field takes one index: a second `name` for it raises `ValueError`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L1472] A new metric or dimension drops and recreates it. [SRC:python/cocoindex/connectors/falkordb/_target.py:L691]

### Deprecated table and relation API

These emit a `DeprecationWarning`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L1379] Replace `table` with `node` and `relation` with `relationship` in each name: **`TableTarget`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1482], **`RelationTarget`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1609], **`mount_table_target`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1900], **`declare_table_target`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1881], **`table_target`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1865], **`mount_relation_target`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1975], **`declare_relation_target`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1945], **`relation_target`** [AST:python/cocoindex/connectors/falkordb/_target.py:L1919]

```python
class TableTarget(NodeTarget[RowT, coco.MaybePendingS], coco.ResolvesTo["TableTarget[RowT]"])  # NodeTarget's methods
class RelationTarget(Generic[RowT, coco.MaybePendingS], coco.ResolvesTo["RelationTarget[RowT]"]):
    def declare_relation(self: RelationTarget[RowT], *, from_id: Any, to_id: Any, record: RowT | None = None) -> None
async def mount_table_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> TableTarget[RowT]
def declare_table_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> TableTarget[RowT, coco.PendingS]
def table_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> coco.TargetState[_RecordHandler]
async def mount_relation_target(db: ContextKey[ConnectionFactory], table_name: str, from_table: TableTarget[Any], to_table: TableTarget[Any],
    table_schema: TableSchema[RowT] | None = None, *, primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> RelationTarget[RowT]
def declare_relation_target(db: ContextKey[ConnectionFactory], table_name: str, from_table: TableTarget[Any], to_table: TableTarget[Any],
    table_schema: TableSchema[RowT] | None = None, *, primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> RelationTarget[RowT, coco.PendingS]
def relation_target(db: ContextKey[ConnectionFactory], table_name: str, from_table: TableTarget[Any], to_table: TableTarget[Any],
    table_schema: TableSchema[RowT] | None = None, *, primary_key: str = "id", managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> coco.TargetState[_RecordHandler]
```

- The old API tracks its tables under a key of its own, so a plain rename is a drop plus a create. [SRC:python/cocoindex/connectors/falkordb/_target.py:L1367] To switch without losing data, first add `managed_by="user"` to the old declaration and run one update. [SRC:docs/src/content/docs/connectors/falkordb.mdx:L1039] Then replace the calls, without `managed_by="user"`, and run a second update. [SRC:docs/src/content/docs/connectors/falkordb.mdx:L1040]
- Its derived edge id is `{from_label}_{from_id}_{to_label}_{to_id}`, which two different pairs can share. [SRC:python/cocoindex/connectorkits/_graph_relationship_ids.py:L50]

**Internal names** — no `__all__` lists them. `from cocoindex.connectors.falkordb._target import AsyncFalkorDB, AsyncGraph`

- `AsyncFalkorDB`: the `falkordb` driver's own async client class, `falkordb.asyncio.FalkorDB`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L60] It comes from `import falkordb.asyncio as _falkordb_asyncio`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L49]
- `AsyncGraph`: a name for the driver's async graph handle, which `ConnectionFactory.acquire()` returns. At runtime it is only `typing.Any`, so do not use it in `isinstance`. [SRC:python/cocoindex/connectors/falkordb/_target.py:L61]

## SurrealDB — `cocoindex.connectors.surrealdb`

Target only. Install with `pip install "cocoindex[surrealdb]"`. [SRC:pyproject.toml:L86] The `ContextKey` holds a `surrealdb.ConnectionFactory`, which opens and signs in the connection itself. It writes normal tables and relation (edge) tables. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L11]

```python
from collections.abc import AsyncIterator
from dataclasses import dataclass
import cocoindex as coco
from cocoindex.connectors import surrealdb

SURREAL_DB = coco.ContextKey[surrealdb.ConnectionFactory]("surreal_db")

@dataclass
class Person:
    id: str
    name: str

@coco.lifespan
async def lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    factory = surrealdb.ConnectionFactory("ws://localhost:8000/rpc", namespace="test", database="test",
                                          credentials={"username": "root", "password": "root"})
    builder.provide(SURREAL_DB, factory)
    yield
    await factory.close()

@coco.fn
async def app_main() -> None:
    people = await surrealdb.mount_table_target(SURREAL_DB, "person", await surrealdb.TableSchema.from_class(Person))
    posts = await surrealdb.mount_table_target(SURREAL_DB, "post")  # no schema: SCHEMALESS, dict rows
    likes = await surrealdb.mount_relation_target(SURREAL_DB, "likes", people, posts)
    people.declare_record(row=Person(id="ada", name="Ada"))
    posts.declare_record(row={"id": 1, "title": "Hello"})
    likes.declare_relation(from_id="ada", to_id=1, record={"stars": 5})

app = coco.App("social_graph", app_main)
```

### Connect

**`ConnectionFactory`** [AST:python/cocoindex/connectors/surrealdb/_target.py:L146]

```python
class ConnectionFactory:
    def __init__(self, url: str, *, namespace: str, database: str, credentials: dict[str, str] | None = None) -> None
    async def acquire(self) -> AsyncSurreal
    async def close(self) -> None
```

- `namespace` and `database` are required. Without `credentials` the connection does not sign in. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L200]
- `acquire()` returns the `surrealdb` SDK's own connection, for your own queries. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L194]
- There is one connection per event loop, opened on first use. `close()` closes only the running loop's connection, so call it in the lifespan after `yield`. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L209]

### Schema

**`TableSchema`** [AST:python/cocoindex/connectors/surrealdb/_target.py:L465], **`ColumnDef`** [AST:python/cocoindex/connectors/surrealdb/_target.py:L446], **`SurrealType`** [AST:python/cocoindex/connectors/surrealdb/_target.py:L260], **`ValueEncoder`** [SRC:python/cocoindex/connectors/surrealdb/_target.py:L252]

```python
class TableSchema(Generic[RowT]):
    columns: dict[str, ColumnDef]
    row_type: type[RowT] | None
    def __init__(self, columns: dict[str, ColumnDef], *, row_type: type[RowT] | None = None) -> None
    @classmethod
    async def from_class(cls, record_type: type[RowT], *,
                         column_overrides: dict[str, SurrealType | res_schema.VectorSchemaProvider] | None = None) -> "TableSchema[RowT]"
class ColumnDef(NamedTuple):
    type: str  # a SurrealDB type, such as "string" or "array<float, 384>"
    nullable: bool = True
    encoder: ValueEncoder | None = None
class SurrealType(NamedTuple):
    surreal_type: str
    encoder: ValueEncoder | None = None
ValueEncoder = Callable[[Any], Any]
```

- These are `cocoindex.connectors.surrealdb`'s own `TableSchema`, `ColumnDef` and `ValueEncoder`. `RowT` defaults to `dict[str, Any]`. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L461] There is no `primary_key` argument: the key is always the `id` field. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L1335]
- `from_class` takes a dataclass, a NamedTuple or a Pydantic model; anything else raises `TypeError`. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L512]
- `SurrealType` overrides one column's type and encoder: `Annotated[float, SurrealType("decimal")]`, or an entry in `column_overrides`. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L552]
- An `ndarray` field needs a vector schema, else `ValueError`. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L417] It becomes `array<float, N>`. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L422] `VectorSchemaProvider` is `cocoindex.resources.schema`'s protocol with one method, `__coco_vector_schema__()`. [AST:python/cocoindex/resources/schema.py:L17] A `ContextKey` whose value is a provider works too. [SRC:python/cocoindex/resources/schema.py:L35]
- Values arrive typed: `Decimal`, `UUID`, `bytes`, `datetime` and `timedelta` are not turned into strings. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L292] A `date` is stored as midnight UTC, [SRC:python/cocoindex/connectors/surrealdb/_target.py:L305] and a `time` as an ISO string. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L308]

### Tables

**`mount_table_target`** [AST:python/cocoindex/connectors/surrealdb/_target.py:L1579], **`declare_table_target`** [AST:python/cocoindex/connectors/surrealdb/_target.py:L1565], **`table_target`** [AST:python/cocoindex/connectors/surrealdb/_target.py:L1545]

```python
async def mount_table_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> TableTarget[RowT]
def declare_table_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> TableTarget[RowT, coco.PendingS]
def table_target(db: ContextKey[ConnectionFactory], table_name: str, table_schema: TableSchema[RowT] | None = None, *,
    managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> coco.TargetState[_RecordHandler]
```

Use `mount_table_target` when you write records. `declare_table_target` returns a pending target; `await coco.use_mount(surrealdb.declare_table_target, SURREAL_DB, "person")` resolves it. [SRC:python/cocoindex/_internal/api.py:L263] `table_target` returns the bare target state for `coco.mount_target`; `_RecordHandler` is the private handler of the table's records. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L829] `target.ManagedBy` is `cocoindex.connectorkits.target.ManagedBy`, a string enum: `SYSTEM = "system"`, `USER = "user"`. [SRC:python/cocoindex/connectorkits/target.py:L10]

**`TableTarget`** [AST:python/cocoindex/connectors/surrealdb/_target.py:L1309]

```python
class TableTarget(Generic[RowT, coco.MaybePendingS], coco.ResolvesTo["TableTarget[RowT]"]):
    @property
    def table_name(self) -> str
    def declare_record(self: TableTarget[RowT], *, row: RowT) -> None
    declare_row = declare_record
    def declare_fields(self: TableTarget[RowT], *, id: Any, group: str, fields: dict[str, Any]) -> None
    def declare_vector_index(self: TableTarget[RowT], *, name: str | None = None, field: str,
                             metric: Literal["cosine", "euclidean", "manhattan"] = "cosine", method: Literal["hnsw"] = "hnsw",
                             dimension: int | None = None, vector_type: Literal["f32", "f64", "i16", "i32", "i64"] = "f32") -> None
```

### Relation tables

**`mount_relation_target`** [AST:python/cocoindex/connectors/surrealdb/_target.py:L1646], **`declare_relation_target`** [AST:python/cocoindex/connectors/surrealdb/_target.py:L1621], **`relation_target`** [AST:python/cocoindex/connectors/surrealdb/_target.py:L1593]

```python
async def mount_relation_target(db: ContextKey[ConnectionFactory], table_name: str,
    from_table: TableTarget[Any] | Collection[TableTarget[Any]], to_table: TableTarget[Any] | Collection[TableTarget[Any]],
    table_schema: TableSchema[RowT] | None = None, *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> RelationTarget[RowT]
def declare_relation_target(db: ContextKey[ConnectionFactory], table_name: str,
    from_table: TableTarget[Any] | Collection[TableTarget[Any]], to_table: TableTarget[Any] | Collection[TableTarget[Any]],
    table_schema: TableSchema[RowT] | None = None, *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> RelationTarget[RowT, coco.PendingS]
def relation_target(db: ContextKey[ConnectionFactory], table_name: str,
    from_table: TableTarget[Any] | Collection[TableTarget[Any]], to_table: TableTarget[Any] | Collection[TableTarget[Any]],
    table_schema: TableSchema[RowT] | None = None, *, managed_by: target.ManagedBy = target.ManagedBy.SYSTEM) -> coco.TargetState[_RecordHandler]
```

**`RelationTarget`** [AST:python/cocoindex/connectors/surrealdb/_target.py:L1415]

```python
class RelationTarget(Generic[RowT, coco.MaybePendingS], coco.ResolvesTo["RelationTarget[RowT]"]):
    def declare_relation(self: RelationTarget[RowT], *, from_id: Any, to_id: Any, record: RowT | None = None,
                         from_table: TableTarget[Any] | None = None, to_table: TableTarget[Any] | None = None) -> None
```

### What the calls do

- **Schema mode.** With a `table_schema` the table is `SCHEMAFULL`; without one it is `SCHEMALESS`. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L1233] A nullable column becomes `option<type>`, and `ColumnDef` is nullable unless you say otherwise. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L1253]
- **Record ids.** Every row needs `id`. Without a schema a missing one raises `KeyError`; [SRC:python/cocoindex/connectors/surrealdb/_target.py:L1335] with a schema, a dict row that lacks it gets `None` as its id. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L1366] A tuple or list id becomes an array id. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L97]
- **Names.** Tables, columns, fields and indexes must match `[a-zA-Z_][a-zA-Z0-9_]*`, else `ValueError`. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L80] Normal and relation tables share one key space, so give them different names. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L1300]
- **Dropping.** When you stop declaring a system-managed table, it is removed with `REMOVE TABLE`, rows included. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L1209] Adding or removing the schema, or changing the `id` type or the endpoint tables, removes and recreates it. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L1002] Other column changes run `DEFINE FIELD` or `REMOVE FIELD` in place. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L1265]
- **`managed_by=target.ManagedBy.USER`** runs no table DDL, neither create nor remove. [SRC:python/cocoindex/connectorkits/statediff.py:L126] Vector indexes you declare are still created. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L856]
- **`declare_record` merges.** It writes `UPSERT ... MERGE`, so fields other writers own stay. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L598] A field you stop declaring is unset. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L929]
- **`declare_fields`** adds one owner's fields to a record that already exists; `group` names the owner. If the record is missing, the write raises. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L601] When the declaration goes away, only those fields are unset. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L965]
- **Relations are replaced whole**, with `DELETE` then `RELATE`. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L606] Without an `id` in `record`, the id comes from the two endpoints, so there is one edge per pair in each relation table. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L1514]
- **Several endpoint tables.** If you mounted with a collection of more than one table, pass `from_table` or `to_table` to each `declare_relation`, else `ValueError`. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L1463] [SRC:python/cocoindex/connectors/surrealdb/_target.py:L1474]
- **Vector index.** `dimension` is required although its default is `None`; leaving it out raises `ValueError`. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L1395] The default name is `idx_<table>__<field>`. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L1392]
- **Batches.** Actions go in transactions of at most 500, endpoints before relations, across all tables of one factory. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L590] [SRC:python/cocoindex/connectors/surrealdb/_target.py:L655] A conflict gets up to 5 attempts; any other statement error rolls that transaction back and raises. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L591] [SRC:python/cocoindex/connectors/surrealdb/_target.py:L632]

**Internal names** — no `__all__` lists them. `from cocoindex.connectors.surrealdb._target import AsyncSurreal, RecordID`

- `AsyncSurreal`: the `surrealdb` SDK's own async connection factory, called with the URL. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L53] [SRC:python/cocoindex/connectors/surrealdb/_target.py:L197]
- `RecordID`: the `surrealdb` SDK's own record id class. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L54] Both come from `import surrealdb as _surrealdb`. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L41] Pass plain ids to the target methods; the connector builds the `RecordID`. [SRC:python/cocoindex/connectors/surrealdb/_target.py:L99]
