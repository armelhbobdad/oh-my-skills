---
workflowType: 'test-skill'
skillName: 'oms-cognee'
skillDir: '/home/armel/Projects/OSS/oms-wt-w6/skills/oms-cognee/1.6.2/oms-cognee'
runId: '20261216T115006Z-5b076bc7'
testMode: 'naive'
forgeTier: 'Deep'
hardGate: 'passed'
testResult: 'pass'
score: '99%'
threshold: '80%'
thresholdSource: 'bundled default (80%)'
analysisConfidence: 'full'
docsOnly: false
toolingStatus: 'ok'
workspaceDrift: 'ok'
health_check_dispatched: true
testDate: '2026-12-16T11:50:06Z'
stepsCompleted: ['init', 'detect-mode', 'coverage-check', 'coherence-check', 'external-validators', 'hard-gate', 'score', 'report']
nextWorkflow: 'export-skill'
---

# Test Report: oms-cognee

<!--
Each stage writes its section in place of the heading below that it owns and
the placeholder comment under that heading, so every heading occurs once.
Before the result files are written, report.md §4c checks that each heading
occurs exactly once, that no placeholder comment is left and that the title
above names the skill (init.md §6c fills it): a stage that skipped its
section stops the run there. Do not change the title line, and do not
reorder or delete the headings or their placeholder comments.

Heading / owning step:
  Test Summary        → detect-mode §2
  Coverage Analysis   → coverage-check §5
  Coherence Analysis  → coherence-check §6
  External Validation → external-validators §5
  (hard gate)         → step-hard-gate reads the gap ledger; it writes the
                        Completeness Score section only when it blocks the run
  Completeness Score  → score §6, or step-hard-gate §3 on a blocked run
  Gap Report          → report §4c, rendered from the gap ledger (with the
                        Discovery Quality subsection)
-->

## Test Summary

**Skill:** oms-cognee
**Test Mode:** naive
**Forge Tier:** Deep

**Mode Rationale:** `metadata.json` records `skill_type: "single"`: an individual skill, so detect-mode §1's lookup selects naive mode (API-surface coverage; coherence is structural only, with no coherence category in scoring).

**Analysis Plan:**
- Coverage Check: the public API surface of cognee v1.6.2 (pinned source `ba3631f`, workspace HEAD matches), extracted at Deep tier with AST tooling (ast-grep available), checked against what SKILL.md and its references document, with signature accuracy and type coverage scored (Deep tier keeps both categories).
- Coherence Check: structural only (naive mode): SKILL.md's references and internal links resolve and the sections the skill format requires are present; no cross-skill integration checks and no scored coherence category.

## Coverage Analysis

**Tier:** Deep
**Source Access:** full
**Source Path:** /home/armel/.skf/workspace/repos/github.com/topoteretes/cognee
**Workspace Layout:** single package
**Denominator:** barrel

**Files Analyzed:** 53

### Export Coverage

