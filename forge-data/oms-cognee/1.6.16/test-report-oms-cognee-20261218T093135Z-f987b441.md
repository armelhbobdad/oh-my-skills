---
workflowType: 'test-skill'
skillName: 'oms-cognee'
skillDir: 'skills/oms-cognee/1.6.16/oms-cognee'
runId: '20261218T093135Z-f987b441'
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
testDate: '2026-12-18T09:31:35Z'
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

report §4c then adds a "Claim Checks (advisory)" section at the end of the
report (check-claims.py writes it). It is advice, not one of the headings
above: no template needs it, and it moves no score or verdict.
-->

## Test Summary

**Skill:** oms-cognee
**Test Mode:** naive
**Forge Tier:** Deep

**Mode Rationale:** metadata.json records `skill_type: single`: an individual skill, so the test checks the public API surface and structural coherence; no coherence category is scored.

**Analysis Plan:**
- Coverage Check: documented names against the public API surface of the pinned source (v1.6.16, 29f88df7), signature accuracy and type coverage, with AST-backed extraction (Deep tier)
- Coherence Check: structural only (naive mode): SKILL.md and references consistency, code examples and links

## Coverage Analysis

**Tier:** Deep
**Source Access:** full
**Source Path:** /home/armel/.skf/workspace/repos/github.com/topoteretes/cognee
**Workspace Layout:** single package
**Denominator:** barrel

**Files Analyzed:** 55

### Export Coverage

