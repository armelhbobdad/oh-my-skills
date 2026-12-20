# Memoization, Keys and Dependencies

What decides that a `@coco.fn(memo=True)` call is skipped: its inputs (the memo key), the logic it ran (fingerprints), and what it recorded while running. `import cocoindex as coco`. For the decorator options `memo`, `memo_key`, `version`, `deps` and `logic_tracking`, see [component-api.md](component-api.md#cocofn).

Contents: [Memo keys for your own types](#memo-keys-for-your-own-types) · [State functions](#state-functions) · [Logic dependencies](#logic-dependencies) · [Data dependencies (experimental)](#data-dependencies-experimental) · [Serialization of stored values](#serialization-of-stored-values) · [Non-existence sentinel](#non-existence-sentinel)

## Memo keys for your own types

```python
def memo_fingerprint(obj: object) -> core.Fingerprint: ...

@overload
def register_memo_type(typ: type, key_fn: _KeyFn, *, state_fn: _StateFn | None = None, stable_type_id: str | None = None) -> None: ...
@overload
def register_memo_type(typ: type, key_fn: None = None, *, state_fn: None = None, stable_type_id: str) -> None: ...

def register_memo_key_function(typ: type, key_fn: _KeyFn, *, state_fn: _StateFn | None = None) -> None: ...
def prev_type_id(module: str, qualname: str) -> str: ...

class NotMemoKeyable: ...

# private aliases of the module:
# _KeyFn = Callable[[Any], Any]          value -> what to fingerprint
# _StateFn = Callable[[Any, Any], Any]   (value, prev_state) -> MemoStateOutcome
```
`memo_fingerprint` [AST:python/cocoindex/_internal/memo_fingerprint.py:L654] · `register_memo_type` [AST:python/cocoindex/_internal/memo_fingerprint.py:L356] (implementation [SRC:python/cocoindex/_internal/memo_fingerprint.py:L375]) · `register_memo_key_function` [AST:python/cocoindex/_internal/memo_fingerprint.py:L433] · `prev_type_id` [AST:python/cocoindex/_internal/memo_fingerprint.py:L144] · `NotMemoKeyable` [AST:python/cocoindex/_internal/memo_fingerprint.py:L336] · `_KeyFn` [SRC:python/cocoindex/_internal/memo_fingerprint.py:L31] · `_StateFn` [SRC:python/cocoindex/_internal/memo_fingerprint.py:L32]

```python
coco.register_memo_type(Invoice, lambda inv: (inv.number, inv.revision))
coco.register_memo_type(Invoice, stable_type_id="billing.Invoice")   # replaces the line above, see below
```

- `register_memo_key_function(typ, key_fn, state_fn=...)` is a shortcut for `register_memo_type` without a stable type ID [SRC:python/cocoindex/_internal/memo_fingerprint.py:L439].
- **Each call replaces the whole registration of `typ`.** Leaving out `stable_type_id` clears an earlier one, and leaving out `key_fn` clears earlier key and state functions: pass everything in one call [SRC:python/cocoindex/_internal/memo_fingerprint.py:L385].
- The most specific registered base type wins, so registering a base class covers its subclasses. `object` cannot take a stable type ID [SRC:python/cocoindex/_internal/memo_fingerprint.py:L389].
- `state_fn` needs a `key_fn`, and a call with neither `key_fn` nor `stable_type_id` raises `TypeError` [SRC:python/cocoindex/_internal/memo_fingerprint.py:L399] [SRC:python/cocoindex/_internal/memo_fingerprint.py:L402].
- `stable_type_id` keeps keys stable when you move or rename a class. `prev_type_id(module, qualname)` returns a marker that reuses the automatic identity the type had before, so entries stored under the old module and name stay valid: `stable_type_id=coco.prev_type_id("old_pkg.models", "Invoice")` [SRC:python/cocoindex/_internal/memo_fingerprint.py:L145].
- Inherit from `NotMemoKeyable` when an object holds state that would make memoization wrong. Using an instance as a memo key raises `TypeError` [SRC:python/cocoindex/_internal/memo_fingerprint.py:L343].

Two related functions are **internal** (`cocoindex.__all__` does not list them, and `coco.` does not have them): `unregister_memo_type(typ: type) -> None` removes a registration [AST:python/cocoindex/_internal/memo_fingerprint.py:L465], and `register_not_memo_keyable(typ: type) -> None` does for a third-party class what `NotMemoKeyable` does for yours [AST:python/cocoindex/_internal/memo_fingerprint.py:L443]. Its docstring writes `coco.register_not_memo_keyable(...)`, which raises `AttributeError`. Import either from its module:

```python
from cocoindex._internal.memo_fingerprint import register_not_memo_keyable, unregister_memo_type
```

## State functions

A state function (`__coco_memo_state__` on a class, or the registered `state_fn`) decides at lookup time whether a stored result is still valid. It returns a `MemoStateOutcome`:

```python
class MemoStateOutcome(NamedTuple):
    state: Any                        # current state value, stored for the next run
    memo_valid: bool = False          # is the cached result still valid?
    recollect_after_run: bool = False # collect this state again after the function re-ran
```
[AST:python/cocoindex/_internal/typing.py:L71]

`recollect_after_run` is read only when the cached result is not reused. The state function is then called again after the body, with `NON_EXISTENCE`, and that second state is stored: use it when the state depends on what the function did. It works for state functions of a memoized function's arguments; a memoized **component** raises an error for it, and state functions of context values ignore it [SRC:python/cocoindex/_internal/typing.py:L89].

## Logic dependencies

`deps=` on the decorator is fixed when the function is decorated. When the value depends on the call, declare a `LogicDep` at import and record it where it is used:

```python
class LogicDep:
    def __init__(self, value: Any, /) -> None: ...

def use_logic_dep(dep: LogicDep, /) -> None: ...

@overload
def logic_propagated_to_callers(fn: Callable[P, Awaitable[R]]) -> Callable[P, Coroutine[Any, Any, R]]: ...
@overload
def logic_propagated_to_callers(fn: Callable[P, R]) -> Callable[P, R]: ...
```
`LogicDep` [AST:python/cocoindex/_internal/logic_dep.py:L29] · `use_logic_dep` [AST:python/cocoindex/_internal/logic_dep.py:L106] · `logic_propagated_to_callers` [AST:python/cocoindex/_internal/logic_propagated_to_callers.py:L144]

```python
PROMPTS = {"en": coco.LogicDep(PROMPT_EN), "fr": coco.LogicDep(PROMPT_FR)}   # module level

@coco.fn(memo=True)
async def summarize(doc: Doc) -> str:
    coco.use_logic_dep(PROMPTS[doc.lang])       # only French entries are invalidated by a new PROMPT_FR
    ...
```

- **Construct a `LogicDep` at module import.** Inside a component it raises `RuntimeError`: a dependency registered late would invalidate entries that recorded it [SRC:python/cocoindex/_internal/logic_dep.py:L57].
- `use_logic_dep` must run inside a component. A plain value raises `TypeError` [SRC:python/cocoindex/_internal/logic_dep.py:L131].
- `logic_propagated_to_callers(fn)` wraps a callback you hand down, so that its logic is recorded in every memo entry between the call site and the function that wrapped it, through `"self"` and `None` layers. The callback still needs its own `@coco.fn` for its code to be tracked [SRC:python/cocoindex/_internal/logic_propagated_to_callers.py:L153]. The wrapper is valid only while the function that made it runs; calling it later raises `RuntimeError` [SRC:python/cocoindex/_internal/logic_propagated_to_callers.py:L170].
- Adopting either one later does not invalidate entries stored before. Ship the change with a `version` bump on the memoized callers [SRC:python/cocoindex/_internal/logic_dep.py:L124].
- `coco.logic_tracked` is the deprecated former name of `logic_propagated_to_callers`: same signature, same behavior, plus a `DeprecationWarning` [AST:python/cocoindex/_internal/logic_propagated_to_callers.py:L211].

### logic_tracked (deprecated)

```python
@overload
def logic_tracked(fn: Callable[P, Awaitable[R]]) -> Callable[P, Coroutine[Any, Any, R]]: ...
@overload
def logic_tracked(fn: Callable[P, R]) -> Callable[P, R]: ...
```
[AST:python/cocoindex/_internal/logic_propagated_to_callers.py:L211]

The deprecated former name of `logic_propagated_to_callers`. It behaves the same and also emits a `DeprecationWarning` [SRC:python/cocoindex/_internal/logic_propagated_to_callers.py:L217]. It will be removed: call `coco.logic_propagated_to_callers` instead [SRC:python/cocoindex/_internal/logic_propagated_to_callers.py:L220].

## Data dependencies (experimental)

The docstrings mark this API as experimental: it may change in a later release [SRC:python/cocoindex/_internal/data_dep.py:L69].

```python
class DataDep:
    def __init__(self, name: str, /, *, validate: DataDepValidator) -> None: ...
    @property
    def name(self) -> str: ...

def use_data_dep(kind: DataDep, /, *, key: object, state: object) -> None: ...

# DataDepValidator (internal alias) = Callable[[Any, Any], MemoStateOutcome | Awaitable[MemoStateOutcome]]
```
`DataDep` [AST:python/cocoindex/_internal/data_dep.py:L66] · `use_data_dep` [AST:python/cocoindex/_internal/data_dep.py:L177] · `DataDepValidator` [SRC:python/cocoindex/_internal/data_dep.py:L42]

For data a memoized function reads on its own, such as a file it opens by path. The function records what it read and the state it saw; before a stored result is reused, `validate(key, prev_state)` says whether that state still holds.

```python
def _validate_file(key: str, prev_state: int) -> coco.MemoStateOutcome:
    mtime = os.stat(key).st_mtime_ns
    return coco.MemoStateOutcome(state=mtime, memo_valid=(mtime == prev_state))

FILE_DEP = coco.DataDep("my_app.file", validate=_validate_file)      # module level

@coco.fn(memo=True)
def load_config(name: str) -> dict:
    path = f"/etc/my_app/{name}.json"
    coco.use_data_dep(FILE_DEP, key=path, state=os.stat(path).st_mtime_ns)
    return json.loads(pathlib.Path(path).read_text())
```

- Construct the kind at module import: inside a component it raises `RuntimeError` [SRC:python/cocoindex/_internal/data_dep.py:L119].
- Annotate both parameters of `validate`: the annotations drive how the stored key and state are deserialized [SRC:python/cocoindex/_internal/data_dep.py:L80].
- `name` identifies the kind in stored entries. Renaming it invalidates every entry that recorded it [SRC:python/cocoindex/_internal/data_dep.py:L73].
- `key` and `state` are serialized at the call. Use plain values: memo-key functions are not consulted [SRC:python/cocoindex/_internal/data_dep.py:L185].
- Recording one key twice with different states makes the run store no entry, so the function runs again next time [SRC:python/cocoindex/_internal/data_dep.py:L190].
- A record is validated once per update [SRC:python/cocoindex/_internal/data_dep.py:L84].

## Serialization of stored values

```python
def unpickle_safe(cls: type) -> type: ...          # decorator: this class may be unpickled
def serialize_by_pickle(cls: type) -> type: ...    # decorator: store this type with pickle (also marks it unpickle-safe)
```
[AST:python/cocoindex/_internal/serde.py:L164] · [AST:python/cocoindex/_internal/serde.py:L187]

Memoized results and component state are stored with msgspec, with pydantic for `BaseModel` classes, and with pickle for classes decorated with `@coco.serialize_by_pickle` [SRC:python/cocoindex/_internal/api.py:L878].

## Non-existence sentinel

```python
NON_EXISTENCE = NonExistenceType()                                  # the only instance
def is_non_existence(obj: Any) -> TypeIs[NonExistenceType]: ...
```
`NonExistenceType` [AST:python/cocoindex/_internal/typing.py:L51] · `NON_EXISTENCE` [SRC:python/cocoindex/_internal/typing.py:L64] · `is_non_existence` [AST:python/cocoindex/_internal/typing.py:L67]

A state function gets `NON_EXISTENCE` as `prev_state` on a first run, and `TargetHandler.reconcile` gets it as the desired state of something no longer declared. Compare with `coco.is_non_existence(value)`: it narrows the type.
