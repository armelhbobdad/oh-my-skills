# Settings, Context Keys, and CLI

Contents: [Settings](#settings) · [ContextKey and ContextProvider](#contextkey-and-contextprovider) · [CLI](#cli-the-cocoindex-command) · [APP_TARGET](#app_target) · [v0.3.37 names that are gone](#v0337-names-that-are-gone)

## Settings

```python
@dataclass(init=False)
class Settings:
    db_path: os.PathLike[str] | None
    db_settings: LmdbSettings

    def __init__(
        self,
        db_path: os.PathLike[str] | None = None,
        db_settings: LmdbSettings | None = None,
        *,
        lmdb_max_dbs: int | None = None,
        lmdb_map_size: int | None = None,
        global_execution_options: None = None,   # deprecated and ignored
    ) -> None: ...

    @classmethod
    def from_env(cls, db_path: os.PathLike[str] | None = None) -> Self: ...

@dataclass
class LmdbSettings:
    max_dbs: int = 1024
    map_size: int = 0x1_0000_0000   # 4 GiB, the initial size
```
`Settings` [AST:python/cocoindex/_internal/setting.py:L59] · `from_env` [SRC:python/cocoindex/_internal/setting.py:L122] · `LmdbSettings` [AST:python/cocoindex/_internal/setting.py:L24]

- CocoIndex keeps its state in a local **LMDB** database at `db_path`. No Postgres is needed for it.
- `map_size` is not a cap: the engine doubles the memory map and tries again when a write runs out of space [SRC:python/cocoindex/_internal/setting.py:L27].
- `lmdb_max_dbs=` and `lmdb_map_size=` are the older spelling of `db_settings=LmdbSettings(...)`. Giving both raises `ValueError` [SRC:python/cocoindex/_internal/setting.py:L81]. `settings.lmdb_max_dbs` and `settings.lmdb_map_size` stay readable and writable as properties [SRC:python/cocoindex/_internal/setting.py:L96].
- `global_execution_options` accepts only `None` and does nothing [SRC:python/cocoindex/_internal/setting.py:L64].

**What `Settings.from_env(db_path=None)` reads:** `COCOINDEX_LMDB_MAX_DBS` [SRC:python/cocoindex/_internal/setting.py:L129] and `COCOINDEX_LMDB_MAP_SIZE` [SRC:python/cocoindex/_internal/setting.py:L135], both parsed as integers, and nothing else. It does **not** read `COCOINDEX_DB`.

`COCOINDEX_DB` is read by the internal `cocoindex._internal.setting.get_default_db_path()` [AST:python/cocoindex/_internal/setting.py:L12]. The default environment calls it when your lifespan leaves `db_path` unset, and raises `ValueError` if the variable is unset too [SRC:python/cocoindex/_internal/environment.py:L434]. So set `COCOINDEX_DB`, or set the path in your lifespan:

```python
@coco.lifespan
def env_lifespan(builder: coco.EnvironmentBuilder) -> Iterator[None]:
    builder.settings.db_path = pathlib.Path("./cocoindex.db")   # builder.settings comes from Settings.from_env()
    yield
```

An `Environment` you build yourself needs `db_path` in its settings: it raises `ValueError("Settings.db_path must be provided")` otherwise [SRC:python/cocoindex/_internal/environment.py:L250].

`coco.Settings` and `coco.LmdbSettings` are the only import path to use: there is no `cocoindex.setting` module.

More environment variables matter at run time: `COCOINDEX_MAX_INFLIGHT_COMPONENTS` (default 1024; `AppConfig.max_inflight_components` wins over it) [SRC:python/cocoindex/_internal/app.py:L51], `COCOINDEX_RUN_GPU_IN_SUBPROCESS` (see [component-api.md](component-api.md#runners-and-the-gpu-pool)), `COCOINDEX_NUM_GPUS` (the size of the default GPU pool) [SRC:python/cocoindex/_internal/runner.py:L7], `COCOINDEX_LOG_LEVEL` (the CLI's log level, default `WARNING`) [SRC:python/cocoindex/cli.py:L74], and `COCOINDEX_DISABLE_USAGE_TRACKING` (any value but an empty one or `0` turns the usage telemetry off) [SRC:rust/core/src/telemetry/mod.rs:L109]. Set `COCOINDEX_LOG_LEVEL` and `COCOINDEX_DISABLE_USAGE_TRACKING` in the shell, not in `.env`: the CLI reads both before it loads that file [SRC:python/cocoindex/cli.py:L641] [SRC:rust/py/src/runtime.rs:L81].

## ContextKey and ContextProvider

```python
class ContextKey(Generic[T_co]):
    def __init__(self, key: str, *, detect_change: bool = False): ...
    @property
    def detect_change(self) -> bool: ...
    @property
    def key(self) -> str: ...
```
[AST:python/cocoindex/_internal/context_keys.py:L99]

`detect_change=True` makes the value a memoization dependency: when it changes, memoized functions that read it through `coco.use_context(key)` run again. Use it for a model name, a system prompt or a schema version, not for a connection pool.

Key strings are unique per process. Reusing one raises `coco.AlreadyDeclaredError` (a `ValueError`) "Context key ... already used" when the second `ContextKey` is built [SRC:python/cocoindex/_internal/context_keys.py:L107]. Prefix them with your module (`"my_module.PG_DB"`).

```python
class ContextProvider:
    def __init__(self) -> None: ...
    def provide(self, key: ContextKey[T], value: T) -> T: ...
    def provide_with(self, key: ContextKey[T], cm: ContextManager[T]) -> T: ...
    async def provide_async_with(self, key: ContextKey[T], cm: AsyncContextManager[T]) -> T: ...
    def get(self, key: ContextKey[T] | str, t: type[T] | None = None) -> Any: ...     # three overloads; KeyError if missing
    async def aclose(self) -> None: ...
```
[AST:python/cocoindex/_internal/context_keys.py:L124] · `provide` [SRC:python/cocoindex/_internal/context_keys.py:L177] · `provide_with` [SRC:python/cocoindex/_internal/context_keys.py:L238] · `provide_async_with` [SRC:python/cocoindex/_internal/context_keys.py:L242] · `get` [SRC:python/cocoindex/_internal/context_keys.py:L254] · `aclose` [SRC:python/cocoindex/_internal/context_keys.py:L271]

The `Environment` owns its `ContextProvider`, and `EnvironmentBuilder.provide*` delegates to it. You meet it directly when you write a target sink or a `child_handler`, which receive it as their first argument, and when you construct an `Environment` yourself.

## CLI: the `cocoindex` command

```sh
cocoindex [-V|--version] [-e|--env-file PATH] [-d|--app-dir DIR] COMMAND ...

cocoindex ls   [APP_TARGET] [--db PATH]
cocoindex show [APP_TARGET] [STABLE_PATH] [--db PATH --app-name NAME] [--tree] [-l|--long] [-r|--recursive] [-p|--parents] [--fingerprints] [--target-states]
cocoindex update APP_TARGET [-L|--live] [--preview] [--select PATH]... [--full-reprocess] [--reset] [-f|--force] [-q|--quiet]
cocoindex drop APP_TARGET [-f|--force] [-q|--quiet]
cocoindex init [PROJECT_NAME] [--dir DIR]
cocoindex auth sign-in  google-drive|google-docs [CLIENT_SECRETS] [--token-path PATH]
cocoindex auth sign-out google-drive|google-docs [--token-path PATH]
```
`cli` [AST:python/cocoindex/cli.py:L637] · `ls` [AST:python/cocoindex/cli.py:L666] · `show` [AST:python/cocoindex/cli.py:L754] · `update` [AST:python/cocoindex/cli.py:L1184] · `drop` [AST:python/cocoindex/cli.py:L1298] · `init` [AST:python/cocoindex/cli.py:L1357] · script entry `cocoindex = "cocoindex.cli:cli"` [SRC:pyproject.toml:L57]

The command functions are click callbacks and internal: run them through the command line.

### Global options

- `-e` loads that `.env` file before the command runs; the path must exist. Without it, the nearest `.env` in the current directory or a parent is loaded [SRC:python/cocoindex/cli.py:L643]. A variable already set in the environment keeps its value.
- `-d DIR` only prepends `DIR` to `sys.path`, so that a **module name** can be imported from it. It does not change the working directory [SRC:python/cocoindex/cli.py:L650]. A path such as `indexer.py` is always looked up from the current directory [SRC:python/cocoindex/user_app_loader.py:L57].

### update

- Runs one catch-up update. `-L` keeps live components running after it.
- `--preview` computes the target actions and prints them without applying them. It cannot be combined with `--reset` or `--live` [SRC:python/cocoindex/cli.py:L1203] [SRC:python/cocoindex/cli.py:L1205].
- `--select PATH` runs only the component at `PATH` and those below it, and may be repeated. Write the path as `cocoindex show` prints it, quotes included: `--select '/@process_file/"docs/a.md"'`. Other components are neither run nor treated as gone [SRC:python/cocoindex/cli.py:L1178]. It cannot be combined with `--reset` [SRC:python/cocoindex/cli.py:L1207].
- `--full-reprocess` runs everything again, past every memo cache, external calls such as embeddings included. To run only one function again, bump its `version=` [SRC:python/cocoindex/cli.py:L1150].
- `--reset` drops the app's existing state first, after a confirmation that `-f` skips [SRC:python/cocoindex/cli.py:L1248].
- **Exit status 1** when a component failure went unhandled: no exception handler was registered, or every handler raised. This holds for updates and previews, also with `-q`, and not with `--live` [SRC:python/cocoindex/cli.py:L1197] [SRC:python/cocoindex/cli.py:L1274].

### show, ls, drop, init

- `show` needs `APP_TARGET`, or both `--db` and `--app-name` to read an app straight from its database [SRC:python/cocoindex/cli.py:L830]. Give a `STABLE_PATH` (after `APP_TARGET`) to see one component. `-r` adds its children and `-p` its parents; both need the path [SRC:python/cocoindex/cli.py:L777]. `-l` prints details. `--target-states` lists the tracked target states with their owners and excludes `STABLE_PATH`, `-l`, `-r` and `-p` [SRC:python/cocoindex/cli.py:L781]. `--fingerprints` prints stored fingerprints instead of readable keys.
- `ls` with `APP_TARGET` lists the module's apps by environment with their persisted status (and ignores `--db`). Without it, it lists the apps in the database at `--db`, or at `COCOINDEX_DB` [SRC:python/cocoindex/cli.py:L684].
- `drop` reverts the app's target states and clears its state, after a confirmation that `-f` skips. An app without stored state prints "Nothing to drop" [SRC:python/cocoindex/cli.py:L1323].
- `-q` on `update` and `drop` silences progress, statistics and status lines. It does not answer the confirmation prompt: use `-f` for that [SRC:python/cocoindex/cli.py:L1250].
- `init` writes `main.py`, `pyproject.toml` and `README.md` into `--dir`, else a `PROJECT_NAME` directory, else the current one, and asks before it overwrites a directory that is not empty [SRC:python/cocoindex/cli.py:L1361].

### auth (experimental)

Signs in to the Google account a connector reads or writes [SRC:python/cocoindex/cli.py:L1421]. The commands are `google-drive` [AST:python/cocoindex/cli.py:L1472] [AST:python/cocoindex/cli.py:L1495] and `google-docs` [AST:python/cocoindex/cli.py:L1511] [AST:python/cocoindex/cli.py:L1535]; they need the pip extra `google_drive` or `google_docs`.

- `CLIENT_SECRETS` is the JSON file of a Desktop-app OAuth client of your own. Without it, the sign-in uses CocoIndex's client when the release includes one [SRC:python/cocoindex/cli.py:L1475].
- `--token-path` says where the sign-in is kept. The default is `cocoindex/google_drive_token.json` (or `google_docs_token.json`) in the user's config directory [SRC:python/cocoindex/cli.py:L1469].
- `sign-out google-docs` revokes everything the OAuth client holds for the account, so a `google-drive` sign-in made with the same client ends too [SRC:python/cocoindex/cli.py:L1538].

## APP_TARGET

```sh
cocoindex update main.py                  # a .py file, from the current directory
cocoindex update my_package.indexer       # an importable module
cocoindex -d ./src update indexer         # a module imported from ./src
cocoindex update main.py:MyApp            # the app whose AppConfig.name is "MyApp"
cocoindex update main.py:MyApp@alpha      # ... in the environment named "alpha"
```

The part after `:` names an **app** (its `AppConfig.name`, which must be a Python identifier here), not a variable of the module [SRC:python/cocoindex/cli.py:L228]. Without it the module must register exactly one app; with several, the command stops and lists them [SRC:python/cocoindex/cli.py:L467]. The internal `_load_app(app_target)` does this [SRC:python/cocoindex/cli.py:L409], and `_get_persisted_app_names(env)` reads the stored names [SRC:python/cocoindex/cli.py:L235].

The CLI has no lifespan of its own. The `coco_lifespan` in `cli.py` is template text for the `main.py` that `cocoindex init` writes; it sets `db_path` to `./cocoindex.db` [SRC:python/cocoindex/cli.py:L493] [SRC:python/cocoindex/cli.py:L478].

## v0.3.37 names that are gone

- **Settings fields** `database`, `db_schema_name`, `app_namespace`, `ignore_target_drop_failures`, and the `GlobalExecutionOptions` class with its `source_max_inflight_*` fields. Use `AppConfig.max_inflight_components` to limit concurrency.
- **`ServerSettings`** and the `cocoindex server` command. The package has no query server.
- **The query-handler types** `QueryHandlerResultFields`, `QueryHandlerInfo`, `QueryInfo`, `QueryOutput` and `Flow.add_query_handler`. Query the target store with its own client.
- **`cocoindex setup`** (the first `update` creates targets) and **`cocoindex evaluate`** (`update --preview` is the nearest thing).