| Export | Type | Documented | Signature | Source Location | Status |
|--------|------|------------|-----------|-----------------|--------|
| `COGXArchiveSource` | class | yes | yes | cognee/modules/migration/sources/cogx_archive.py:19 | PASS |
| `COGXConfidence` | class | yes | yes | cognee/modules/migration/cogx.py:137 | PASS |
| `COGXContributor` | class | yes | yes | cognee/modules/migration/cogx.py:154 | PASS |
| `COGXDocument` | class | yes | yes | cognee/modules/migration/cogx.py:230 | PASS |
| `COGXEntity` | class | yes | yes | cognee/modules/migration/cogx.py:265 | PASS |
| `COGXEpisode` | class | yes | yes | cognee/modules/migration/cogx.py:254 | PASS |
| `COGXEvidence` | class | yes | yes | cognee/modules/migration/cogx.py:121 | PASS |
| `COGXFact` | class | yes | yes | cognee/modules/migration/cogx.py:279 | PASS |
| `COGXManifest` | class | yes | yes | cognee/modules/migration/cogx.py:480 | PASS |
| `COGXMemory` | class | yes | yes | cognee/modules/migration/cogx.py:314 | PASS |
| `COGXMemoryBlock` | class | yes | yes | cognee/modules/migration/cogx.py:325 | PASS |
| `COGXOrigin` | class | yes | yes | cognee/modules/migration/cogx.py:108 | PASS |
| `COGXRawNode` | class | yes | yes | cognee/modules/migration/cogx.py:337 | PASS |
| `COGXRecord` | type | yes | - | cognee/modules/migration/cogx.py:349 | PASS |
| `COGXScope` | class | yes | yes | cognee/modules/migration/cogx.py:61 | PASS |
| `COGXTurn` | class | yes | yes | cognee/modules/migration/cogx.py:248 | PASS |
| `COGX_VERSION` | const | yes | - | cognee/modules/migration/cogx.py:23 | PASS |
| `CodeGraphConfig` | - | yes | - | - | WARN |
| `CogneeApiError` | - | yes | yes | - | WARN |
| `CogneeConfigurationError` | - | yes | - | - | WARN |
| `CogneeSystemError` | - | yes | - | - | WARN |
| `CogneeTransientError` | - | yes | - | - | WARN |
| `CogneeValidationError` | - | yes | yes | - | WARN |
| `ConflictDetail` | class | yes | yes | cognee/modules/conflicts/models.py:21 | PASS |
| `ConflictFact` | class | yes | yes | cognee/modules/conflicts/models.py:11 | PASS |
| `DataPoint` | - | yes | - | - | WARN |
| `DistillationResult` | - | yes | - | - | WARN |
| `Drop` | const | yes | - | cognee/pipelines/types.py:48 | PASS |
| `EXPORT_FORMATS` | const | yes | - | cognee/modules/migration/export.py:43 | PASS |
| `Edge` | - | yes | - | - | WARN |
| `ExportResult` | class | yes | yes | cognee/modules/migration/export.py:49 | PASS |
| `FeedbackEntry` | class | yes | - | cognee/memory/entries.py:141 | PASS |
| `GraphEdge` | class | yes | yes | cognee/modules/migration/snapshot.py:152 | PASS |
| `GraphSnapshot` | class | yes | yes | cognee/modules/migration/snapshot.py:161 | PASS |
| `GraphitiSource` | class | yes | - | cognee/modules/migration/sources/zep.py:136 | PASS |
| `IMPORT_MODES` | const | yes | - | cognee/modules/migration/sources/base.py:19 | PASS |
| `ImproveKwargs` | - | yes | - | - | WARN |
| `ImproveResult` | - | yes | - | - | WARN |
| `LLMGateway` | - | yes | - | - | WARN |
| `LettaSource` | class | yes | yes | cognee/modules/migration/sources/letta.py:72 | PASS |
| `Mem0Source` | class | yes | yes | cognee/modules/migration/sources/mem0.py:26 | PASS |
| `MemoryEntry` | type | yes | - | cognee/memory/entries.py:213 | PASS |
| `MemorySource` | class | yes | yes | cognee/modules/migration/sources/base.py:36 | PASS |
| `MemoryStatus` | - | yes | - | - | WARN |
| `PipelineContext` | - | yes | - | - | WARN |
| `PipelineRunCompleted` | - | yes | yes | - | WARN |
| `PipelineRunErrored` | - | yes | yes | - | WARN |
| `PipelineRunInfo` | - | yes | - | - | WARN |
| `PipelineRunStarted` | - | yes | yes | - | WARN |
| `PushResult` | class | yes | yes | cognee/api/v1/push/push.py:26 | PASS |
| `QAEntry` | class | yes | - | cognee/memory/entries.py:64 | PASS |
| `RememberKwargs` | - | yes | - | - | WARN |
| `RememberResult` | class | yes | - | cognee/api/v1/remember/remember.py:1055 | PASS |
| `SearchType` | class | yes | - | cognee/modules/search/types/SearchType.py:16 | PASS |
| `SessionModelUsage` | class | yes | - | cognee/modules/session_lifecycle/models.py:125 | PASS |
| `SessionRecord` | class | yes | - | cognee/modules/session_lifecycle/models.py:19 | PASS |
| `Task` | class | yes | yes | cognee/modules/pipelines/tasks/task.py:208 | PASS |
| `TaskSpec` | - | yes | - | - | WARN |
| `TraceEntry` | class | yes | - | cognee/memory/entries.py:105 | PASS |
| `UpdateResult` | - | yes | - | - | WARN |
| `ValidationIssue` | class | yes | yes | cognee/api/v1/validate/validate.py:99 | PASS |
| `ValidationReport` | class | yes | yes | cognee/api/v1/validate/validate.py:105 | PASS |
| `ValidationStatus` | class | yes | - | cognee/api/v1/validate/validate.py:93 | PASS |
| `ZepSource` | class | yes | yes | cognee/modules/migration/sources/zep.py:57 | PASS |
| `__version__` | - | yes | - | - | WARN |
| `add` | function | yes | yes | cognee/api/v1/add/add.py:51 | PASS |
| `add_data_points` | - | yes | - | - | WARN |
| `agent_memory` | function | yes | yes | cognee/modules/agent_memory/decorator.py:29 | PASS |
| `agents` | class | yes | - | cognee/api/v1/agents/agents.py:40 | PASS |
| `apply_write_proposal` | function | yes | yes | cognee/api/v1/tools/tools.py:111 | PASS |
| `build_snapshot` | function | yes | yes | cognee/modules/migration/snapshot.py:243 | PASS |
| `clear_traces` | function | yes | yes | cognee/modules/observability/trace_context.py:121 | PASS |
| `cognee_network_visualization` | function | yes | yes | cognee/modules/visualization/cognee_network_visualization.py:154 | PASS |
| `cognify` | function | yes | yes | cognee/api/v1/cognify/cognify.py:414 | PASS |
| `config` | class | yes | - | cognee/api/v1/config/config.py:180 | PASS |
| `datapoint_registry` | function | yes | yes | cognee/modules/migration/snapshot.py:39 | PASS |
| `datasets` | class | yes | - | cognee/api/v1/datasets/datasets.py:272 | PASS |
| `delete` | function | yes | yes | cognee/api/v1/delete/__init__.py:12 | PASS |
| `disable_tracing` | function | yes | yes | cognee/modules/observability/trace_context.py:43 | PASS |
| `disconnect` | function | yes | yes | cognee/api/v1/serve/disconnect.py:8 | PASS |
| `enable_tracing` | function | yes | yes | cognee/modules/observability/trace_context.py:18 | PASS |
| `exceptions` | - | yes | - | - | WARN |
| `export` | function | yes | yes | cognee/api/v1/export/export.py:16 | PASS |
| `export_dataset` | function | yes | yes | cognee/modules/migration/export.py:516 | PASS |
| `find_remediation` | - | yes | yes | - | WARN |
| `forget` | function | yes | yes | cognee/api/v1/forget/forget.py:36 | PASS |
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
| `improve` | function | yes | yes | cognee/api/v1/improve/improve.py:150 | PASS |
| `list_conflicts` | function | yes | yes | cognee/modules/conflicts/methods.py:108 | PASS |
| `list_sql_connections` | function | yes | yes | cognee/api/v1/tools/tools.py:65 | PASS |
| `list_write_proposals` | function | yes | yes | cognee/api/v1/tools/tools.py:101 | PASS |
| `logger` | const | yes | - | cognee/__init__.py:34 | PASS |
| `memify` | function | yes | yes | cognee/api/v1/memify/memify.py:149 | PASS |
| `pipeline_needs_llm` | - | yes | yes | - | WARN |
| `pipelines` | - | yes | - | - | WARN |
| `propose_sql_write` | function | yes | yes | cognee/api/v1/tools/tools.py:81 | PASS |
| `prune` | class | yes | - | cognee/api/v1/prune/prune.py:5 | PASS |
| `push` | function | yes | yes | cognee/api/v1/push/push.py:97 | PASS |
| `raise_if_cognify_errored` | - | yes | yes | - | WARN |
| `read_archive` | function | yes | yes | cognee/modules/migration/cogx.py:628 | PASS |
| `read_manifest` | function | yes | yes | cognee/modules/migration/cogx.py:582 | PASS |
| `recall` | function | yes | yes | cognee/api/v1/recall/recall.py:620 | PASS |
| `register_sql_connection` | function | yes | yes | cognee/api/v1/tools/tools.py:27 | PASS |
| `rehydrate_node` | function | yes | yes | cognee/modules/migration/snapshot.py:116 | PASS |
| `reject_write_proposal` | function | yes | yes | cognee/api/v1/tools/tools.py:128 | PASS |
| `remediation_for` | - | yes | yes | - | WARN |
| `remember` | function | yes | yes | cognee/api/v1/remember/remember.py:1355 | PASS |
| `remove_sql_connection` | function | yes | yes | cognee/api/v1/tools/tools.py:73 | PASS |
| `report` | function | yes | yes | cognee/api/v1/report/report.py:13 | PASS |
| `resolve_authorized_user_datasets` | - | yes | yes | - | WARN |
| `resolve_conflict` | function | yes | yes | cognee/modules/conflicts/methods.py:148 | PASS |
| `run_custom_pipeline` | function | yes | yes | cognee/modules/run_custom_pipeline/run_custom_pipeline.py:15 | PASS |
| `run_migrations` | - | yes | - | - | WARN |
| `run_pipeline` | function | yes | yes | cognee/modules/pipelines/operations/pipeline.py:77 | PASS |
| `run_tasks` | function | yes | yes | cognee/modules/pipelines/operations/run_tasks.py:166 | PASS |
| `run_tasks_parallel` | function | yes | yes | cognee/modules/pipelines/operations/run_parallel.py:8 | PASS |
| `search` | function | yes | yes | cognee/api/v1/search/search.py:45 | PASS |
| `serve` | function | yes | yes | cognee/api/v1/serve/serve.py:17 | PASS |
| `session` | - | yes | - | cognee/api/v1/session/__init__.py:8 | PASS |
| `setup_and_check_environment` | - | yes | yes | - | WARN |
| `start_ui` | function | yes | yes | cognee/api/v1/ui/ui.py:514 | PASS |
| `task` | - | yes | yes | - | WARN |
| `task_summary` | - | yes | yes | - | WARN |
| `tools` | - | yes | - | - | WARN |
| `update` | function | yes | yes | cognee/api/v1/update/update.py:42 | PASS |
| `validate` | function | yes | yes | cognee/api/v1/validate/validate.py:198 | PASS |
| `validate_pipeline_tasks` | - | yes | yes | - | WARN |
| `validate_provider_config` | - | yes | - | - | WARN |
| `visualization_server` | function | yes | yes | cognee/api/v1/visualize/start_visualization_server.py:6 | PASS |
| `visualize` | function | yes | - | cognee/api/v1/visualize/visualize.py:194 | PASS |
| `visualize_graph` | function | yes | yes | cognee/api/v1/visualize/visualize.py:194 | PASS |
| `visualize_graph_json` | - | yes | yes | - | WARN |
| `visualize_memory_provenance` | function | yes | yes | cognee/api/v1/visualize/memory_provenance.py:899 | PASS |
| `visualize_multi_user_graph` | - | yes | yes | - | WARN |
| `visualize_semantic_json` | - | yes | yes | - | WARN |