| Export | Type | Documented | Signature | Source Location | Status |
|--------|------|------------|-----------|-----------------|--------|
| `COGXArchiveSource` | class | yes | yes | cognee/modules/migration/sources/cogx_archive.py:19 | PASS |
| `COGXDocument` | class | yes | yes | cognee/modules/migration/cogx.py:78 | PASS |
| `COGXEntity` | class | yes | yes | cognee/modules/migration/cogx.py:101 | PASS |
| `COGXEpisode` | class | yes | yes | cognee/modules/migration/cogx.py:93 | PASS |
| `COGXFact` | class | yes | yes | cognee/modules/migration/cogx.py:112 | PASS |
| `COGXManifest` | class | yes | yes | cognee/modules/migration/cogx.py:180 | PASS |
| `COGXMemory` | class | yes | yes | cognee/modules/migration/cogx.py:131 | PASS |
| `COGXMemoryBlock` | class | yes | yes | cognee/modules/migration/cogx.py:139 | PASS |
| `COGXRawNode` | class | yes | yes | cognee/modules/migration/cogx.py:148 | PASS |
| `COGXRecord` | type | yes | - | cognee/modules/migration/cogx.py:160 | PASS |
| `COGXScope` | class | yes | yes | cognee/modules/migration/cogx.py:60 | PASS |
| `COGXTurn` | class | yes | yes | cognee/modules/migration/cogx.py:87 | PASS |
| `COGX_VERSION` | const | yes | - | cognee/modules/migration/cogx.py:22 | PASS |
| `CogneeApiError` | - | yes | yes | - | WARN |
| `CogneeConfigurationError` | - | yes | - | - | WARN |
| `CogneeSystemError` | - | yes | - | - | WARN |
| `CogneeTransientError` | - | yes | - | - | WARN |
| `CogneeValidationError` | - | yes | yes | - | WARN |
| `DataPoint` | - | yes | - | - | WARN |
| `Drop` | const | yes | - | cognee/pipelines/types.py:32 | PASS |
| `EXPORT_FORMATS` | const | yes | - | cognee/modules/migration/export.py:35 | PASS |
| `Edge` | - | yes | - | - | WARN |
| `ExportResult` | class | yes | yes | cognee/modules/migration/export.py:41 | PASS |
| `FeedbackEntry` | class | yes | - | cognee/memory/entries.py:62 | PASS |
| `GraphEdge` | class | yes | yes | cognee/modules/migration/snapshot.py:152 | PASS |
| `GraphSnapshot` | class | yes | yes | cognee/modules/migration/snapshot.py:161 | PASS |
| `GraphitiSource` | class | yes | - | cognee/modules/migration/sources/zep.py:136 | PASS |
| `IMPORT_MODES` | const | yes | - | cognee/modules/migration/sources/base.py:19 | PASS |
| `LettaSource` | class | yes | yes | cognee/modules/migration/sources/letta.py:72 | PASS |
| `Mem0Source` | class | yes | yes | cognee/modules/migration/sources/mem0.py:26 | PASS |
| `MemoryEntry` | type | yes | - | cognee/memory/entries.py:129 | PASS |
| `MemorySource` | class | yes | yes | cognee/modules/migration/sources/base.py:36 | PASS |
| `PipelineRunCompleted` | - | yes | yes | - | WARN |
| `PipelineRunErrored` | - | yes | yes | - | WARN |
| `PipelineRunInfo` | - | yes | - | - | WARN |
| `PipelineRunStarted` | - | yes | yes | - | WARN |
| `PushResult` | class | yes | yes | cognee/api/v1/push/push.py:26 | PASS |
| `QAEntry` | class | yes | - | cognee/memory/entries.py:24 | PASS |
| `RememberResult` | class | yes | - | cognee/api/v1/remember/remember.py:600 | PASS |
| `SearchType` | class | yes | - | cognee/modules/search/types/SearchType.py:4 | PASS |
| `SessionModelUsage` | class | yes | - | cognee/modules/session_lifecycle/models.py:96 | PASS |
| `SessionRecord` | class | yes | - | cognee/modules/session_lifecycle/models.py:10 | PASS |
| `Task` | class | yes | yes | cognee/modules/pipelines/tasks/task.py:188 | PASS |
| `TraceEntry` | class | yes | - | cognee/memory/entries.py:40 | PASS |
| `ValidationIssue` | class | yes | yes | cognee/api/v1/validate/validate.py:99 | PASS |
| `ValidationReport` | class | yes | yes | cognee/api/v1/validate/validate.py:105 | PASS |
| `ValidationStatus` | class | yes | - | cognee/api/v1/validate/validate.py:93 | PASS |
| `ZepSource` | class | yes | yes | cognee/modules/migration/sources/zep.py:57 | PASS |
| `__version__` | - | yes | - | - | WARN |
| `add` | function | yes | yes | cognee/api/v1/add/add.py:39 | PASS |
| `add_data_points` | - | yes | - | - | WARN |
| `agent_memory` | function | yes | yes | cognee/modules/agent_memory/decorator.py:29 | PASS |
| `agents` | class | yes | - | cognee/api/v1/agents/agents.py:40 | PASS |
| `apply_write_proposal` | function | yes | yes | cognee/api/v1/tools/tools.py:129 | PASS |
| `build_snapshot` | function | yes | yes | cognee/modules/migration/snapshot.py:243 | PASS |
| `clear_traces` | function | yes | yes | cognee/modules/observability/trace_context.py:121 | PASS |
| `cognee_network_visualization` | function | yes | yes | cognee/modules/visualization/cognee_network_visualization.py:154 | PASS |
| `cognify` | function | yes | yes | cognee/api/v1/cognify/cognify.py:110 | PASS |
| `config` | class | yes | - | cognee/api/v1/config/config.py:171 | PASS |
| `datapoint_registry` | function | yes | yes | cognee/modules/migration/snapshot.py:39 | PASS |
| `datasets` | class | yes | - | cognee/api/v1/datasets/datasets.py:105 | PASS |
| `delete` | function | yes | yes | cognee/api/v1/delete/__init__.py:12 | PASS |
| `disable_tracing` | function | yes | yes | cognee/modules/observability/trace_context.py:43 | PASS |
| `disconnect` | function | yes | yes | cognee/api/v1/serve/disconnect.py:8 | PASS |
| `enable_tracing` | function | yes | yes | cognee/modules/observability/trace_context.py:18 | PASS |
| `exceptions` | - | yes | - | - | WARN |
| `export` | function | yes | yes | cognee/api/v1/export/export.py:16 | PASS |
| `export_dataset` | function | yes | yes | cognee/modules/migration/export.py:198 | PASS |
| `find_remediation` | - | yes | yes | - | WARN |
| `forget` | function | yes | yes | cognee/api/v1/forget/forget.py:22 | PASS |
| `generate_pipeline_id` | - | yes | yes | - | WARN |
| `get_all_traces` | function | yes | yes | cognee/modules/observability/trace_context.py:112 | PASS |
| `get_cognee_version` | function | yes | yes | cognee/version.py:7 | PASS |
| `get_default_tasks` | - | yes | yes | - | WARN |
| `get_errored_run_info` | - | yes | yes | - | WARN |
| `get_last_trace` | function | yes | yes | cognee/modules/observability/trace_context.py:101 | PASS |
| `get_memory_provenance_graph` | function | yes | yes | cognee/api/v1/visualize/memory_provenance.py:645 | PASS |
| `get_pipeline_executor` | - | yes | yes | - | WARN |
| `get_schema_inventory` | function | yes | yes | cognee/api/v1/visualize/get_schema_inventory.py:77 | PASS |
| `graph_model_from_spec` | - | yes | - | - | WARN |
| `graph_spec_to_json_schema` | - | yes | - | - | WARN |
| `improve` | function | yes | yes | cognee/api/v1/improve/improve.py:101 | PASS |
| `list_sql_connections` | function | yes | yes | cognee/api/v1/tools/tools.py:65 | PASS |
| `list_write_proposals` | function | yes | yes | cognee/api/v1/tools/tools.py:119 | PASS |
| `logger` | const | yes | - | cognee/__init__.py:34 | PASS |
| `memify` | function | yes | yes | cognee/modules/memify/memify.py:27 | PASS |
| `pipeline_needs_llm` | - | yes | yes | - | WARN |
| `pipelines` | - | yes | - | - | WARN |
| `propose_corrections` | function | yes | yes | cognee/api/v1/tools/tools.py:101 | PASS |
| `propose_sql_write` | function | yes | yes | cognee/api/v1/tools/tools.py:81 | PASS |
| `prune` | class | yes | - | cognee/api/v1/prune/prune.py:5 | PASS |
| `push` | function | yes | yes | cognee/api/v1/push/push.py:96 | PASS |
| `raise_if_cognify_errored` | - | yes | yes | - | WARN |
| `read_archive` | function | yes | yes | cognee/modules/migration/cogx.py:322 | PASS |
| `read_manifest` | function | yes | yes | cognee/modules/migration/cogx.py:276 | PASS |
| `recall` | function | yes | yes | cognee/api/v1/recall/recall.py:347 | PASS |
| `register_sql_connection` | function | yes | yes | cognee/api/v1/tools/tools.py:27 | PASS |
| `rehydrate_node` | function | yes | yes | cognee/modules/migration/snapshot.py:116 | PASS |
| `reject_write_proposal` | function | yes | yes | cognee/api/v1/tools/tools.py:146 | PASS |
| `remediation_for` | - | yes | yes | - | WARN |
| `remember` | function | yes | yes | cognee/api/v1/remember/remember.py:867 | PASS |
| `remove_sql_connection` | function | yes | yes | cognee/api/v1/tools/tools.py:73 | PASS |
| `report` | function | yes | yes | cognee/api/v1/report/report.py:13 | PASS |
| `resolve_authorized_user_datasets` | - | yes | yes | - | WARN |
| `run_custom_pipeline` | function | yes | yes | cognee/modules/run_custom_pipeline/run_custom_pipeline.py:14 | PASS |
| `run_migrations` | - | yes | - | - | WARN |
| `run_pipeline` | function | yes | yes | cognee/modules/pipelines/operations/pipeline.py:53 | PASS |
| `run_tasks` | function | yes | yes | cognee/modules/pipelines/operations/run_tasks.py:39 | PASS |
| `run_tasks_parallel` | function | yes | yes (Info) | cognee/modules/pipelines/operations/run_parallel.py:8 | WARN |
| `search` | function | yes | yes | cognee/api/v1/search/search.py:41 | PASS |
| `serve` | function | yes | yes | cognee/api/v1/serve/serve.py:17 | PASS |
| `session` | - | yes | - | cognee/api/v1/session/__init__.py:8 | PASS |
| `setup_and_check_environment` | - | yes | yes | - | WARN |
| `start_ui` | function | yes | yes | cognee/api/v1/ui/ui.py:514 | PASS |
| `task` | - | yes | yes | - | WARN |
| `task_summary` | - | yes | yes | - | WARN |
| `tools` | - | yes | - | - | WARN |
| `update` | function | yes | yes | cognee/api/v1/update/update.py:28 | PASS |
| `validate` | function | yes | yes | cognee/api/v1/validate/validate.py:198 | PASS |
| `validate_pipeline_tasks` | - | yes | yes | - | WARN |
| `validate_provider_config` | - | yes | - | - | WARN |
| `visualization_server` | function | yes | yes | cognee/api/v1/visualize/start_visualization_server.py:6 | PASS |
| `visualize` | function | yes | - | cognee/api/v1/visualize/visualize.py:193 | PASS |
| `visualize_graph` | function | yes | yes | cognee/api/v1/visualize/visualize.py:193 | PASS |
| `visualize_graph_json` | - | yes | yes | - | WARN |
| `visualize_memory_provenance` | function | yes | yes | cognee/api/v1/visualize/memory_provenance.py:848 | PASS |
| `visualize_multi_user_graph` | - | yes | yes | - | WARN |
| `visualize_semantic_json` | - | yes | yes | - | WARN |

