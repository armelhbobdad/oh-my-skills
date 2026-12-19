# Ops — `cocoindex.ops.*`

Ready-made operations: text splitting, structural code search, embeddings, transcription and entity resolution. They replace v0.3.37's `cocoindex.functions.*`.

Contents: [Text](#text--cocoindexopstext) · [Code](#code--cocoindexopscode) · [Sentence Transformers](#sentence-transformers--cocoindexopssentence_transformers) · [LiteLLM](#litellm--cocoindexopslitellm) · [Entity resolution](#entity-resolution--cocoindexopsentity_resolution)

Import each module by its path, such as `from cocoindex.ops.text import RecursiveSplitter`. `cocoindex/ops/__init__.py` lists four modules, `code`, `litellm`, `sentence_transformers` and `text` [SRC:python/cocoindex/ops/__init__.py:L7]. It leaves out the `entity_resolution` sub-package, which you import as `cocoindex.ops.entity_resolution` [SRC:python/cocoindex/ops/entity_resolution/__init__.py:L1].

| Module | pip extra |
|---|---|
| `text`, `code` | none |
| `sentence_transformers` | `cocoindex[sentence_transformers]` [SRC:pyproject.toml:L78] |
| `litellm` | `cocoindex[litellm]` [SRC:pyproject.toml:L77] |
| `entity_resolution` | `cocoindex[entity_resolution]` (faiss) [SRC:pyproject.toml:L113] |
| `entity_resolution.llm_resolver` | `cocoindex[entity_resolution_llm]` (adds instructor and litellm) [SRC:pyproject.toml:L114] |

## Text — `cocoindex.ops.text`

Public: `detect_code_language`, `SeparatorSplitter`, `CustomLanguageConfig`, `RecursiveSplitter`.

### detect_code_language

```python
def detect_code_language(*, filename: str) -> str | None: ...
```
[AST:python/cocoindex/ops/text.py:L20]

```python
detect_code_language(filename="main.py")    # 'python'
detect_code_language(filename="test.rs")    # 'rust'
detect_code_language(filename="x.xyz")      # None
```

Replaces v0.3.37's `cocoindex.functions.DetectProgrammingLanguage`.

### SeparatorSplitter

Regex-based splitter. Build it once and reuse it. [AST:python/cocoindex/ops/text.py:L40]

```python
class SeparatorSplitter:
    def __init__(
        self,
        separators_regex: list[str],
        *,
        keep_separator: Literal["left", "right"] | None = None,
        include_empty: bool = False,
        trim: bool = True,
    ) -> None: ...
    def split(self, text: str) -> list[Chunk]: ...
```

```python
splitter = SeparatorSplitter([r"\n\n+"])
chunks = splitter.split("Para1\n\nPara2\n\nPara3")
```

Replaces v0.3.37's `cocoindex.functions.SplitBySeparators`.

### RecursiveSplitter

Splits along syntax boundaries, with tree-sitter for the languages it knows and regex rules for your own. [AST:python/cocoindex/ops/text.py:L121]

```python
class RecursiveSplitter:
    def __init__(self, *, custom_languages: list[CustomLanguageConfig] | None = None) -> None: ...
    def split(
        self,
        text: str | CodeSource,               # CodeSource from cocoindex.ops.code
        chunk_size: int,                      # bytes
        *,
        min_chunk_size: int | None = None,    # bytes; defaults to chunk_size / 2
        chunk_overlap: int | None = None,     # bytes
        language: str | None = None,          # "python", ".rs", "markdown", ...
    ) -> list[Chunk]: ...
```
`split` [SRC:python/cocoindex/ops/text.py:L155]

```python
splitter = RecursiveSplitter()
chunks = splitter.split(text, chunk_size=2000, chunk_overlap=500, language="markdown")
# chunks: list[cocoindex.resources.chunk.Chunk], see resources.md
```

- Sizes are in **bytes**, not characters. `min_chunk_size` is a soft floor: a chunk may be smaller where that avoids a worse split point [SRC:python/cocoindex/ops/text.py:L171].
- A `CodeSource` is parsed once and shared with the calls of `cocoindex.ops.code`. It carries its own language, so passing `language` with it raises `ValueError` [SRC:python/cocoindex/ops/text.py:L178].

Replaces v0.3.37's `cocoindex.functions.SplitRecursively`. The result is a list of `cocoindex.resources.chunk.Chunk` (`text`, `start`, `end`).

### CustomLanguageConfig

```python
class CustomLanguageConfig:
    def __init__(self, language_name: str, separators_regex: list[str], aliases: list[str] | None = None) -> None: ...
```
[AST:python/cocoindex/ops/text.py:L88]

```python
config = CustomLanguageConfig(language_name="myformat", separators_regex=[r"---", r"\n\n+"], aliases=["mf", ".mf"])
splitter = RecursiveSplitter(custom_languages=[config])
chunks = splitter.split("A---B---C", chunk_size=10, language="myformat")
```

## Code — `cocoindex.ops.code`

Structural code search by example over a source that is parsed at most once. Public: `CodeSource`, `CodePattern`, `CodeMatch`, `FileMatch`, `match_code`, `index_terms`, `render_match` [SRC:python/cocoindex/ops/code.py:L11].

```python
class CodeSource:
    def __init__(self, text: str, language: str | None = None) -> None: ...   # never parses, never raises
    # properties: text, language

class CodePattern:
    def __init__(self, pattern: str, language: str, *, min_len: int = 3) -> None: ...
    @property
    def language(self) -> str: ...
    def might_match(self, source: str) -> bool: ...                        # cheap check without a parse; False is certain
    def match_source(self, source: str | CodeSource) -> list[CodeMatch]: ...
    def match_file(self, path: str) -> FileMatch | None: ...               # None when nothing matches, or the file is not UTF-8

@dataclass(frozen=True, slots=True)
class CodeMatch:
    kind: str                              # tree-sitter node kind
    chunks: list[Chunk]                    # the matched region
    captures: dict[str, list[Chunk]]       # metavariable name -> captured region

@dataclass(frozen=True, slots=True)
class FileMatch:
    path: str
    source: CodeSource                     # already parsed
    matches: list[CodeMatch]               # at least one

def match_code(pattern: str, source: str | CodeSource, language: str | None = None) -> list[CodeMatch]: ...
def index_terms(source: str | CodeSource, language: str | None = None, min_len: int = 3) -> list[str]: ...
def render_match(source: CodeSource, match: CodeMatch) -> SourceView: ...
```
`CodeSource` [AST:python/cocoindex/ops/code.py:L30] · `CodePattern` [AST:python/cocoindex/ops/code.py:L115] · `CodeMatch` [AST:python/cocoindex/ops/code.py:L95] · `FileMatch` [AST:python/cocoindex/ops/code.py:L179] · `match_code` [AST:python/cocoindex/ops/code.py:L207] · `index_terms` [AST:python/cocoindex/ops/code.py:L223] · `render_match` [AST:python/cocoindex/ops/code.py:L270]

```python
from cocoindex.ops.code import CodePattern, CodeSource, render_match

pattern = CodePattern(r"def \NAME(\(ARGS*\)):", language="python")    # raw string: \ marks a metavariable
found = pattern.match_file("app.py")
if found is not None:
    for m in found.matches:
        print(m.captures["NAME"][0].text, m.chunks[0].start.line)
        print(render_match(found.source, m).text)                     # the match with the heads of its enclosing scopes
```

- Metavariables use a backslash: `\NAME` captures one node, `\(ARGS*\)` captures several [SRC:python/cocoindex/ops/code.py:L8].
- Build a `CodePattern` once and reuse it: `match_code` compiles the pattern at every call [SRC:python/cocoindex/ops/code.py:L214].
- With a `str` source, `match_code` and `index_terms` need `language`; with a `CodeSource`, leave it out. `index_terms` raises `ValueError` for a language tree-sitter does not know [SRC:python/cocoindex/ops/code.py:L232].
- `SourceView` is in [resources.md](resources.md#view--cocoindexresourcesview).
- Deprecated: `CodeAst` (now an alias of `CodeSource`) [SRC:python/cocoindex/ops/code.py:L329], `CodeSource.source` (use `.text`) and `FileMatch.ast` (use `.source`).

## Sentence Transformers — `cocoindex.ops.sentence_transformers`

```python
class SentenceTransformerEmbedder(VectorSchemaProvider):
    def __init__(
        self,
        model_name_or_path: str,
        *,
        device: str | None = None,            # "cuda", "cpu", or None for auto
        trust_remote_code: bool = False,
    ) -> None: ...

    async def embed(
        self,
        text: str,
        prompt_name: str | None = None,       # prompt of instruction-following models (query or document)
        normalize_embeddings: bool = True,    # unit length, for cosine similarity
    ) -> NDArray[np.float32]: ...
    async def dimension(self) -> int: ...
    async def __coco_vector_schema__(self) -> VectorSchema: ...
```
[AST:python/cocoindex/ops/sentence_transformers.py:L53] · `embed` [SRC:python/cocoindex/ops/sentence_transformers.py:L168] · `dimension` [SRC:python/cocoindex/ops/sentence_transformers.py:L206]

- `embed` is memoized [SRC:python/cocoindex/ops/sentence_transformers.py:L167]. Concurrent calls run in batches of up to 64 on `coco.GPU` [SRC:python/cocoindex/ops/sentence_transformers.py:L122]. Calls with different `prompt_name` or `normalize_embeddings` go to separate batches, so pass them the same way everywhere.
- A batch that runs out of memory is halved and tried again [SRC:python/cocoindex/ops/sentence_transformers.py:L161].
- `dimension` is written as a sync method but decorated with `as_async`: await it [SRC:python/cocoindex/ops/sentence_transformers.py:L205].
- The class implements `VectorSchemaProvider`, so connectors read the vector size from it.

Replaces v0.3.37's `cocoindex.functions.SentenceTransformerEmbed`.

```python
EMBEDDER = coco.ContextKey[SentenceTransformerEmbedder]("embedder", detect_change=True)

@coco.lifespan
async def env_lifespan(builder: coco.EnvironmentBuilder) -> AsyncIterator[None]:
    builder.provide(EMBEDDER, SentenceTransformerEmbedder("sentence-transformers/all-MiniLM-L6-v2"))
    yield

@dataclass
class DocEmbedding:
    text: str
    embedding: Annotated[NDArray, EMBEDDER]   # the vector schema comes from the ContextKey
```

## LiteLLM — `cocoindex.ops.litellm`

Public: `LiteLLMEmbedder`, `LiteLLMTranscriber`, and `litellm`, the library itself re-exported [SRC:python/cocoindex/ops/litellm.py:L13].

### LiteLLMEmbedder

```python
class LiteLLMEmbedder(VectorSchemaProvider):
    def __init__(
        self,
        model: str,
        *,
        max_inflight_requests: int | None = None,    # None: no cap
        timeout: timedelta | float | None = None,    # None: 10 minutes; a number is seconds
        **kwargs: Any,                               # to every litellm.aembedding call
    ) -> None: ...
    async def embed(self, text: str, input_type: str | None = None) -> NDArray[np.float32]: ...
    async def __coco_vector_schema__(self) -> VectorSchema: ...   # embeds "hello" once to learn the size
```
[AST:python/cocoindex/ops/litellm.py:L344] · `embed` [SRC:python/cocoindex/ops/litellm.py:L574]

```python
LiteLLMEmbedder("text-embedding-ada-002")                            # OpenAI
LiteLLMEmbedder("azure/<deployment-id>", api_key=..., api_base=...)  # Azure OpenAI
LiteLLMEmbedder("vertex_ai/textembedding-gecko")                     # Vertex AI
LiteLLMEmbedder("voyage/voyage-3", api_key=...)                      # Voyage
LiteLLMEmbedder("cohere/embed-english-v3.0", api_key=...)            # Cohere
```

- `embed` is memoized, and concurrent calls go out in batches of up to 64 [SRC:python/cocoindex/ops/litellm.py:L530]. A failed batch is halved and tried again, except after a timeout or a credential or model error [SRC:python/cocoindex/ops/litellm.py:L568].
- `timeout` bounds a request end to end, retries with backoff included, and expiry raises `coco.DeadlineExceededError`. LiteLLM's own `timeout` is not forwarded [SRC:python/cocoindex/ops/litellm.py:L365].
- `max_inflight_requests` caps the open requests of this instance, for endpoints that answer bursts with 429; a value below 1 raises `ValueError` [SRC:python/cocoindex/ops/litellm.py:L399].
- `**kwargs` takes `api_key`, `api_base`, `api_version`, `dimensions` and so on. For models that tell queries from documents, pass `input_type` to `embed` on each call.

Replaces v0.3.37's `cocoindex.functions.EmbedText` and, for embeddings, its provider config classes.

### LiteLLMTranscriber

```python
class LiteLLMTranscriber:
    def __init__(self, model: str, *, timeout: timedelta | float | None = None, **kwargs: Any) -> None: ...
    async def transcribe(self, file: FileLike[Any], **kwargs: Any) -> str: ...
```
[AST:python/cocoindex/ops/litellm.py:L612] · `transcribe` [SRC:python/cocoindex/ops/litellm.py:L653]

```python
transcriber = LiteLLMTranscriber("whisper-1")
text = await transcriber.transcribe(audio_file)      # any FileLike, such as a localfs.File
```

`transcribe` is memoized. `timeout` belongs to the constructor (default 10 minutes): passing it to `transcribe` raises `TypeError` [SRC:python/cocoindex/ops/litellm.py:L679].

### LLM extraction

v0.3.37's `cocoindex.functions.ExtractByLlm` has **no built-in replacement**: no op in `cocoindex.ops` extracts with an LLM. Call LiteLLM yourself in a memoized function and name the model and prompt in `deps=`, as `examples/hn_trending_topics` does [SRC:examples/hn_trending_topics/main.py:L109]:

```python
@coco.fn(memo=True, deps={"model": LLM_MODEL, "prompt": PROMPT})
async def extract_topics(text: str) -> list[str]:
    response = await litellm.acompletion(model=LLM_MODEL, messages=[...])
    ...
```

## Entity Resolution — `cocoindex.ops.entity_resolution`

Maps raw names to canonical ones: embeddings find candidates, and a pair resolver decides. Public: the names below [SRC:python/cocoindex/ops/entity_resolution/__init__.py:L24].

```python
async def resolve_entities(
    entities: Iterable[str],
    *,
    embedder: Embedder,                                            # cocoindex.resources.embedder
    resolve_pair: PairResolver,
    is_existing_canonical: Callable[[str], bool] | None = None,
    existing_policy: ExistingCanonicalPolicy = ExistingCanonicalPolicy.PINNED,
    on_resolution: Callable[[ResolutionEvent], None] | None = None,
    max_distance: float = 0.3,
    top_n: int = 5,
) -> ResolvedEntities: ...

class ResolvedEntities:
    def canonical_of(self, name: str) -> str: ...        # KeyError for an unknown name
    def canonicals(self) -> set[str]: ...
    def groups(self) -> dict[str, set[str]]: ...         # canonical -> every name that resolves to it
    def to_dict(self) -> dict[str, str | None]: ...      # None marks a canonical name
    # also iterable, len(), and `in`

@runtime_checkable
class PairResolver(Protocol):
    async def __call__(self, entity: str, candidates: list[str]) -> PairDecision: ...

@dataclass(frozen=True, slots=True)
class PairDecision:
    matched: str | None = None                           # must be one of the candidates
    canonical: CanonicalSide = CanonicalSide.MATCHED

class CanonicalSide(StrEnum):            NEW = "new"; MATCHED = "matched"
class ExistingCanonicalPolicy(StrEnum):  PINNED = "pinned"; PREFERRED = "preferred"

@dataclass(frozen=True, slots=True)
class ResolutionEvent:
    entity: str
    canonical: str
    candidates: list[str]
    decision: PairDecision | None = None
    repointed: str | None = None
    seeded: bool = False
```
`resolve_entities` [AST:python/cocoindex/ops/entity_resolution/__init__.py:L491] · `ResolvedEntities` [AST:python/cocoindex/ops/entity_resolution/__init__.py:L125] · `PairResolver` [AST:python/cocoindex/ops/entity_resolution/__init__.py:L101] · `PairDecision` [AST:python/cocoindex/ops/entity_resolution/__init__.py:L46] · `CanonicalSide` [AST:python/cocoindex/ops/entity_resolution/__init__.py:L35] · `ExistingCanonicalPolicy` [AST:python/cocoindex/ops/entity_resolution/__init__.py:L57] · `ResolutionEvent` [AST:python/cocoindex/ops/entity_resolution/__init__.py:L70]

- A resolver that returns a `matched` outside `candidates` makes `resolve_entities` raise `ValueError` [SRC:python/cocoindex/ops/entity_resolution/__init__.py:L107].
- Groups of unrelated entities are resolved in parallel, so a resolver may be called concurrently [SRC:python/cocoindex/ops/entity_resolution/__init__.py:L110].
- `PINNED` keeps each existing canonical as it is: two of them never merge, and the resolver is not asked about them. `PREFERRED` always asks the resolver and uses the existing status to settle which side wins [SRC:python/cocoindex/ops/entity_resolution/__init__.py:L66].
- `on_resolution` is called once per entity after all of them are resolved [SRC:python/cocoindex/ops/entity_resolution/__init__.py:L72].

### LlmPairResolver

A resolver that asks an LLM, through `instructor` and `litellm`. It is the one public name of its module.

```python
from cocoindex.ops import entity_resolution as er
from cocoindex.ops.entity_resolution.llm_resolver import LlmPairResolver

class LlmPairResolver:
    def __init__(self, *, model: str, entity_type: str | None = None,
                 extra_guidance: str | None = None, retries: int = 2) -> None: ...
    async def __call__(self, entity: str, candidates: list[str]) -> PairDecision: ...   # memoized

resolver = LlmPairResolver(model="openai/gpt-4o-mini", entity_type="person")
resolved = await er.resolve_entities(names, embedder=embedder, resolve_pair=resolver)
canonical = resolved.canonical_of("J. Smith")
```
[AST:python/cocoindex/ops/entity_resolution/llm_resolver.py:L56] · `retries` [SRC:python/cocoindex/ops/entity_resolution/llm_resolver.py:L72] · `__call__` [SRC:python/cocoindex/ops/entity_resolution/llm_resolver.py:L94]

`retries` is how often it asks again when the model names something outside the candidate list. The default is 2, and when the retries run out the answer is "no match" [SRC:python/cocoindex/ops/entity_resolution/llm_resolver.py:L142].
