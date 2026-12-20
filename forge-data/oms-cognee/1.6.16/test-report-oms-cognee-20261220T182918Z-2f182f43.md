---
workflowType: 'test-skill'
skillName: 'oms-cognee'
skillDir: 'skills/oms-cognee/1.6.16/oms-cognee'
runId: '20261220T182918Z-2f182f43'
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
testDate: '2026-12-20T18:29:18Z'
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

**Mode Rationale:** metadata.json records `skill_type: "single"`, an individual skill, so the run tests API-surface coverage and the structural coherence of SKILL.md and its references; a stack skill would take contextual mode.

**Analysis Plan:**
- Coverage Check: the public API surface of cognee v1.6.16 read from the source clone at the pinned commit, compared with what SKILL.md and references/ document, with signature and type accuracy (Deep tier)
- Coherence Check: structural validation of SKILL.md and references/ only; naive mode scores no coherence category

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
| `classify_documents` | - | yes | - | - | WARN |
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
- **Stale Documentation:** 47, documented extras included
- **Scoring Warnings:**
  - Type Coverage leaves out each name the stale-scope guard restored or the extraction recorded with no kind, such as an extraction gap (the provenance map, when one is given, gives it no kind Type Coverage reads at its file): `session`
- **Borderline Calls:**
  - `ConflictDetail` (references/full-api-reference.md:473), inventory reader: the bullet's separate code spans (`id: UUID`, ..., `resolution_source: Literal["review", "user"] = "review"`, ..., `write_pending: bool = False`) are the class's `fields`, not a parameter list, so they claim names and types and no optionality; left open by: Once a list states optionality for any member, each member it writes with no mark, unless it is rest or variadic, claims to be required; the other reading gives: read as one typed parameter list, `facts`, `selected_fact_id`, `selected_fact`, `resolved_by`, `resolved_at`, `resolution_reason` and `kept_fact_ids` claim to be required where SKILL.md:185 writes a default for each: a split-body mismatch, and a Critical signature-mismatch against a source that defaults them
  - `COGXDocument` (SKILL.md:203), inventory reader: the cell says the COGX 0.2 header fields are "all optional" in the words that introduce them, so each header field is recorded with a `?` mark, and the type its parenthesis names (`origin` (`COGXOrigin`)) after it; the same for COGXEpisode, COGXEntity, COGXFact, COGXMemory and COGXMemoryBlock; left open by: the shared text first, the members the place states once without the words that introduce them, then `; `, then the name's own members as the skill writes them; the other reading gives: recorded as bare names beside members with defaults, the 16 header fields claim to be required: a Critical signature-mismatch for each of the six models
  - `search` (references/full-api-reference.md:195), inventory reader: no sentence of the rules says how two descriptions of one parameter are compared; "`only_context=True` returns, without calling the LLM, the user prompt" is read as the general rule and SKILL.md:259's "one extra LLM call, even with `only_context=True`" for GRAPH_SUMMARY_COMPLETION its detailed exception, so no mismatch is recorded; left open by: A fact these rules leave uncompared is no difference; the other reading gives: a split-body mismatch for search between SKILL.md:259 and references/full-api-reference.md:195
  - `run_pipeline` (references/full-api-reference.md:305), inventory reader: SKILL.md:116, references/full-api-reference.md:310 and references/pipelines-and-datapoints.md:159 and 217 are the orchestrator (pipeline.py), while references/full-api-reference.md:305 and references/pipelines-and-datapoints.md:226 are the lightweight runner (run_pipeline.py, imported from `cognee.pipelines`), so the two groups are never compared; the other files cited on those lines are re-exporting `__init__` files, which name no declaration; left open by: A judge without the surface (coverage-check.md §1's reader) counts two declarations only when the two forms' own citations name two different files and the skill presents the forms as different things (another owner, module or import path); the other reading gives: a split-body mismatch between SKILL.md:116 (`tasks=`, `datasets=`) and the lightweight forms (`steps`, `dataset`)
  - `add` (SKILL.md:133), inventory reader: "20 params + `**kwargs`" counts the parameters and writes no parameter list, so the row gives no entry; left open by: a parameter list written for the row's name (`clear_saved: bool = False`) is still that name's form; the other reading gives: a partial form `**kwargs` that leaves out the required `data`: a split-body mismatch and a Critical signature-mismatch
  - `cognify` (SKILL.md:134), inventory reader: "27 params + `**kwargs`" counts the parameters and writes no parameter list, so the row's form writes only its return type and gives no `at`; left open by: a parameter list written for the row's name (`clear_saved: bool = False`) is still that name's form; the other reading gives: a partial form `**kwargs` bound to SKILL.md:134; every parameter of cognify is optional, so no gap
  - `update` (SKILL.md:137), inventory reader: "`data_id`, `data`, `dataset_id` required" names the row's parameters in order, so it is recorded as the list of bare names `data_id, data, dataset_id` with the `dict` after the arrow; left open by: a parameter list written for the row's name (`clear_saved: bool = False`) is still that name's form; the other reading gives: a form that writes only the return type `dict`, with no `at`: no gap either way
  - `run_custom_pipeline` (SKILL.md:138), inventory reader: "`tasks` is required" describes one parameter and writes no list, so the row gives no entry; left open by: a parameter list written for the row's name (`clear_saved: bool = False`) is still that name's form; the other reading gives: a partial form `tasks`: no gap, since it matches the other places
  - `start_ui` (SKILL.md:238), inventory reader: "the function returns `Optional[subprocess.Popen]` synchronously", in the form's own bullet, is the return type the skill writes for the call; left open by: a return type the skill writes for it in `return_type`; the other reading gives: left in the description, the return type is never compared, so a wrong one gives no gap
  - `improve` (SKILL.md:104), inventory reader: "returns an `ImproveResult`", in the form's own paragraph, is its return type; left open by: a return type the skill writes for it in `return_type`; the other reading gives: left in the description, it is not compared for this place; SKILL.md:159 states the same type after an arrow
  - `export` (SKILL.md:125), inventory reader: "`snapshot = await cognee.export("main_dataset")` returns a `GraphSnapshot`" gives that call's return type, the first overload's; left open by: a return type the skill writes for it in `return_type`; the other reading gives: left in the description, it is not compared for this place; SKILL.md:173 states the same type after an arrow
  - `task` (references/pipelines-and-datapoints.md:130), inventory reader: "`task(...)` returns a `TaskSpec`" states the return type TaskSpec; left open by: A form states one when its entry has a non-blank `return_type` or the form writes one: after `->`, `=>`, `→` or `):`; the other reading gives: left in the description, the return type is not compared: a Critical signature-mismatch would go unseen if the source declares another return
  - `with_config` (references/pipelines-and-datapoints.md:101), inventory reader: "`with_config(**overrides)` returns a new `Task`" states the return type Task; left open by: a return type the skill writes for it in `return_type`; the other reading gives: left in the description, it is not compared for this place; lines 64 and references/full-api-reference.md:632 state the same type after an arrow
  - `get_errored_run_info` (references/full-api-reference.md:648), inventory reader: "returns the first `PipelineRunErrored` in a ... result, or None" states the union PipelineRunErrored | None; left open by: a return type the skill writes for it in `return_type`; the other reading gives: left in the description, the return type is not compared
  - `add` (references/full-api-reference.md:41), inventory reader: a Returns paragraph or a Return value section that stands apart from a fenced declaration (references/core-workflow.md:112 and 244, references/full-api-reference.md:84 and 145, for add and cognify) describes the result, and the fenced form states no return type, so the entry carries none; left open by: a function or method carries `params` (...) and `return_type` as the skill documents them, and leaves a key out when the skill documents nothing for it; the other reading gives: a `return_type` of `PipelineRunInfo` for add and of the dict or `DryRunEstimate` for cognify, which all places state alike: no split-body mismatch, and no gap against a source without a return annotation
  - `add` (references/full-api-reference.md:38), inventory reader: a heading's `cognee.add(...)` is recorded as a partial usage, since the mention rule for `(...)` covers running text and description cells only; the same for the headings of cognify, search, memify, update, get_schema_inventory, get_memory_provenance_graph, visualize_memory_provenance, export, push, validate and report; left open by: a heading or an export table's first cell that writes `name()` is a form, recorded as written; the other reading gives: a heading that writes no form and gives no entry: no gap either way, as `(...)` claims nothing
  - `task` (references/pipelines-and-datapoints.md:117), inventory reader: the heading writes `task()` as plain text, not in a code span, so it opens with no name and gives no entry; left open by: a heading or an export table's first cell that writes `name()` is a form, recorded as written; the other reading gives: an entry `task()` read as an empty call: no gap, since every parameter line 130 writes is optional
  - `set` (references/config.md:100), inventory reader: `cognee.config.set(key: str, value, persist: bool = False)` writes parameter types, which no call does, so it is a signature in `params`, as are get and get_all at lines 114 and 115; left open by: through a receiver or module path such as `coco.`, or as a statement in a fenced example; the other reading gives: a usage in `usage_signature`, compared as a call: an optional parameter it leaves out would be no difference where the signature gives a Critical or `omitted-optional` one
  - `SearchType` (references/core-workflow.md:327), inventory reader: the result-shape table heads its first column `SearchType` and lists all 22 members, so the place writes the enum's `properties`; left open by: A place that writes a name but no form of it, and no `methods`, `properties` or `fields` its entry would carry; the other reading gives: no entry for that place: no gap either way, the members being those of SKILL.md:142
  - `RememberKwargs` (SKILL.md:156), inventory reader: the parenthesis after the name lists its keys, so the place writes its `fields` and the name is documented; left open by: A name the skill documents is one that a place writes a form, `methods`, `properties` or `fields` of; the other reading gives: a bare code span in a description cell, which gets no entry and no gap; with the entry, a wrong key or a name the source lacks can be a gap
  - `ImproveKwargs` (SKILL.md:159), inventory reader: the parenthesis after the name lists its keys, so the place writes its `fields` and the name is documented; left open by: A name the skill documents is one that a place writes a form, `methods`, `properties` or `fields` of; the other reading gives: a bare code span in a description cell, which gets no entry and no gap
  - `ImproveResult` (SKILL.md:159), inventory reader: the parenthesis after the name describes its `status`, `stages`, `memify_run` and `wait()`, so the place writes its `properties` and `methods` and the name is documented; left open by: a name a sentence gives only as what a call returns, raises or takes (`DryRunEstimate`); the other reading gives: a mention of what improve returns, which gets no entry and no gap
  - `MemoryStatus` (references/full-api-reference.md:270), inventory reader: the parenthesis after the name lists its fields, so the name is documented; left open by: a name a sentence gives only as what a call returns, raises or takes (`DryRunEstimate`); the other reading gives: a mention of what get_memory_status returns, which gets no entry and no gap
  - `DistillationResult` (references/full-api-reference.md:443), inventory reader: "`DistillationResult` carries `session_id`, ..." lists its fields, so the name is documented; left open by: a name a sentence gives only as what a call returns, raises or takes (`DryRunEstimate`); the other reading gives: a mention of what distill_session returns, which gets no entry and no gap
  - `UpdateResult` (references/core-workflow.md:424), inventory reader: the Return value paragraph lists the dict's keys, so the name is documented, here and at references/full-api-reference.md:252; left open by: a name a sentence gives only as what a call returns, raises or takes (`DryRunEstimate`); the other reading gives: a mention of what update returns, which gets no entry and no gap
  - `PipelineRunInfo` (references/core-workflow.md:112), inventory reader: the parenthesis after the name lists its fields, so this place gives its entry, with one for PipelineRunErrored's two added fields, and the heading at references/full-api-reference.md:640 gives none; left open by: A place that writes a name but no form of it, and no `methods`, `properties` or `fields` its entry would carry; the other reading gives: the entry would stand at references/full-api-reference.md:640 with no fields: no gap
  - `PipelineContext` (references/pipelines-and-datapoints.md:99), inventory reader: the parenthesis after the name lists its fields, so the name is documented; left open by: A name the skill documents is one that a place writes a form, `methods`, `properties` or `fields` of; the other reading gives: a bare code span in running text, which gets no entry and no gap
  - `CodeGraphConfig` (references/full-api-reference.md:78), inventory reader: "a `CodeGraphConfig` for code repositories:" followed by its options writes the type's `fields`, so the name is documented, here, at line 134 and in the parameter-table rows references/core-workflow.md:78 and 198; left open by: A name the skill writes only in a type position (...) is a type mention, not an export the skill documents; the other reading gives: options of the `codegraph_config` parameter and a type mention, which get no entry and no gap
  - `TaskSpec` (references/pipelines-and-datapoints.md:131), inventory reader: `spec.direct(*args, **kwargs)` and `spec.task` in the next bullet are members of TaskSpec, so the class and its method `direct` are documented; left open by: so does one the skill calls through an instance or the class it documents with that member; the other reading gives: TaskSpec a mention of what `task()` returns and `direct` no entry: no gap
  - `validate_provider_config` (references/core-workflow.md:121), inventory reader: a call that passes an argument in an internal-flow step is a form, so cognee's internal function gets an entry; the same for raise_if_cognify_errored, validate_pipeline_tasks, pipeline_needs_llm, setup_and_check_environment, resolve_authorized_user_datasets, generate_pipeline_id and get_pipeline_executor; left open by: A name the skill documents is one that a place writes a form, `methods`, `properties` or `fields` of; the other reading gives: a step of the flow that documents no export: no entry, so no signature or stale-name gap could be recorded for any of the eight
  - `get_default_tasks` (references/core-workflow.md:210), inventory reader: "`__init__.py` re-exports only `cognify`, so import it with `from cognee.api.v1.cognify.cognify import get_default_tasks`" says where to import it, not that the source does not export it, so its form gives an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: a code span in prose of a name the source does not export: no entry and no gap
  - `visualize_graph_json` (references/full-api-reference.md:378), inventory reader: "not top-level `cognee` names (import them with `from cognee.api.v1.visualize import ...`)" says the source exports them from another package, so their forms give entries; the same for visualize_semantic_json and visualize_multi_user_graph; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: code spans in prose of names the source does not export: no entries and no gap
  - `classify_documents` (references/pipelines-and-datapoints.md:109), inventory reader: the block defines classify_documents alone, decorated with another name (`@task_summary`), so it is a fenced declaration of cognee's task of that name; left open by: A function or class an example defines is the reader's own code, not a form of a same-named export, only at a place `inventory-floor.json` gives no `signature` and only when its fenced block also defines names the skill does not document as exports or (...); the other reading gives: the reader's own example code: no entry and no gap; with it, a form that contradicts the source's classify_documents is a Critical signature-mismatch
  - `cognee-cli` (SKILL.md:324), inventory reader: SKILL.md:315 says the CLI "lives outside this skill's scope" but then gives a quick reference, and "any other place that documents the name (a form ...) still gives it one", so each command line of the fenced block gives a command entry; left open by: Only a command of a program the skill documents is one; the other reading gives: commands of a program the skill does not document: no entries; no source declaration is compared with a command, so no signature gap either way
  - `MemorySource` (cognee/modules/migration/sources/base.py:36), signature judge: The `methods` item `async records()` (SKILL.md:194) is compared only on naming a member MemorySource has, which it does (abstract `records` at base.py:85). The rules say nothing of an `async` written before a method's name, so it is not compared, although the source declares a plain `def records(self) -> AsyncIterator[COGXRecord]`; left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes, read as Annotations reads a parameter's type and by Equivalent spellings, when it writes one; each `methods` item names a member the declaration has, found as a method's form finds its owner's member (below: through an instance's class or an annotated const's type, along the method resolution order, or declared outside the owner's body), its parameters left to a method's own check; the other reading gives: an Info one: a doc_errors item at SKILL.md:194 saying the source declares `records` as a plain `def` returning an AsyncIterator, not as `async def`
  - `run_pipeline` (cognee/pipelines/__init__.py:31), signature judge: `from cognee.pipelines import task, run_pipeline` (references/pipelines-and-datapoints.md:240) names a module that exports run_pipeline: its module-level `__getattr__` imports it from cognee.modules.pipelines.operations.run_pipeline on first access and its `__all__` lists it, so the import works and no doc_errors item is given; left open by: An import's module must export the name (Python: bind it at module level, by a definition or an import; TS/JS: export it, by a declaration, an export list or a re-export), resolved in the source tree; a module the tree does not hold is left uncompared; the other reading gives: read as needing a name bound by a definition or an import statement, which a lazy `__getattr__` is not: a doc_errors item, recorded as an Info observation at references/pipelines-and-datapoints.md:240
  - `task` (cognee/pipelines/__init__.py:31), signature judge: `from cognee.pipelines import task` (references/pipelines-and-datapoints.md:120 and, with run_pipeline, 240) names a module that exports task: its module-level `__getattr__` imports it from cognee.modules.pipelines.tasks.task on first access and its `__all__` lists it, so the import works and no doc_errors item is given; left open by: An import's module must export the name (Python: bind it at module level, by a definition or an import; TS/JS: export it, by a declaration, an export list or a re-export), resolved in the source tree; a module the tree does not hold is left uncompared; the other reading gives: read as needing a name bound by a definition or an import statement, which a lazy `__getattr__` is not: a doc_errors item at each of the two lines, recorded as Info observations
  - `Task` (cognee/modules/pipelines/tasks/task.py:208), signature judge: the property `accepts_ctx` (references/full-api-reference.md:619) is a member the class declares, since its `__init__` assigns `self.accepts_ctx` on every path (lines 298 and 300), so no doc_errors item is given; left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes, read as Annotations reads a parameter's type and by Equivalent spellings, when it writes one; the other reading gives: read as needing a declaration in the class body, which has none for accepts_ctx: a doc_errors item, recorded as an Info observation at references/full-api-reference.md:619
- **Scoped Out by the Brief:** `SessionNodeSetConflictError` (cognee/infrastructure/session/session_node_set.py:64), `describe_resolution` (cognee/shared/env_file.py:127), `load_env_file` (cognee/shared/env_file.py:112), `run_migrations` (cognee/run_migrations.py:18), `setup_logging` (cognee/shared/logging_utils.py:345), `start_visualization_server` (cognee/shared/utils.py:734), `wait_for_background_tasks` (cognee/infrastructure/background_tasks.py:109)
- **Nested Entry Points:** `cognee/api/v1/api_keys/routers/__init__.py` inside `cognee/__init__.py`: `get_api_key_management_router`; `cognee/api/v1/cloud/routers/__init__.py` inside `cognee/__init__.py`: `get_checks_router`; `cognee/api/v1/permissions/routers/__init__.py` inside `cognee/__init__.py`: `get_permissions_router`; `cognee/api/v1/settings/routers/__init__.py` inside `cognee/__init__.py`: `get_settings_router`
- **Extraction Gaps:** `COGXRecord` (cognee/modules/migration/cogx.py:349), `COGX_VERSION` (cognee/modules/migration/cogx.py:23), `Drop` (cognee/pipelines/types.py:48), `EXPORT_FORMATS` (cognee/modules/migration/export.py:43), `IMPORT_MODES` (cognee/modules/migration/sources/base.py:19), `MemoryEntry` (cognee/memory/entries.py:213), `logger` (cognee/__init__.py:34), `session` (cognee/api/v1/session/__init__.py:8)

### Category Scores

| Category | Score |
|----------|-------|
| Export Coverage | 100% |
| Signature Accuracy | 100% |
| Type Coverage | 100% |

- **Forms left unbound for want of a place (inventory check):** none; the inventory passed validation on its first run with no warning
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

**Exports Cross-Checked:** 162
**Mismatches Found:** 0

## External Validation

### SKF Skill Check
- **Validated:** yes
- **Quality Score:** 90/100
- **Errors:** 0
- **Warnings:** 1
- **Diagnostics:** body.max_tokens (warn) at SKILL.md:1: body token estimate 7741 exceeds max 5000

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

**Total Gaps:** 48
**Blocking (Critical + High):** 0
**Non-blocking (Medium + Low + Info):** 48

### Remediation Summary

| Severity | Count | Estimated Effort |
|----------|-------|------------------|
| Critical | 0 | None |
| High | 0 | None |
| Medium | 1 | stale-documentation (1): check each name against the source and the brief's scope, then update or remove its documentation or fix the scope (Update Skill does not repair it) |
| Low | 1 | external-validator (1): apply each SKF Skill Check diagnostic or Tessl Review suggestion to SKILL.md as its remediation says, or make SKF Skill Check run again when it did not run |
| Info | 46 | observation (46): apply each only when you agree, as its remediation says, since it is advisory (a documented extra needs no change) |
| **Total** | **48** | |

### GAP-038: Stale documentation: run_migrations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** SKILL.md:148
**Export:** run_migrations

**Issue:** `SKILL.md:148` documents `run_migrations`, which the entry point `cognee/__init__.py` exports and `cognee/run_migrations.py:18` defines, a file `forge-data/oms-cognee/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `run_migrations` belongs on the surface: `forge-data/oms-cognee/skill-brief.yaml` scopes out `cognee/run_migrations.py:18`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `cognee/run_migrations.py` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `cognee/run_migrations.py` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `run_migrations` at SKILL.md:148.

### GAP-048: SKF Skill Check: body.max_tokens

**Severity:** Low
**Category:** External (external-validator)
**Source:** SKILL.md:1

**Issue:** body token estimate 7741 exceeds max 5000

**Remediation:** Reduce body to ~5000 tokens or fewer. Token count is a whitespace-split approximation.

### GAP-001: Documented extra: CodeGraphConfig

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/tasks/code_graph/config.py:10
**Export:** CodeGraphConfig

**Issue:** `references/full-api-reference.md:78` documents `CodeGraphConfig`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CodeGraphConfig` is a documented extra, a name the source still declares at `cognee/tasks/code_graph/config.py:10` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-002: Documented extra: CogneeApiError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:10
**Export:** CogneeApiError

**Issue:** `references/full-api-reference.md:606` documents `CogneeApiError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeApiError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:10` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-003: Documented extra: CogneeConfigurationError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:99
**Export:** CogneeConfigurationError

**Issue:** `references/full-api-reference.md:613` documents `CogneeConfigurationError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeConfigurationError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:99` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-004: Documented extra: CogneeSystemError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:69
**Export:** CogneeSystemError

**Issue:** `references/full-api-reference.md:611` documents `CogneeSystemError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeSystemError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:69` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-005: Documented extra: CogneeTransientError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:114
**Export:** CogneeTransientError

**Issue:** `references/full-api-reference.md:614` documents `CogneeTransientError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeTransientError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:114` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-006: Documented extra: CogneeValidationError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:84
**Export:** CogneeValidationError

**Issue:** `references/core-workflow.md:307` documents `CogneeValidationError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeValidationError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:84` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-007: Documented extra: DataPoint

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/low_level.py:2
**Export:** DataPoint

**Issue:** `SKILL.md:292` documents `DataPoint`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DataPoint` is a documented extra, a name the source still declares at `cognee/low_level.py:2` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-008: Documented extra: DistillationResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/session_distillation/models.py:232
**Export:** DistillationResult

**Issue:** `references/full-api-reference.md:443` documents `DistillationResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DistillationResult` is a documented extra, a name the source still declares at `cognee/modules/session_distillation/models.py:232` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-009: Documented extra: Edge

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/formats.py:15
**Export:** Edge

**Issue:** `references/full-api-reference.md:325` documents `Edge`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Edge` is a documented extra, a name the source still declares at `cognee/modules/migration/formats.py:15` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-010: Documented extra: ImproveKwargs

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/improve/improve.py:90
**Export:** ImproveKwargs

**Issue:** `SKILL.md:159` documents `ImproveKwargs`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ImproveKwargs` is a documented extra, a name the source still declares at `cognee/api/v1/improve/improve.py:90` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-011: Documented extra: ImproveResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/improve/result.py:225
**Export:** ImproveResult

**Issue:** `SKILL.md:159` documents `ImproveResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ImproveResult` is a documented extra, a name the source still declares at `cognee/modules/improve/result.py:225` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-012: Documented extra: LLMGateway

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/infrastructure/llm/LLMGateway.py:176
**Export:** LLMGateway

**Issue:** `references/full-api-reference.md:672` documents `LLMGateway`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LLMGateway` is a documented extra, a name the source still declares at `cognee/infrastructure/llm/LLMGateway.py:176` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-013: Documented extra: MemoryStatus

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/cognify/memory_status.py:79
**Export:** MemoryStatus

**Issue:** `references/full-api-reference.md:270` documents `MemoryStatus`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MemoryStatus` is a documented extra, a name the source still declares at `cognee/modules/cognify/memory_status.py:79` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-014: Documented extra: PipelineContext

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineContext.py:6
**Export:** PipelineContext

**Issue:** `references/pipelines-and-datapoints.md:99` documents `PipelineContext`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineContext` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineContext.py:6` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-015: Documented extra: PipelineRunCompleted

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:84
**Export:** PipelineRunCompleted

**Issue:** `references/full-api-reference.md:645` documents `PipelineRunCompleted`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunCompleted` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:84` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-016: Documented extra: PipelineRunErrored

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:97
**Export:** PipelineRunErrored

**Issue:** `references/core-workflow.md:112` documents `PipelineRunErrored`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunErrored` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:97` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-017: Documented extra: PipelineRunInfo

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:35
**Export:** PipelineRunInfo

**Issue:** `references/core-workflow.md:112` documents `PipelineRunInfo`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunInfo` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:35` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-018: Documented extra: PipelineRunStarted

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:76
**Export:** PipelineRunStarted

**Issue:** `references/full-api-reference.md:644` documents `PipelineRunStarted`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunStarted` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:76` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-019: Documented extra: RememberKwargs

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/remember/remember.py:118
**Export:** RememberKwargs

**Issue:** `SKILL.md:156` documents `RememberKwargs`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RememberKwargs` is a documented extra, a name the source still declares at `cognee/api/v1/remember/remember.py:118` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-020: Documented extra: TaskSpec

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:37
**Export:** TaskSpec

**Issue:** `references/pipelines-and-datapoints.md:131` documents `TaskSpec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TaskSpec` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:37` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-021: Documented extra: UpdateResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/update/result.py:37
**Export:** UpdateResult

**Issue:** `references/core-workflow.md:424` documents `UpdateResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `UpdateResult` is a documented extra, a name the source still declares at `cognee/api/v1/update/result.py:37` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-022: Documented extra: __version__

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/__init__.py:22
**Export:** __version__

**Issue:** `SKILL.md:149` documents `__version__`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `__version__` is a documented extra, a name the source still declares at `cognee/__init__.py:22` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-023: Documented extra: add_data_points

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/tasks/storage/add_data_points.py:91
**Export:** add_data_points

**Issue:** `references/pipelines-and-datapoints.md:439` documents `add_data_points`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `add_data_points` is a documented extra, a name the source still declares at `cognee/tasks/storage/add_data_points.py:91` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-024: Documented extra: classify_documents

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/tasks/documents/classify_documents.py:135
**Export:** classify_documents

**Issue:** `references/pipelines-and-datapoints.md:109` documents `classify_documents`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `classify_documents` is a documented extra, a name the source still declares at `cognee/tasks/documents/classify_documents.py:135` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-025: Documented extra: exceptions

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/__init__.py:1
**Export:** exceptions

**Issue:** `references/full-api-reference.md:603` documents `exceptions`, which the enumerated source API surface lacks and the source still declares; of the 7 files that declare it, the skill cites only the package `cognee/exceptions/__init__.py` and its same-named module `cognee/exceptions/exceptions.py`, so the gap is at the package

**Remediation:** No change: `exceptions` is a documented extra, a name the source still declares at `cognee/exceptions/__init__.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-026: Documented extra: find_remediation

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/remediation.py:131
**Export:** find_remediation

**Issue:** `references/full-api-reference.md:617` documents `find_remediation`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `find_remediation` is a documented extra, a name the source still declares at `cognee/exceptions/remediation.py:131` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-027: Documented extra: generate_pipeline_id

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/utils/generate_pipeline_id.py:4
**Export:** generate_pipeline_id

**Issue:** `references/pipelines-and-datapoints.md:292` documents `generate_pipeline_id`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `generate_pipeline_id` is a documented extra, a name the source still declares at `cognee/modules/pipelines/utils/generate_pipeline_id.py:4` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-028: Documented extra: get_default_tasks

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/cognify/cognify.py:1214
**Export:** get_default_tasks

**Issue:** `references/core-workflow.md:210` documents `get_default_tasks`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_default_tasks` is a documented extra, a name the source still declares at `cognee/api/v1/cognify/cognify.py:1214` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-029: Documented extra: get_errored_run_info

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:118
**Export:** get_errored_run_info

**Issue:** `references/full-api-reference.md:648` documents `get_errored_run_info`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_errored_run_info` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:118` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-030: Documented extra: get_pipeline_executor

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/pipeline_execution_mode.py:156
**Export:** get_pipeline_executor

**Issue:** `references/pipelines-and-datapoints.md:346` documents `get_pipeline_executor`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_pipeline_executor` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/pipeline_execution_mode.py:156` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-031: Documented extra: graph_model_from_spec

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/graph_models/compiler.py:132
**Export:** graph_model_from_spec

**Issue:** `references/full-api-reference.md:327` documents `graph_model_from_spec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `graph_model_from_spec` is a documented extra, a name the source still declares at `cognee/modules/graph_models/compiler.py:132` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-032: Documented extra: graph_spec_to_json_schema

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/graph_models/compiler.py:116
**Export:** graph_spec_to_json_schema

**Issue:** `references/full-api-reference.md:327` documents `graph_spec_to_json_schema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `graph_spec_to_json_schema` is a documented extra, a name the source still declares at `cognee/modules/graph_models/compiler.py:116` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-033: Documented extra: pipeline_needs_llm

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:180
**Export:** pipeline_needs_llm

**Issue:** `references/pipelines-and-datapoints.md:195` documents `pipeline_needs_llm`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `pipeline_needs_llm` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:180` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-034: Documented extra: pipelines

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/__init__.py:1
**Export:** pipelines

**Issue:** `SKILL.md:145` documents `pipelines`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `pipelines` is a documented extra, a name the source still declares at `cognee/modules/pipelines/__init__.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-035: Documented extra: raise_if_cognify_errored

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/cognify/cognify.py:121
**Export:** raise_if_cognify_errored

**Issue:** `references/core-workflow.md:244` documents `raise_if_cognify_errored`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `raise_if_cognify_errored` is a documented extra, a name the source still declares at `cognee/api/v1/cognify/cognify.py:121` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-036: Documented extra: remediation_for

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/remediation.py:146
**Export:** remediation_for

**Issue:** `references/full-api-reference.md:617` documents `remediation_for`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `remediation_for` is a documented extra, a name the source still declares at `cognee/exceptions/remediation.py:146` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-037: Documented extra: resolve_authorized_user_datasets

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/resolve_authorized_user_datasets.py:14
**Export:** resolve_authorized_user_datasets

**Issue:** `references/pipelines-and-datapoints.md:197` documents `resolve_authorized_user_datasets`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `resolve_authorized_user_datasets` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/resolve_authorized_user_datasets.py:14` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-039: Documented extra: setup_and_check_environment

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/setup_and_check_environment.py:28
**Export:** setup_and_check_environment

**Issue:** `references/pipelines-and-datapoints.md:196` documents `setup_and_check_environment`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `setup_and_check_environment` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/setup_and_check_environment.py:28` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-040: Documented extra: task

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:132
**Export:** task

**Issue:** `references/pipelines-and-datapoints.md:130` documents `task`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `task` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:132` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-041: Documented extra: task_summary

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:189
**Export:** task_summary

**Issue:** `references/full-api-reference.md:638` documents `task_summary`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `task_summary` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:189` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-042: Documented extra: tools

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/tools/tools.py:1
**Export:** tools

**Issue:** `SKILL.md:181` documents `tools`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `tools` is a documented extra, a name the source still declares at `cognee/api/v1/tools/tools.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-043: Documented extra: validate_pipeline_tasks

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/validate_pipeline_tasks.py:5
**Export:** validate_pipeline_tasks

**Issue:** `references/pipelines-and-datapoints.md:195` documents `validate_pipeline_tasks`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_pipeline_tasks` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/validate_pipeline_tasks.py:5` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-044: Documented extra: validate_provider_config

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/preflight/config_preflight.py:186
**Export:** validate_provider_config

**Issue:** `references/core-workflow.md:121` documents `validate_provider_config`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_provider_config` is a documented extra, a name the source still declares at `cognee/modules/preflight/config_preflight.py:186` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-045: Documented extra: visualize_graph_json

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/visualize/visualize.py:272
**Export:** visualize_graph_json

**Issue:** `references/full-api-reference.md:378` documents `visualize_graph_json`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `visualize_graph_json` is a documented extra, a name the source still declares at `cognee/api/v1/visualize/visualize.py:272` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-046: Documented extra: visualize_multi_user_graph

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/visualize/visualize.py:584
**Export:** visualize_multi_user_graph

**Issue:** `references/full-api-reference.md:380` documents `visualize_multi_user_graph`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `visualize_multi_user_graph` is a documented extra, a name the source still declares at `cognee/api/v1/visualize/visualize.py:584` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-047: Documented extra: visualize_semantic_json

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
| 1 | hey, my chatbot starts from zero every time someone comes back. can you make it hold on to what people told it before and bring the right bits back up when they matter? | oms-cognee (high) | PASS |
| 2 | i've got a pile of meeting notes and a few web pages my boss sent. can you help me get them into something my assistant can ask questions about, like who works with who and on what? | oms-cognee (high) | PASS |
| 3 | one of our customers left and wants their stuff gone. how do i wipe what the assistant learned about them without touching what it knows about everybody else? | oms-cognee (medium) | PASS |

The three prompts are synthesized from the skill's capability summary, since SKILL.md's description and examples hold no conversational request. The catalog held the 4 skills in `skills/`.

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