### Coverage Summary

- **Exports Found:** 92
- **Documented:** 92 (100%)
- **Missing Documentation:** 0
- **Signature Mismatches:** 0, plus 2 graded Low or Info and counted as matching
- **Stale Documentation:** 36, documented extras included
- **Scoring Warnings:**
  - Type Coverage leaves out each name the stale-scope guard restored or the extraction recorded with no kind, such as an extraction gap (the provenance map, when one is given, gives it no kind Type Coverage reads at its file): `session`
- **Borderline Calls:**
  - `cognify` (SKILL.md:134), inventory reader: the Key params cell writes no parameter list, only a return (-> {dataset_id: PipelineRunInfo} ..., or DryRunEstimate with dry_run=True), so it is a return-only form: an entry with return_type and no at; left open by: a form that writes only a `return_type` gives no `at`, so it is compared as one whose citations name no declaration; the other reading gives: no entry at all: the return goes uncompared; the source shim declares no return annotation, so no gap either way
  - `update` (SKILL.md:137), inventory reader: `data_id`, `data`, `dataset_id` required names three required parameters in separate code spans, not a parameter list, so the entry is the return-only form -> dict; left open by: a cell under a Key params or Key parameters header (the whole header, whatever its letter case, as inventory-floor.json reads one) is a description cell, where a parameter list written for the row's name (`clear_saved: bool = False`) is still that name's form; the other reading gives: read as the bare-name list data_id, data, dataset_id (partial): all three are required parameters of update, so no gap
  - `forget` (SKILL.md:160), inventory reader: the two code spans `*, data_id=None, dataset=None` and `dataset_id=None, everything=False, memory_only=False, user=None`, split only by the gloss (name), are one parameter list and are recorded joined; left open by: a cell under a Key params or Key parameters header (the whole header, whatever its letter case, as inventory-floor.json reads one) is a description cell, where a parameter list written for the row's name (`clear_saved: bool = False`) is still that name's form; the other reading gives: only the first span as the form: a partial form that leaves out optional parameters, no gap
  - `push` (SKILL.md:171), inventory reader: the two code spans around the gloss (or "hybrid"/"re-derive") are one parameter list and are recorded joined; left open by: a cell under a Key params or Key parameters header (the whole header, whatever its letter case, as inventory-floor.json reads one) is a description cell, where a parameter list written for the row's name (`clear_saved: bool = False`) is still that name's form; the other reading gives: only the first span as the form: a partial form that leaves out optional parameters, no gap
  - `GraphSnapshot` (SKILL.md:209), inventory reader: the spans `dataset_name="", dataset_id="", nodes=[]` and `edges=[]`, split by glosses, are one constructor parameter list, recorded joined; left open by: a cell under a Key params or Key parameters header (the whole header, whatever its letter case, as inventory-floor.json reads one) is a description cell, where a parameter list written for the row's name (`clear_saved: bool = False`) is still that name's form; the other reading gives: only the first span, or no params (fields described in prose): a partial form that leaves out an optional field, no gap
  - `start_ui` (SKILL.md:230), inventory reader: the span after Signature: writes defaults but no type, `*`, `/` or return type, so it is a call recorded in usage_signature; the return Optional[subprocess.Popen] the sentence states in prose is not part of the form and is left out of return_type; left open by: A name written with arguments in running text or a description cell is a call (below), not a list of bare names, whatever comes before the name, unless it is a Key params cell's call of a name its row's first cell lists, with no prefix (above), or it writes a parameter type, a `?`, a bare `*` or `/` (no call writes one), or a return type with no `await`, `new`, assignment, receiver or module path before the name; the other reading gives: as a full signature in params it would claim a complete list, so any parameter it leaves out would be a Critical signature-mismatch, and a return_type Optional[subprocess.Popen] would also be compared
  - `task` (references/pipelines-and-datapoints.md:129), inventory reader: returns a `TaskSpec` is prose after the form, not a return the form writes, so return_type is left out; left open by: a function or method carries `params` (`""` or `[]` when it takes none; ...) and `return_type` as the skill documents them, and leaves a key out when the skill documents nothing for it; the other reading gives: return_type TaskSpec compared with the source's return: a mismatch if the source annotates a union for the decorator-with-arguments path
  - `set` (references/config.md:98), inventory reader: `cognee.config.set(key: str, value, persist: bool = False)` writes parameter types, which no call writes, so it is a signature recorded in params; the same reading for get (references/config.md:112) and get_all (references/config.md:113); left open by: A function's, a method's or a class's form the skill writes as a call expression of its own name (after `await`, `new` or an assignment, through a receiver or module path such as `coco.`, or as a statement in a fenced example; ...) ... is recorded whole in `usage_signature`; the other reading gives: as a usage it is compared as a call that may leave out optional parameters; as params it claims a complete list, so an omitted optional parameter would be a Critical omitted-optional signature-mismatch
  - `run_pipeline` (references/full-api-reference.md:264), inventory reader: the lightweight cognee.pipelines.run_pipeline forms (full-api-reference.md:264, pipelines-and-datapoints.md:208, citing operations/run_pipeline.py:L37) and the orchestrator forms (SKILL.md:116, full-api-reference.md:269, pipelines-and-datapoints.md:155 and :199, citing operations/pipeline.py:L53) are two declarations presented under two import paths, so no pair across them is compared; left open by: A judge without the surface (coverage-check.md §1's reader) counts two declarations only when the two forms' own citations name two different files and the skill presents the forms as different things (another owner, module or import path); the other reading gives: compared as one export, SKILL.md:116's run_pipeline(tasks=tasks, data=text, datasets=[...]) against full-api-reference.md:264's (steps, *, data=None, ...) would be a split-body mismatch (tasks and datasets not taken, steps not passed)
  - `session` (SKILL.md:147), inventory reader: no kind names a namespace object or module, so the types.SimpleNamespace `session` (and the modules pipelines, tools, exceptions, and logger) take kind constant; session's helpers are method entries with owner session; left open by: each `kind` is one of `function`, `class`, `type`, `constant`, `hook`, `interface`, `method`, `struct`, `enum`, `trait`, `macro`, `adapter` or `command`; the other reading gives: kind class: no gap, kind is not compared
  - `RememberResult` (SKILL.md:274), inventory reader: `improve` (`ImproveResult` or `None`) states the type ImproveResult | None, recorded on that properties item; left open by: A parameter's or prop's type written as a description is read as a return type is (below): a description followed by a type (`Pydantic BaseModel`) states that type, and text that names no type (`Union (many)`) states none; the other reading gives: a bare improve item: no type compared, no gap
  - `pipelines` (references/pipelines-and-datapoints.md:33), inventory reader: the Import paths table lists the modules to import from in its first column; it is no export table, so its first cells (cognee, cognee.modules.pipelines, cognee.pipelines, cognee.modules.pipelines.tasks.task) give no entries; left open by: of several such places of a name the skill documents and no other place gives an entry, only a heading that opens with the name, an export table's first cell or a fenced declaration of it gives one; the other reading gives: extra form-less entries for those module names: no gap
  - `MemorySource` (cognee/modules/migration/sources/base.py:85), signature judge: The `methods` item `async records` (SKILL.md:191) names the member `records`, which MemorySource declares at line 85 as an abstract `def records(self) -> AsyncIterator[COGXRecord]`. The sentence checks a methods item only for the member it names, so the `async` qualifier claims nothing compared, and no doc_errors item is given; left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes, read as Annotations reads a parameter's type and by Equivalent spellings, when it writes one; each `methods` item names a member the declaration has, found as a method's form finds its owner's member (below: through an instance's class or an annotated const's type, along the method resolution order, or declared outside the owner's body), its parameters left to a method's own check; the other reading gives: If `async` is read as a claim that the member is declared `async def`, the result is an Info doc_errors item (Not checked by script: MemorySource) at SKILL.md:191. The base declares `records` with a plain `def` that returns an AsyncIterator; its subclass COGXArchiveSource implements it as `async def`
  - `run_pipeline` (cognee/pipelines/__init__.py:1), signature judge: cognee.pipelines never binds run_pipeline at module level by a definition or an import: it lists the name in __all__ (line 45) and serves it through a module-level __getattr__ (line 31, PEP 562) that imports cognee.modules.pipelines.operations.run_pipeline on access (line 27) and returns its attribute, binding nothing in the module. Read word for word, the module does not export the name, so the import at references/pipelines-and-datapoints.md:222 is a doc_errors item; left open by: An import's module must export the name (Python: bind it at module level, by a definition or an import; TS/JS: export it, by a declaration, an export list or a re-export), resolved in the source tree; a module the tree does not hold is left uncompared; the other reading gives: No mismatch: read as exporting the name, because __all__ lists it and `from cognee.pipelines import run_pipeline` resolves at runtime through __getattr__, the import gives no doc_errors item
  - `run_tasks_parallel` (cognee/modules/pipelines/operations/run_parallel.py:8), signature judge: form 0 writes the parameter as the bare name `tasks` against the source's `tasks: list[Task]`; since a type the form does not write is not compared ("A fact these rules leave uncompared is no difference"), the two are read as writing the same parameter, so form 0's return-only mismatch is tagged `annotation-contradicted` with evidence_line 15; left open by: `annotation-contradicted` (only the return type differs: `documented_sig` and `source_sig` write the same parameters, or the form writes no parameter list, and the body returns the documented type at the mismatch's `evidence_line`, as Annotations says); the other reading gives: an untagged Critical mismatch for form 0 (form 1, which writes `tasks: list[Task]`, stays tagged `annotation-contradicted` either way)
  - `Task` (cognee/modules/pipelines/tasks/task.py:188), signature judge: `accepts_ctx`, which the class body of Task never declares as a class attribute but which Task's own `__init__` assigns on every instance (`self.accepts_ctx = ...` at lines 249 and 251), is read as a member the declaration declares, so the properties list at references/full-api-reference.md:545 gives no doc_errors item; left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes, read as Annotations reads a parameter's type and by Equivalent spellings, when it writes one;; the other reading gives: an Info doc_errors item (Not checked by script: Task) at references/full-api-reference.md:545 for the property `accepts_ctx`
  - `task` (cognee/pipelines/__init__.py:1), signature judge: cognee.pipelines does not bind `task` at module level by a definition or an import: it lists it in `__all__` (line 48) and serves it only lazily through the module-level `__getattr__` (PEP 562, lines 22-37), which the rule's Python test does not name, so both `from cognee.pipelines import task` lines (references/pipelines-and-datapoints.md:119 and :222) are reported as doc_errors, although the import runs; left open by: An import's module must export the name (Python: bind it at module level, by a definition or an import; TS/JS: export it, by a declaration, an export list or a re-export), resolved in the source tree; a module the tree does not hold is left uncompared; the other reading gives: no doc_errors item for either import line (a PEP 562 module `__getattr__` read as exporting the name)
- **Scoped Out by the Brief:** `describe_resolution` (cognee/shared/env_file.py:127), `load_env_file` (cognee/shared/env_file.py:112), `run_migrations` (cognee/run_migrations.py:18), `setup_logging` (cognee/shared/logging_utils.py:345), `start_visualization_server` (cognee/shared/utils.py:481), `wait_for_background_tasks` (cognee/infrastructure/background_tasks.py:66)
- **Nested Entry Points:** `cognee/api/v1/api_keys/routers/__init__.py` inside `cognee/__init__.py`: `get_api_key_management_router`; `cognee/api/v1/cloud/routers/__init__.py` inside `cognee/__init__.py`: `get_checks_router`; `cognee/api/v1/permissions/routers/__init__.py` inside `cognee/__init__.py`: `get_permissions_router`; `cognee/api/v1/settings/routers/__init__.py` inside `cognee/__init__.py`: `get_settings_router`
- **Extraction Gaps:** `COGXRecord` (cognee/modules/migration/cogx.py:160), `COGX_VERSION` (cognee/modules/migration/cogx.py:22), `Drop` (cognee/pipelines/types.py:32), `EXPORT_FORMATS` (cognee/modules/migration/export.py:35), `IMPORT_MODES` (cognee/modules/migration/sources/base.py:19), `MemoryEntry` (cognee/memory/entries.py:129), `logger` (cognee/__init__.py:34), `session` (cognee/api/v1/session/__init__.py:8)

### Category Scores

| Category | Score |
|----------|-------|
| Export Coverage | 100% |
| Signature Accuracy | 100% |
| Type Coverage | 100% |

**Notes:**

- Extraction: the recipe runner (ast-grep 0.51.3) read all 255 in-scope files; no file was read by eye (`extraction.readByEye` empty) and none was left unread (`extraction.unread` empty). No `export *` star re-export was left unresolved.
- Inventory validation (§1a): valid on the first pass (355 entries, the 47 floor names all kept, spot-check clean); no form was left unbound for want of a place and no `command` lacked a return type. Split-body cross-check (§1b): no `cross_check_mismatches`.
- Numerator ground truth (§2b): skipped, since the declared count (86) does not equal the effective denominator (no inflation signature).
- Stale names (§2c): `classify-stale` checked all 36 against the provenance map at the pinned commit: none is fabricated (31 have no provenance entry, 3 are defined at their entry, 2 are modules whose line check does not apply).
- Provenance line check: source lines not checked for 3 of 86 entries: no definition-line rule for their file or export type


## Coherence Analysis

**Mode:** Naive (structural validation only)
**Coherence category:** Not scored (weight redistributed)
**Migration Section:** Section 4b verification skipped: evidence-report.md pins no `t2_future_count`. For a skill create-skill made, re-run create-skill to regenerate the report with the field (create-stack-skill does not write it).

### Structural Findings

| # | Type | Severity | Detail | Line |
|---|------|----------|--------|------|

**Structural Issues:** 0

### Reference Consistency (split-body)

| # | Reference File | Export | Issue | Other Side | Reference Line | Contradicted Side |
|---|---------------|--------|-------|------------|---------------|-------------------|

**Exports Cross-Checked:** 140
**Mismatches Found:** 0


## External Validation

### SKF Skill Check
- **Validated:** yes
- **Quality Score:** 90/100
- **Errors:** 0
- **Warnings:** 1
- **Diagnostics:** body.max_tokens (warn) at SKILL.md:1: body token estimate 5736 exceeds max 5000

### Tessl Review
- **Result:** off: set tessl_review_workspace in preferences.yaml to enable

### Combined External Score
- **External Validation Score:** 90%
- **Tools used:** SKF Skill Check

## Completeness Score

### Score Breakdown

| Category | Score | Weight | Weighted |
|----------|-------|--------|----------|
| Export Coverage | 100% | 45% | 45% |
| Signature Accuracy | 100% | 25% | 25% |
| Type Coverage | 100% | 20% | 20% |
| Coherence | N/A | 0% | 0% |
| External Validation | 90% | 10% | 9% |
| **Total** | | **100%** | **99%** |

### Result

**Score:** 99%
**Threshold:** 80%
**Result:** **PASS**

**Threshold Source:** bundled default (80%)
**Weight Distribution:** naive (redistributed)
**Tier Adjustment:** none
**External Validators:** SKF Skill Check only
**Analysis Confidence:** full
**Tooling Status:** ok

## Gap Report

**Total Gaps:** 44
**Blocking (Critical + High):** 0
**Non-blocking (Medium + Low + Info):** 44

### Remediation Summary

| Severity | Count | Estimated Effort |
|----------|-------|------------------|
| Critical | 0 | None |
| High | 0 | None |
| Medium | 2 | stale-documentation (1): check each name against the source and the brief's scope, then update or remove its documentation or fix the scope (Update Skill does not repair it); metadata-drift (1): re-run Create Skill or edit the brief's scope, as each remediation says (counts that differ only by `Type::method` entries need no fix, and a hand edit of the counts does not hold) |
| Low | 1 | external-validator (1): apply each SKF Skill Check diagnostic or Tessl Review suggestion to SKILL.md as its remediation says, or make SKF Skill Check run again when it did not run |
| Info | 41 | observation (40): apply each only when you agree, as its remediation says, since it is advisory (a documented extra needs no change); multi-denominator (1): none, since the barrel and the documented surface measure different sets by design |
| **Total** | **44** | |

### GAP-032: Stale documentation: run_migrations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** SKILL.md:148
**Export:** run_migrations

**Issue:** `SKILL.md:148` documents `run_migrations`, which the entry point `cognee/__init__.py` exports and `cognee/run_migrations.py:18` defines, a file `/home/armel/Projects/OSS/oms-wt-w6/forge-data/oms-cognee/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `run_migrations` belongs on the surface: `/home/armel/Projects/OSS/oms-wt-w6/forge-data/oms-cognee/skill-brief.yaml` scopes out `cognee/run_migrations.py:18`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `cognee/run_migrations.py` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `cognee/run_migrations.py` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `run_migrations` at SKILL.md:148.

### GAP-042: metadata drift: barrel export counts diverge

**Severity:** Medium
**Category:** Coverage (metadata-drift)
**Source:** /home/armel/Projects/OSS/oms-wt-w6/skills/oms-cognee/1.6.2/oms-cognee/metadata.json

**Issue:** stats.exports_public_api=102, exports[].length=86 → 16% drift

**Remediation:** Re-run Create Skill, which rebuilds `exports[]` and `stats.exports_public_api` in `/home/armel/Projects/OSS/oms-wt-w6/skills/oms-cognee/1.6.2/oms-cognee/metadata.json` from the source. Update Skill does not repair this drift: each time it writes the skill it recounts `stats.exports_public_api` from the source and keeps `exports[]`, adding or dropping only the names its provenance map changes, so a metadata patch does not hold.

### GAP-044: SKF Skill Check: body.max_tokens

**Severity:** Low
**Category:** External (external-validator)
**Source:** SKILL.md:1

**Issue:** body token estimate 5736 exceeds max 5000

**Remediation:** Reduce body to ~5000 tokens or fewer. Token count is a whitespace-split approximation.

### GAP-001: Annotation contradicted: run_tasks_parallel (form 1 of 2)

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/operations/run_parallel.py:8
**Export:** run_tasks_parallel

**Issue:** the source annotates the return of `run_tasks_parallel` otherwise than the skill documents, and its body returns the documented type at `cognee/modules/pipelines/operations/run_parallel.py:15`: documented `run_tasks_parallel(tasks) -> Task`, source `def run_tasks_parallel(tasks: list[Task]) -> Callable[[Any], Generator[Any, Any, Any]]`: documented return type Task contradicts the declared annotation Callable[[Any], Generator[Any, Any, Any]]; the body returns Task(parallel_run) at line 15, so the form documents what callers get and the contradiction is the source's (documented form 1 of 2: `(tasks) -> Task`)

**Remediation:** No change to the skill: it documents what `run_tasks_parallel` returns, as `cognee/modules/pipelines/operations/run_parallel.py:15` shows. Report the return annotation at `cognee/modules/pipelines/operations/run_parallel.py:8` upstream, since the body contradicts it.

### GAP-002: Annotation contradicted: run_tasks_parallel (form 2 of 2)

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/operations/run_parallel.py:8
**Export:** run_tasks_parallel

**Issue:** the source annotates the return of `run_tasks_parallel` otherwise than the skill documents, and its body returns the documented type at `cognee/modules/pipelines/operations/run_parallel.py:15`: documented `run_tasks_parallel(tasks: list[Task]) -> Task`, source `def run_tasks_parallel(tasks: list[Task]) -> Callable[[Any], Generator[Any, Any, Any]]`: documented return type Task contradicts the declared annotation Callable[[Any], Generator[Any, Any, Any]]; the body returns Task(parallel_run) at line 15, so the form documents what callers get and the contradiction is the source's (documented form 2 of 2: `(tasks: list[Task]) -> Task`)

**Remediation:** No change to the skill: it documents what `run_tasks_parallel` returns, as `cognee/modules/pipelines/operations/run_parallel.py:15` shows. Report the return annotation at `cognee/modules/pipelines/operations/run_parallel.py:8` upstream, since the body contradicts it.

### GAP-003: Not checked by script: run_pipeline

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/pipelines-and-datapoints.md:222
**Export:** run_pipeline

**Issue:** the skill documents `run_pipeline` at `references/pipelines-and-datapoints.md:222` otherwise than the source: `from cognee.pipelines import task, run_pipeline`: cognee/pipelines/__init__.py does not bind run_pipeline at module level by a definition or an import. It lists the name in __all__ (line 45) and serves it lazily through a module-level __getattr__ (line 31) that imports it from cognee.modules.pipelines.operations.run_pipeline (line 27), so the import resolves at runtime but the rules' Python test for an export is not met. (`cognee/pipelines/__init__.py:1`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-004: Not checked by script: task

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/pipelines-and-datapoints.md:119
**Export:** task

**Issue:** the skill documents `task` at `references/pipelines-and-datapoints.md:119` otherwise than the source: `from cognee.pipelines import task`: the module does not bind `task` at module level by a definition or an import; it lists it in __all__ and returns it lazily from its module-level __getattr__ via _LEGACY_IMPORTS (cognee.modules.pipelines.tasks.task) (`cognee/pipelines/__init__.py:1`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-005: Not checked by script: task

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/pipelines-and-datapoints.md:222
**Export:** task

**Issue:** the skill documents `task` at `references/pipelines-and-datapoints.md:222` otherwise than the source: `from cognee.pipelines import task, run_pipeline`: the module does not bind `task` at module level by a definition or an import; it lists it in __all__ and returns it lazily from its module-level __getattr__ via _LEGACY_IMPORTS (cognee.modules.pipelines.tasks.task) (`cognee/pipelines/__init__.py:1`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-006: Documented extra: CogneeApiError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:10
**Export:** CogneeApiError

**Issue:** `SKILL.md:288` documents `CogneeApiError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeApiError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:10` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-007: Documented extra: CogneeConfigurationError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:99
**Export:** CogneeConfigurationError

**Issue:** `SKILL.md:110` documents `CogneeConfigurationError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeConfigurationError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:99` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-008: Documented extra: CogneeSystemError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:69
**Export:** CogneeSystemError

**Issue:** `SKILL.md:289` documents `CogneeSystemError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeSystemError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:69` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-009: Documented extra: CogneeTransientError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:114
**Export:** CogneeTransientError

**Issue:** `SKILL.md:292` documents `CogneeTransientError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeTransientError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:114` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-010: Documented extra: CogneeValidationError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:84
**Export:** CogneeValidationError

**Issue:** `SKILL.md:227` documents `CogneeValidationError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeValidationError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:84` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-011: Documented extra: DataPoint

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/low_level.py:2
**Export:** DataPoint

**Issue:** `SKILL.md:282` documents `DataPoint`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DataPoint` is a documented extra, a name the source still declares at `cognee/low_level.py:2` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-012: Documented extra: Edge

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/formats.py:15
**Export:** Edge

**Issue:** `SKILL.md:221` documents `Edge`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Edge` is a documented extra, a name the source still declares at `cognee/modules/migration/formats.py:15` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-013: Documented extra: PipelineRunCompleted

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:34
**Export:** PipelineRunCompleted

**Issue:** `references/full-api-reference.md:267` documents `PipelineRunCompleted`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunCompleted` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:34` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-014: Documented extra: PipelineRunErrored

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:42
**Export:** PipelineRunErrored

**Issue:** `references/core-workflow.md:100` documents `PipelineRunErrored`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunErrored` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:42` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-015: Documented extra: PipelineRunInfo

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:9
**Export:** PipelineRunInfo

**Issue:** `references/full-api-reference.md:566` documents `PipelineRunInfo`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunInfo` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:9` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-016: Documented extra: PipelineRunStarted

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:26
**Export:** PipelineRunStarted

**Issue:** `references/full-api-reference.md:267` documents `PipelineRunStarted`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunStarted` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:26` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-017: Documented extra: __version__

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/__init__.py:22
**Export:** __version__

**Issue:** `SKILL.md:149` documents `__version__`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `__version__` is a documented extra, a name the source still declares at `cognee/__init__.py:22` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-018: Documented extra: add_data_points

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/tasks/storage/add_data_points.py:70
**Export:** add_data_points

**Issue:** `references/core-workflow.md:199` documents `add_data_points`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `add_data_points` is a documented extra, a name the source still declares at `cognee/tasks/storage/add_data_points.py:70` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-019: Documented extra: exceptions

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/__init__.py:1
**Export:** exceptions

**Issue:** `SKILL.md:286` documents `exceptions`, which the enumerated source API surface lacks and the source still declares; of the 7 files that declare it, the skill cites only the package `cognee/exceptions/__init__.py` and its same-named module `cognee/exceptions/exceptions.py`, so the gap is at the package

**Remediation:** No change: `exceptions` is a documented extra, a name the source still declares at `cognee/exceptions/__init__.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-020: Documented extra: find_remediation

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/remediation.py:131
**Export:** find_remediation

**Issue:** `SKILL.md:294` documents `find_remediation`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `find_remediation` is a documented extra, a name the source still declares at `cognee/exceptions/remediation.py:131` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-021: Documented extra: generate_pipeline_id

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/utils/generate_pipeline_id.py:4
**Export:** generate_pipeline_id

**Issue:** `references/pipelines-and-datapoints.md:266` documents `generate_pipeline_id`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `generate_pipeline_id` is a documented extra, a name the source still declares at `cognee/modules/pipelines/utils/generate_pipeline_id.py:4` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-022: Documented extra: get_default_tasks

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/cognify/cognify.py:565
**Export:** get_default_tasks

**Issue:** `references/core-workflow.md:183` documents `get_default_tasks`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_default_tasks` is a documented extra, a name the source still declares at `cognee/api/v1/cognify/cognify.py:565` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-023: Documented extra: get_errored_run_info

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:62
**Export:** get_errored_run_info

**Issue:** `references/full-api-reference.md:574` documents `get_errored_run_info`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_errored_run_info` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:62` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-024: Documented extra: get_pipeline_executor

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/pipeline_execution_mode.py:132
**Export:** get_pipeline_executor

**Issue:** `references/pipelines-and-datapoints.md:320` documents `get_pipeline_executor`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_pipeline_executor` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/pipeline_execution_mode.py:132` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-025: Documented extra: graph_model_from_spec

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/graph_models/compiler.py:135
**Export:** graph_model_from_spec

**Issue:** `references/full-api-reference.md:282` documents `graph_model_from_spec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `graph_model_from_spec` is a documented extra, a name the source still declares at `cognee/modules/graph_models/compiler.py:135` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-026: Documented extra: graph_spec_to_json_schema

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/graph_models/compiler.py:119
**Export:** graph_spec_to_json_schema

**Issue:** `references/full-api-reference.md:282` documents `graph_spec_to_json_schema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `graph_spec_to_json_schema` is a documented extra, a name the source still declares at `cognee/modules/graph_models/compiler.py:119` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-027: Documented extra: pipeline_needs_llm

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:160
**Export:** pipeline_needs_llm

**Issue:** `SKILL.md:268` documents `pipeline_needs_llm`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `pipeline_needs_llm` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:160` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-028: Documented extra: pipelines

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/__init__.py:1
**Export:** pipelines

**Issue:** `SKILL.md:145` documents `pipelines`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `pipelines` is a documented extra, a name the source still declares at `cognee/modules/pipelines/__init__.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-029: Documented extra: raise_if_cognify_errored

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/cognify/cognify.py:83
**Export:** raise_if_cognify_errored

**Issue:** `references/core-workflow.md:221` documents `raise_if_cognify_errored`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `raise_if_cognify_errored` is a documented extra, a name the source still declares at `cognee/api/v1/cognify/cognify.py:83` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-030: Documented extra: remediation_for

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/remediation.py:146
**Export:** remediation_for

**Issue:** `SKILL.md:294` documents `remediation_for`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `remediation_for` is a documented extra, a name the source still declares at `cognee/exceptions/remediation.py:146` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-031: Documented extra: resolve_authorized_user_datasets

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/resolve_authorized_user_datasets.py:14
**Export:** resolve_authorized_user_datasets

**Issue:** `references/pipelines-and-datapoints.md:180` documents `resolve_authorized_user_datasets`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `resolve_authorized_user_datasets` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/resolve_authorized_user_datasets.py:14` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-033: Documented extra: setup_and_check_environment

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/setup_and_check_environment.py:28
**Export:** setup_and_check_environment

**Issue:** `references/full-api-reference.md:269` documents `setup_and_check_environment`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `setup_and_check_environment` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/setup_and_check_environment.py:28` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-034: Documented extra: task

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:124
**Export:** task

**Issue:** `references/pipelines-and-datapoints.md:35` documents `task`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `task` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:124` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-035: Documented extra: task_summary

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:169
**Export:** task_summary

**Issue:** `references/pipelines-and-datapoints.md:36` documents `task_summary`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `task_summary` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:169` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-036: Documented extra: tools

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/tools/tools.py:1
**Export:** tools

**Issue:** `SKILL.md:181` documents `tools`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `tools` is a documented extra, a name the source still declares at `cognee/api/v1/tools/tools.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-037: Documented extra: validate_pipeline_tasks

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/validate_pipeline_tasks.py:5
**Export:** validate_pipeline_tasks

**Issue:** `references/full-api-reference.md:269` documents `validate_pipeline_tasks`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_pipeline_tasks` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/validate_pipeline_tasks.py:5` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-038: Documented extra: validate_provider_config

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/preflight/config_preflight.py:185
**Export:** validate_provider_config

**Issue:** `SKILL.md:226` documents `validate_provider_config`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_provider_config` is a documented extra, a name the source still declares at `cognee/modules/preflight/config_preflight.py:185` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-039: Documented extra: visualize_graph_json

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/visualize/visualize.py:271
**Export:** visualize_graph_json

**Issue:** `references/full-api-reference.md:337` documents `visualize_graph_json`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `visualize_graph_json` is a documented extra, a name the source still declares at `cognee/api/v1/visualize/visualize.py:271` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-040: Documented extra: visualize_multi_user_graph

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/visualize/visualize.py:611
**Export:** visualize_multi_user_graph

**Issue:** `references/full-api-reference.md:339` documents `visualize_multi_user_graph`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `visualize_multi_user_graph` is a documented extra, a name the source still declares at `cognee/api/v1/visualize/visualize.py:611` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-041: Documented extra: visualize_semantic_json

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/visualize/visualize.py:317
**Export:** visualize_semantic_json

**Issue:** `references/full-api-reference.md:338` documents `visualize_semantic_json`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `visualize_semantic_json` is a documented extra, a name the source still declares at `cognee/api/v1/visualize/visualize.py:317` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-043: multi-denominator reporting: barrel vs documented surface

**Severity:** Info
**Category:** Coverage (multi-denominator)
**Source:** /home/armel/Projects/OSS/oms-wt-w6/skills/oms-cognee/1.6.2/oms-cognee/metadata.json

**Issue:** barrel=102, documented=86

**Remediation:** No action required: the barrel and the documented surface measure different sets by design, and the report records both counts.

### Discovery Quality

**Discovery Test:** PASS (3/3)

| # | Prompt | Selected Skill | Result |
|---|--------|----------------|--------|
| 1 | I've got a pile of meeting notes and PDFs, can you help me turn them into a knowledge graph my assistant can query later? | oms-cognee (high) | PASS |
| 2 | my support bot keeps losing what each customer told it last week — how do I give it long-term memory that's kept separate per customer? | oms-cognee (high) | PASS |
| 3 | run the memory thing on this transcript so the assistant can answer questions about the people and companies in it later | oms-cognee (high) | PASS |

Catalog: 4 skills (oms-cocoindex, oms-cognee, oms-storybook-react-vite, oms-uitripled). SKILL.md holds no organic trigger prompts, so the three prompts were synthesized from the skill's capability summary (§4b.1 fallback), naming no export, skill or library. Each router ran with no file or shell tools (`web-fetch` agent type). No description optimization hints: SKF Skill Check reported no description rule and Tessl Review did not run.