### Coverage Summary

- **Exports Found:** 99
- **Documented:** 99 (100%)
- **Missing Documentation:** 0
- **Signature Mismatches:** 0
- **Stale Documentation:** 46, documented extras included
- **Scoring Warnings:**
  - Type Coverage leaves out each name the stale-scope guard restored or the extraction recorded with no kind, such as an extraction gap (the provenance map, when one is given, gives it no kind Type Coverage reads at its file): `session`
- **Borderline Calls:**
  - `COGXDocument` (SKILL.md:203), inventory reader: the row introduces the COGX 0.2 header as "all optional", so each of its 16 members carries the marker `optional` in the shared text, for all six record types of the row (COGXDocument, COGXEpisode, COGXEntity, COGXFact, COGXMemory, COGXMemoryBlock); left open by: the shared text first, the members the place states once without the words that introduce them, then `; `, then the name's own members as the skill writes them; the other reading gives: the 16 header names written bare beside members with defaults would claim to be required: a Critical signature-mismatch for each of the six record types
  - `update` (SKILL.md:137), inventory reader: "`data_id`, `data`, `dataset_id` required → `dict`" is a partial list of bare names with its return type; left open by: a parameter list written for the row's name (`clear_saved: bool = False`) is still that name's form; the other reading gives: three mentions and a form that writes only a return_type: no gap
  - `run_tasks_parallel` (SKILL.md:311), inventory reader: "it returns a `Task`" in a parenthetical about which names are not coroutines describes the function and is no form, and both references say the same beside the declared annotation; left open by: a form that writes only a `return_type` gives no `at`, so it is compared as one whose citations name no declaration; the other reading gives: a return-only form `Task` against the references' `-> Callable[[Any], Generator[Any, Any, Any]]`: a split-body mismatch, and an annotation-contradicted return in the signature check
  - `cognee-cli remember` (SKILL.md:318), inventory reader: the fenced quick reference under the sentence that puts the CLI outside the skill's scope is another place, so its seven commands get entries; left open by: A sentence saying the skill does not cover a name ("out of scope for this skill", "not covered here") does not document it and gives it no entry, whatever form it writes the name in; any other place that documents the name (a form, `methods`, `properties` or `fields` of it, a heading that opens with it, an export table's first cell or a fenced declaration of it, or a place `inventory-floor.json` gives it) still gives it one; the other reading gives: no entry for the seven commands: no gap, since no source declaration is compared with a command
  - `pipelines` (SKILL.md:145), inventory reader: no kind names a module or a namespace object, so `pipelines`, `tools`, `exceptions` and `session` are data constants with no signature; left open by: each `kind` is one of `function`, `class`, `type`, `constant`, `hook`, `interface`, `method`, `struct`, `enum`, `trait`, `macro`, `adapter`, `command` or `tool`; the other reading gives: another kind with no form: no gap
  - `task` (references/pipelines-and-datapoints.md:117), inventory reader: the heading `### task() deferred-call sugar (TaskSpec / BoundTask)` writes `task()` outside a code span and is still that form, an empty call; left open by: a heading or an export table's first cell that writes `name()` is a form, recorded as written; the other reading gives: a mention with no entry: no gap
  - `set` (references/config.md:98), inventory reader: the fenced `cognee.config.set(key: str, value, persist: bool = False)` writes parameter types, so it is a signature and not a call: its list is in `params` (so are `get` and `get_all` at lines 112 and 113); left open by: A function's, a method's or a class's form the skill writes as a call expression of its own name (after `await`, `new` or an assignment, through a receiver or module path such as `coco.`, or as a statement in a fenced example; ...) is recorded whole in `usage_signature`; the other reading gives: a usage read as a call of the same arguments: no gap
  - `ImproveResult` (SKILL.md:159), inventory reader: a place that also writes the returned type's members gives it an entry with them (ImproveResult, RememberKwargs, ImproveKwargs, UpdateResult, CodeGraphConfig, MemoryStatus, DistillationResult, PipelineContext); left open by: a name a sentence gives only as what a call returns, raises or takes (`DryRunEstimate`); the other reading gives: a mention with no entry: no gap
  - `RememberResult` (cognee/api/v1/remember/remember.py:1055), signature judge: an instance attribute the class's own `__init__` assigns (`self.status = status`, `self.error: str | None = None`) is a member the class declares, so the 17 attributes listed at SKILL.md:157 and SKILL.md:284 exist beside the `session_id` property; left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes, read as Annotations reads a parameter's type and by Equivalent spellings, when it writes one; the other reading gives: only class-body members would count: an Info doc_error at each of SKILL.md:157 and SKILL.md:284 for the 17 attributes, no signature mismatch
  - `MemorySource` (cognee/modules/migration/sources/base.py:85), signature judge: The item `async records()` (SKILL.md:194) claims only that MemorySource has a member `records`, which it declares at line 85; the `async` before the name is not compared, since no rule says whether a methods item's `async` is a claim. The skill's sentence is about what subclasses implement, and every built-in source does declare `async def records`; left open by: each `methods` item names a member the declaration has, found as a method's form finds its owner's member (below: through an instance's class or an annotated const's type, along the method resolution order, or declared outside the owner's body), its parameters left to a method's own check; the other reading gives: An Info one: a doc_errors item at SKILL.md:194, since the abstract method is declared `def records(self) -> AsyncIterator[COGXRecord]`, with no `async`
  - `run_pipeline` (cognee/pipelines/__init__.py:31), signature judge: Read word for word: cognee/pipelines/__init__.py holds no module-level definition or import of run_pipeline, so the import at references/pipelines-and-datapoints.md:237 is reported as a doc_errors item, although the module's __getattr__ resolves the name from _LEGACY_IMPORTS (to operations/run_pipeline.py:37) and __all__ lists it. The rule does not mention a module __getattr__; left open by: An import's module must export the name (Python: bind it at module level, by a definition or an import; TS/JS: export it, by a declaration, an export list or a re-export), resolved in the source tree; the other reading gives: no mismatch: a name that a module __getattr__ supplies and __all__ lists counts as exported, so the Info doc_errors item is not reported
  - `task` (cognee/pipelines/__init__.py:31), signature judge: Read word for word: cognee/pipelines/__init__.py holds no module-level definition or import of task, so the imports at references/pipelines-and-datapoints.md:120 and :237 are reported as two doc_errors items, although the module's __getattr__ resolves the name from _LEGACY_IMPORTS (to tasks/task.py:132) and __all__ lists it. The rule does not mention a module __getattr__; left open by: An import's module must export the name (Python: bind it at module level, by a definition or an import; TS/JS: export it, by a declaration, an export list or a re-export), resolved in the source tree; the other reading gives: no mismatch: a name that a module __getattr__ supplies and __all__ lists counts as exported, so the two Info doc_errors items are not reported
  - `Task` (cognee/modules/pipelines/tasks/task.py:208), signature judge: accepts_ctx (references/full-api-reference.md:619) is assigned as self.accepts_ctx in Task.__init__ (lines 298 and 300) and has no class-level annotation; an instance attribute the class's own __init__ sets is read as a member the class declares, so nothing is reported; left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes; the other reading gives: an Info one: a doc_errors item saying the class body declares no accepts_ctx
- **Scoped Out by the Brief:** `SessionNodeSetConflictError` (cognee/infrastructure/session/session_node_set.py:64), `describe_resolution` (cognee/shared/env_file.py:127), `load_env_file` (cognee/shared/env_file.py:112), `run_migrations` (cognee/run_migrations.py:18), `setup_logging` (cognee/shared/logging_utils.py:345), `start_visualization_server` (cognee/shared/utils.py:734), `wait_for_background_tasks` (cognee/infrastructure/background_tasks.py:109)
- **Nested Entry Points:** `cognee/api/v1/api_keys/routers/__init__.py` inside `cognee/__init__.py`: `get_api_key_management_router`; `cognee/api/v1/cloud/routers/__init__.py` inside `cognee/__init__.py`: `get_checks_router`; `cognee/api/v1/permissions/routers/__init__.py` inside `cognee/__init__.py`: `get_permissions_router`; `cognee/api/v1/settings/routers/__init__.py` inside `cognee/__init__.py`: `get_settings_router`
- **Extraction Gaps:** `COGXRecord` (cognee/modules/migration/cogx.py:349), `COGX_VERSION` (cognee/modules/migration/cogx.py:23), `Drop` (cognee/pipelines/types.py:48), `EXPORT_FORMATS` (cognee/modules/migration/export.py:43), `IMPORT_MODES` (cognee/modules/migration/sources/base.py:19), `MemoryEntry` (cognee/memory/entries.py:213), `logger` (cognee/__init__.py:34), `session` (cognee/api/v1/session/__init__.py:8)

### Category Scores

| Category | Score |
|----------|-------|
| Export Coverage | 100% |
| Signature Accuracy | 100% |
| Type Coverage | 100% |

**Notes:**

- Provenance line check: source lines not checked for 3 of 110 entries: no definition-line rule for their file or export type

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

**Exports Cross-Checked:** 153
**Mismatches Found:** 0

## External Validation

### SKF Skill Check
- **Validated:** yes
- **Quality Score:** 90/100
- **Errors:** 0
- **Warnings:** 1
- **Diagnostics:** body.max_tokens (warn) at SKILL.md:1: body token estimate 7446 exceeds max 5000

### Tessl Review
- **Result:** off: set tessl_review_workspace in preferences.yaml to enable

### Combined External Score
- **External Validation Score:** 90.0%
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

**Checked:** Export Coverage against the surface on the Coverage Analysis section's Denominator line, Signature Accuracy, Type Coverage and External Validation
**Not checked:** what the prose says a call does, other than whether it is async or sync (compared with the examples), and whether the examples run (no step runs them)

**Threshold Source:** bundled default (80%)
**Weight Distribution:** naive (redistributed)
**Tier Adjustment:** none
**External Validators:** SKF Skill Check only
**Analysis Confidence:** full
**Tooling Status:** ok

## Gap Report

**Total Gaps:** 50
**Blocking (Critical + High):** 0
**Non-blocking (Medium + Low + Info):** 50

### Remediation Summary

| Severity | Count | Estimated Effort |
|----------|-------|------------------|
| Critical | 0 | None |
| High | 0 | None |
| Medium | 1 | stale-documentation (1): check each name against the source and the brief's scope, then update or remove its documentation or fix the scope (Update Skill does not repair it) |
| Low | 1 | external-validator (1): apply each SKF Skill Check diagnostic or Tessl Review suggestion to SKILL.md as its remediation says, or make SKF Skill Check run again when it did not run |
| Info | 48 | observation (48): apply each only when you agree, as its remediation says, since it is advisory (a documented extra needs no change) |
| **Total** | **50** | |

### GAP-040: Stale documentation: run_migrations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** SKILL.md:148
**Export:** run_migrations

**Issue:** `SKILL.md:148` documents `run_migrations`, which the entry point `cognee/__init__.py` exports and `cognee/run_migrations.py:18` defines, a file `forge-data/oms-cognee/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `run_migrations` belongs on the surface: `forge-data/oms-cognee/skill-brief.yaml` scopes out `cognee/run_migrations.py:18`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `cognee/run_migrations.py` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `cognee/run_migrations.py` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `run_migrations` at SKILL.md:148.

### GAP-050: SKF Skill Check: body.max_tokens

**Severity:** Low
**Category:** External (external-validator)
**Source:** SKILL.md:1

**Issue:** body token estimate 7446 exceeds max 5000

**Remediation:** Reduce body to ~5000 tokens or fewer. Token count is a whitespace-split approximation.

### GAP-001: Not checked by script: run_pipeline

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/pipelines-and-datapoints.md:237
**Export:** run_pipeline

**Issue:** the skill documents `run_pipeline` at `references/pipelines-and-datapoints.md:237` otherwise than the source: cognee.pipelines binds no run_pipeline at module level by a definition or an import; it supplies the name lazily through its module __getattr__ (_LEGACY_IMPORTS, line 27, to cognee.modules.pipelines.operations.run_pipeline) and lists it in __all__, so the documented import still resolves at run time (`cognee/pipelines/__init__.py:31`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-002: Not checked by script: task

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/pipelines-and-datapoints.md:120
**Export:** task

**Issue:** the skill documents `task` at `references/pipelines-and-datapoints.md:120` otherwise than the source: cognee.pipelines binds no task at module level by a definition or an import; it supplies the name lazily through its module __getattr__ (_LEGACY_IMPORTS, line 24, to cognee.modules.pipelines.tasks.task) and lists it in __all__, so the documented import still resolves at run time (`cognee/pipelines/__init__.py:31`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-003: Not checked by script: task

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/pipelines-and-datapoints.md:237
**Export:** task

**Issue:** the skill documents `task` at `references/pipelines-and-datapoints.md:237` otherwise than the source: cognee.pipelines binds no task at module level by a definition or an import; it supplies the name lazily through its module __getattr__ (_LEGACY_IMPORTS, line 24, to cognee.modules.pipelines.tasks.task) and lists it in __all__, so the documented import still resolves at run time (`cognee/pipelines/__init__.py:31`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-004: Documented extra: CodeGraphConfig

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/tasks/code_graph/config.py:10
**Export:** CodeGraphConfig

**Issue:** `references/full-api-reference.md:78` documents `CodeGraphConfig`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CodeGraphConfig` is a documented extra, a name the source still declares at `cognee/tasks/code_graph/config.py:10` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-005: Documented extra: CogneeApiError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:10
**Export:** CogneeApiError

**Issue:** `SKILL.md:298` documents `CogneeApiError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeApiError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:10` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-006: Documented extra: CogneeConfigurationError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:99
**Export:** CogneeConfigurationError

**Issue:** `SKILL.md:110` documents `CogneeConfigurationError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeConfigurationError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:99` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-007: Documented extra: CogneeSystemError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:69
**Export:** CogneeSystemError

**Issue:** `SKILL.md:299` documents `CogneeSystemError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeSystemError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:69` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-008: Documented extra: CogneeTransientError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:114
**Export:** CogneeTransientError

**Issue:** `SKILL.md:302` documents `CogneeTransientError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeTransientError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:114` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-009: Documented extra: CogneeValidationError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:84
**Export:** CogneeValidationError

**Issue:** `SKILL.md:184` documents `CogneeValidationError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeValidationError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:84` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-010: Documented extra: DataPoint

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/low_level.py:2
**Export:** DataPoint

**Issue:** `SKILL.md:292` documents `DataPoint`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DataPoint` is a documented extra, a name the source still declares at `cognee/low_level.py:2` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-011: Documented extra: DistillationResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/session_distillation/models.py:232
**Export:** DistillationResult

**Issue:** `references/full-api-reference.md:443` documents `DistillationResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DistillationResult` is a documented extra, a name the source still declares at `cognee/modules/session_distillation/models.py:232` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-012: Documented extra: Edge

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/formats.py:15
**Export:** Edge

**Issue:** `SKILL.md:228` documents `Edge`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Edge` is a documented extra, a name the source still declares at `cognee/modules/migration/formats.py:15` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-013: Documented extra: ImproveKwargs

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/improve/improve.py:90
**Export:** ImproveKwargs

**Issue:** `SKILL.md:159` documents `ImproveKwargs`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ImproveKwargs` is a documented extra, a name the source still declares at `cognee/api/v1/improve/improve.py:90` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-014: Documented extra: ImproveResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/improve/result.py:225
**Export:** ImproveResult

**Issue:** `SKILL.md:104` documents `ImproveResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ImproveResult` is a documented extra, a name the source still declares at `cognee/modules/improve/result.py:225` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-015: Documented extra: LLMGateway

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/infrastructure/llm/LLMGateway.py:176
**Export:** LLMGateway

**Issue:** `references/pipelines-and-datapoints.md:451` documents `LLMGateway`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LLMGateway` is a documented extra, a name the source still declares at `cognee/infrastructure/llm/LLMGateway.py:176` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-016: Documented extra: MemoryStatus

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/cognify/memory_status.py:79
**Export:** MemoryStatus

**Issue:** `references/full-api-reference.md:270` documents `MemoryStatus`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MemoryStatus` is a documented extra, a name the source still declares at `cognee/modules/cognify/memory_status.py:79` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-017: Documented extra: PipelineContext

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineContext.py:6
**Export:** PipelineContext

**Issue:** `SKILL.md:278` documents `PipelineContext`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineContext` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineContext.py:6` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-018: Documented extra: PipelineRunCompleted

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:84
**Export:** PipelineRunCompleted

**Issue:** `references/full-api-reference.md:308` documents `PipelineRunCompleted`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunCompleted` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:84` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-019: Documented extra: PipelineRunErrored

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:97
**Export:** PipelineRunErrored

**Issue:** `references/core-workflow.md:112` documents `PipelineRunErrored`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunErrored` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:97` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-020: Documented extra: PipelineRunInfo

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:35
**Export:** PipelineRunInfo

**Issue:** `references/full-api-reference.md:640` documents `PipelineRunInfo`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunInfo` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:35` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-021: Documented extra: PipelineRunStarted

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:76
**Export:** PipelineRunStarted

**Issue:** `references/full-api-reference.md:308` documents `PipelineRunStarted`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunStarted` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:76` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-022: Documented extra: RememberKwargs

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/remember/remember.py:118
**Export:** RememberKwargs

**Issue:** `SKILL.md:156` documents `RememberKwargs`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RememberKwargs` is a documented extra, a name the source still declares at `cognee/api/v1/remember/remember.py:118` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-023: Documented extra: TaskSpec

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:37
**Export:** TaskSpec

**Issue:** `references/pipelines-and-datapoints.md:36` documents `TaskSpec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TaskSpec` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:37` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-024: Documented extra: UpdateResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/update/result.py:37
**Export:** UpdateResult

**Issue:** `references/core-workflow.md:424` documents `UpdateResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `UpdateResult` is a documented extra, a name the source still declares at `cognee/api/v1/update/result.py:37` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-025: Documented extra: __version__

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/__init__.py:22
**Export:** __version__

**Issue:** `SKILL.md:149` documents `__version__`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `__version__` is a documented extra, a name the source still declares at `cognee/__init__.py:22` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-026: Documented extra: add_data_points

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/tasks/storage/add_data_points.py:91
**Export:** add_data_points

**Issue:** `references/core-workflow.md:220` documents `add_data_points`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `add_data_points` is a documented extra, a name the source still declares at `cognee/tasks/storage/add_data_points.py:91` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-027: Documented extra: exceptions

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/__init__.py:1
**Export:** exceptions

**Issue:** `SKILL.md:296` documents `exceptions`, which the enumerated source API surface lacks and the source still declares; of the 7 files that declare it, the skill cites only the package `cognee/exceptions/__init__.py` and its same-named module `cognee/exceptions/exceptions.py`, so the gap is at the package

**Remediation:** No change: `exceptions` is a documented extra, a name the source still declares at `cognee/exceptions/__init__.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-028: Documented extra: find_remediation

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/remediation.py:131
**Export:** find_remediation

**Issue:** `SKILL.md:304` documents `find_remediation`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `find_remediation` is a documented extra, a name the source still declares at `cognee/exceptions/remediation.py:131` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-029: Documented extra: generate_pipeline_id

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/utils/generate_pipeline_id.py:4
**Export:** generate_pipeline_id

**Issue:** `references/pipelines-and-datapoints.md:289` documents `generate_pipeline_id`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `generate_pipeline_id` is a documented extra, a name the source still declares at `cognee/modules/pipelines/utils/generate_pipeline_id.py:4` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-030: Documented extra: get_default_tasks

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/cognify/cognify.py:1214
**Export:** get_default_tasks

**Issue:** `references/core-workflow.md:210` documents `get_default_tasks`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_default_tasks` is a documented extra, a name the source still declares at `cognee/api/v1/cognify/cognify.py:1214` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-031: Documented extra: get_errored_run_info

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:118
**Export:** get_errored_run_info

**Issue:** `references/full-api-reference.md:648` documents `get_errored_run_info`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_errored_run_info` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:118` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-032: Documented extra: get_pipeline_executor

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/pipeline_execution_mode.py:156
**Export:** get_pipeline_executor

**Issue:** `references/pipelines-and-datapoints.md:343` documents `get_pipeline_executor`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_pipeline_executor` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/pipeline_execution_mode.py:156` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-033: Documented extra: graph_model_from_spec

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/graph_models/compiler.py:132
**Export:** graph_model_from_spec

**Issue:** `references/full-api-reference.md:323` documents `graph_model_from_spec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `graph_model_from_spec` is a documented extra, a name the source still declares at `cognee/modules/graph_models/compiler.py:132` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-034: Documented extra: graph_spec_to_json_schema

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/graph_models/compiler.py:116
**Export:** graph_spec_to_json_schema

**Issue:** `references/full-api-reference.md:323` documents `graph_spec_to_json_schema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `graph_spec_to_json_schema` is a documented extra, a name the source still declares at `cognee/modules/graph_models/compiler.py:116` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-035: Documented extra: pipeline_needs_llm

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:180
**Export:** pipeline_needs_llm

**Issue:** `SKILL.md:278` documents `pipeline_needs_llm`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `pipeline_needs_llm` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:180` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-036: Documented extra: pipelines

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/__init__.py:1
**Export:** pipelines

**Issue:** `SKILL.md:145` documents `pipelines`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `pipelines` is a documented extra, a name the source still declares at `cognee/modules/pipelines/__init__.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-037: Documented extra: raise_if_cognify_errored

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/cognify/cognify.py:121
**Export:** raise_if_cognify_errored

**Issue:** `references/core-workflow.md:244` documents `raise_if_cognify_errored`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `raise_if_cognify_errored` is a documented extra, a name the source still declares at `cognee/api/v1/cognify/cognify.py:121` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-038: Documented extra: remediation_for

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/remediation.py:146
**Export:** remediation_for

**Issue:** `SKILL.md:304` documents `remediation_for`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `remediation_for` is a documented extra, a name the source still declares at `cognee/exceptions/remediation.py:146` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-039: Documented extra: resolve_authorized_user_datasets

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/resolve_authorized_user_datasets.py:14
**Export:** resolve_authorized_user_datasets

**Issue:** `references/pipelines-and-datapoints.md:194` documents `resolve_authorized_user_datasets`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `resolve_authorized_user_datasets` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/resolve_authorized_user_datasets.py:14` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-041: Documented extra: setup_and_check_environment

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/setup_and_check_environment.py:28
**Export:** setup_and_check_environment

**Issue:** `references/full-api-reference.md:310` documents `setup_and_check_environment`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `setup_and_check_environment` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/setup_and_check_environment.py:28` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-042: Documented extra: task

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:132
**Export:** task

**Issue:** `references/pipelines-and-datapoints.md:35` documents `task`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `task` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:132` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-043: Documented extra: task_summary

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:189
**Export:** task_summary

**Issue:** `references/pipelines-and-datapoints.md:36` documents `task_summary`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `task_summary` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:189` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-044: Documented extra: tools

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/tools/tools.py:1
**Export:** tools

**Issue:** `SKILL.md:181` documents `tools`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `tools` is a documented extra, a name the source still declares at `cognee/api/v1/tools/tools.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-045: Documented extra: validate_pipeline_tasks

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/validate_pipeline_tasks.py:5
**Export:** validate_pipeline_tasks

**Issue:** `references/full-api-reference.md:310` documents `validate_pipeline_tasks`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_pipeline_tasks` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/validate_pipeline_tasks.py:5` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-046: Documented extra: validate_provider_config

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/preflight/config_preflight.py:186
**Export:** validate_provider_config

**Issue:** `SKILL.md:234` documents `validate_provider_config`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_provider_config` is a documented extra, a name the source still declares at `cognee/modules/preflight/config_preflight.py:186` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-047: Documented extra: visualize_graph_json

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/visualize/visualize.py:272
**Export:** visualize_graph_json

**Issue:** `references/full-api-reference.md:378` documents `visualize_graph_json`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `visualize_graph_json` is a documented extra, a name the source still declares at `cognee/api/v1/visualize/visualize.py:272` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-048: Documented extra: visualize_multi_user_graph

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/visualize/visualize.py:584
**Export:** visualize_multi_user_graph

**Issue:** `references/full-api-reference.md:380` documents `visualize_multi_user_graph`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `visualize_multi_user_graph` is a documented extra, a name the source still declares at `cognee/api/v1/visualize/visualize.py:584` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-049: Documented extra: visualize_semantic_json

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/visualize/visualize.py:318
**Export:** visualize_semantic_json

**Issue:** `references/full-api-reference.md:379` documents `visualize_semantic_json`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `visualize_semantic_json` is a documented extra, a name the source still declares at `cognee/api/v1/visualize/visualize.py:318` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### Discovery Quality

**Discovery Test:** PASS (3/3)

| # | Prompt | Selected Skill | Result |
|---|--------|----------------|--------|
| 1 | hey, our support bot keeps forgetting what people told it last week. can you make it save those chats somewhere and bring them back up when the same customer returns, without mixing customers together? | oms-cognee (high confidence) | PASS |
| 2 | I've got a folder of contracts and a few web pages my boss sent. I want my assistant to learn who is connected to what in there so I can ask it questions about them later, in python | oms-cognee (medium confidence) | PASS |
| 3 | can you draw me a picture of everything the assistant has learned so far? I want to see which document each fact came from | oms-cognee (low confidence) | PASS |

## Claim Checks (advisory)

Deterministic checks of the package against itself: no model ran and nothing was fetched. They are advice: no finding here changes the score, the verdict, the hard gate or the exit code, and none is in the Gap Report.

- **Checked:** package disagrees with itself (tier count, item total, T2 annotations, list count, corrected count); doc provenance not pinned (moving branch in doc_sources, moving branch in a citation, unversioned docs page); history stated as present (older version stated as current, contradicted by a later note)
- **Findings:** package disagrees with itself 0, doc provenance not pinned 4, history stated as present 0

| # | Where | Shape | Finding |
|---|---|---|---|
| 1 | `SKILL.md:30` | doc provenance not pinned | [EXT:https://docs.cognee.ai/getting-started/quickstart] cites a docs page whose URL names no version, and no doc_sources entry records it with a content hash and fetch date: the claim cannot be re-checked at v1.6.16 |
| 2 | `SKILL.md:116` | doc provenance not pinned | [EXT:https://docs.cognee.ai/guides/custom-tasks-pipelines] (4 citations) cites a docs page whose URL names no version, and no doc_sources entry records it with a content hash and fetch date: the claim cannot be re-checked at v1.6.16 |
| 3 | `SKILL.md:294` | doc provenance not pinned | [EXT:https://docs.cognee.ai/guides/custom-data-models] (4 citations) cites a docs page whose URL names no version, and no doc_sources entry records it with a content hash and fetch date: the claim cannot be re-checked at v1.6.16 |
| 4 | `SKILL.md:308` | doc provenance not pinned | [EXT:https://docs.cognee.ai/core-concepts/overview] cites a docs page whose URL names no version, and no doc_sources entry records it with a content hash and fetch date: the claim cannot be re-checked at v1.6.16 |
