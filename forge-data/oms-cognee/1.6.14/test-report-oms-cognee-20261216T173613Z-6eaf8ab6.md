---
workflowType: 'test-skill'
skillName: 'oms-cognee'
skillDir: '/home/armel/Projects/OSS/oms-wt-w6/skills/oms-cognee/1.6.14/oms-cognee'
runId: '20261216T173613Z-6eaf8ab6'
testMode: 'naive'
forgeTier: 'Deep'
hardGate: 'blocked'
testResult: 'fail'
score: ''
threshold: '80%'
thresholdSource: 'bundled default (80%)'
analysisConfidence: 'full'
docsOnly: false
toolingStatus: 'ok'
workspaceDrift: 'ok'
health_check_dispatched: true
testDate: '2026-12-16T17:36:13Z'
stepsCompleted: ['init', 'detect-mode', 'coverage-check', 'coherence-check', 'external-validators', 'hard-gate', 'report']
nextWorkflow: 'update-skill'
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

**Mode Rationale:** metadata.json records `skill_type: "single"`, an individual skill, so detect-mode §1 selects Naive Mode by its single deterministic lookup (API-surface coverage; coherence is structural only and carries no coherence category in scoring).

**Analysis Plan:**
- Coverage Check: every public export the skill names (metadata.json lists 110 `exports`, from `cognee/__init__.py`) checked for documentation in SKILL.md and its references; at Deep tier, documented signatures and types compared against the AST of the pinned source (`4fb106d3`, v1.6.14) at `~/.skf/workspace/repos/github.com/topoteretes/cognee`.
- Coherence Check: structural only (naive mode): every reference SKILL.md cites resolves to a file in the package, and the SKILL.md sections hold together; no integration-pattern or cross-skill validation.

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
| `COGXDocument` | class | yes | yes (Info) | cognee/modules/migration/cogx.py:230 | WARN |
| `COGXEntity` | class | yes | yes (Info) | cognee/modules/migration/cogx.py:265 | WARN |
| `COGXEpisode` | class | yes | yes (Info) | cognee/modules/migration/cogx.py:254 | WARN |
| `COGXEvidence` | class | yes | yes | cognee/modules/migration/cogx.py:121 | PASS |
| `COGXFact` | class | yes | yes (Info) | cognee/modules/migration/cogx.py:279 | WARN |
| `COGXManifest` | class | yes | yes | cognee/modules/migration/cogx.py:480 | PASS |
| `COGXMemory` | class | yes | yes (Info) | cognee/modules/migration/cogx.py:314 | WARN |
| `COGXMemoryBlock` | class | yes | yes (Info) | cognee/modules/migration/cogx.py:325 | WARN |
| `COGXOrigin` | class | yes | yes | cognee/modules/migration/cogx.py:108 | PASS |
| `COGXRawNode` | class | yes | yes | cognee/modules/migration/cogx.py:337 | PASS |
| `COGXRecord` | type | yes | - | cognee/modules/migration/cogx.py:349 | PASS |
| `COGXScope` | class | yes | yes | cognee/modules/migration/cogx.py:61 | PASS |
| `COGXTurn` | class | yes | yes | cognee/modules/migration/cogx.py:248 | PASS |
| `COGX_VERSION` | const | yes | - | cognee/modules/migration/cogx.py:23 | PASS |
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
| `ImproveResult` | - | yes | - | - | WARN |
| `LettaSource` | class | yes | yes | cognee/modules/migration/sources/letta.py:72 | PASS |
| `Mem0Source` | class | yes | yes | cognee/modules/migration/sources/mem0.py:26 | PASS |
| `MemoryEntry` | type | yes | - | cognee/memory/entries.py:213 | PASS |
| `MemorySource` | class | yes | yes | cognee/modules/migration/sources/base.py:36 | PASS |
| `MemoryStatus` | - | yes | - | - | WARN |
| `PipelineRunCompleted` | - | yes | yes | - | WARN |
| `PipelineRunErrored` | - | yes | yes | - | WARN |
| `PipelineRunInfo` | - | yes | - | - | WARN |
| `PipelineRunStarted` | - | yes | yes | - | WARN |
| `PushResult` | class | yes | yes | cognee/api/v1/push/push.py:26 | PASS |
| `QAEntry` | class | yes | - | cognee/memory/entries.py:64 | PASS |
| `RememberResult` | class | yes | - | cognee/api/v1/remember/remember.py:1055 | PASS |
| `SearchType` | class | yes | - | cognee/modules/search/types/SearchType.py:16 | PASS |
| `SessionModelUsage` | class | yes | - | cognee/modules/session_lifecycle/models.py:125 | PASS |
| `SessionRecord` | class | yes | - | cognee/modules/session_lifecycle/models.py:19 | PASS |
| `Task` | class | yes | yes | cognee/modules/pipelines/tasks/task.py:208 | PASS |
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
| `datasets` | class | yes | - | cognee/api/v1/datasets/datasets.py:271 | PASS |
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
| `recall` | function | yes | no | cognee/api/v1/recall/recall.py:620 | FAIL |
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
| `search` | function | yes | no | cognee/api/v1/search/search.py:45 | FAIL |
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
- **Signature Mismatches:** 2, plus 6 graded Low or Info and counted as matching
- **Stale Documentation:** 40, documented extras included
- **Scoring Warnings:**
  - Type Coverage leaves out each name the stale-scope guard restored or the extraction recorded with no kind, such as an extraction gap (the provenance map, when one is given, gives it no kind Type Coverage reads at its file): `session`
- **Borderline Calls:**
  - `COGXDocument` (SKILL.md:203), inventory reader: The shared text is the base-fields code span (`external_system="unknown", external_id, scope=COGXScope(), created_at=None, updated_at=None, metadata={}`); the sixteen COGX 0.2 header members the row then lists as bare code spans, introduced by 'all optional', are recorded as `properties`, not params. The same reading applies to COGXEpisode, COGXEntity, COGXFact, COGXMemory and COGXMemoryBlock; left open by: Where the skill documents several names and states members they share once, in the same place (a table row, a paragraph) or over a table for all its rows (a sentence or caption just above it, or its column header), each name's entry carries that shared text in its `params` (in its `usage_signature`, for a usage form), never in a `methods` item, which still starts with the method's name: the shared text first, the members the place states once without the words that introduce them, then `; `, then the name's own members as the skill writes them, without the name, never the name's own members alone; the other reading gives: Adding the sixteen header members bare to the shared params, in a list that states optionality for other members, would make each claim to be required: a Critical signature-mismatch for each of the six record types against a source that defaults them
  - `ConflictDetail` (references/full-api-reference.md:473), inventory reader: The bullet lists the model's fields as separate typed code spans after the name, so it is read as a fields list (`properties`), not one parameter list. The same applies to ConflictFact (:474), ValidationReport (:562), ValidationIssue (:563) and the QAEntry/TraceEntry/FeedbackEntry bullets (:654-656); left open by: while a class's form written as a parameter list or a signature that is not such a call stays in `params` (`Note` above, written in a Signature cell); the other reading gives: Read as one typed parameter list, it states optionality (`resolution_source ... = "review"`, `write_pending: bool = False`), so facts, selected_fact_id, selected_fact, resolved_by, resolved_at, resolution_reason and kept_fact_ids would claim to be required against SKILL.md:185's defaults: a split-body mismatch, and Critical signature-mismatches against a source that defaults them
  - `start_ui` (SKILL.md:238), inventory reader: The return type `Optional[subprocess.Popen]` is written in a separate sentence before the call, and the call has no prefix (a call without one carries no return type), so the entry carries no `return_type`. Prose returns after other prefix-less calls (get_errored_run_info at full-api-reference.md:648, with_config at pipelines-and-datapoints.md:101, visualization_server at SKILL.md:239) are read the same way; left open by: is recorded whole in `usage_signature`, as `inventory-floor.json` writes a usage (an assignment, `await`, `new`, a receiver or module path before the name kept, through the call's closing parenthesis or the element's end, never an `@`, a `with` or text after the call), never in `params`, whatever names its arguments use, and a return type the skill writes for it in `return_type`; the other reading gives: A `return_type` of `Optional[subprocess.Popen]` would be compared with the source's return annotation: a Critical signature-mismatch only if they differ, otherwise no gap
  - `task` (references/pipelines-and-datapoints.md:130), inventory reader: The bare `*` makes `task(fn=None, *, ...)` a signature rather than a call, and the same sentence says it 'returns a `TaskSpec`', so `return_type` is `TaskSpec`; left open by: a function or method carries `params` (`""` or `[]` when it takes none; any list `params` holds the members of one parameter list, one per item, never one form per item) and `return_type` as the skill documents them, and leaves a key out when the skill documents nothing for it; the other reading gives: No `return_type`: the return goes uncompared (no gap)
  - `cognify`, inventory reader: Only an arrow return written against the name with no parameter form (SKILL.md:134 for cognify, :137 for update) gives a return-only entry. The prose Return value / Returns sections (core-workflow.md:112 for add, :242-246 for cognify, :424 for update; full-api-reference.md:84, :145, :252) describe returns in words, so they give none; left open by: a form that writes only a `return_type` gives no `at`, so it is compared as one whose citations name no declaration; the other reading gives: Return-only entries such as cognify's `dict | DryRunEstimate` or add's `PipelineRunInfo | SimpleNamespace` would be compared with return annotations the skill says the source does not declare (no gap). update's 'UpdateResult dict' reads as `dict` (no gap)
  - `recall` (cognee/api/v1/recall/recall.py:620), signature judge: In `recall(node_name=...)` (a call in the Description cell of the add parameter table, references/core-workflow.md:64) the `...` is the value of the keyword argument `node_name=...`, a placeholder value, not a list member: the call passes only node_name and leaves out the required query_text, so it is a mismatch with no difference tag; left open by: An ellipsis (`...` or `…`) in a list stands for members it does not show and claims nothing about them: `(...)` and `(tasks, data, dataset, ...)` leave out no parameter; the other reading gives: Reading the `...` as an ellipsis in the argument list that stands for arguments it does not show (query_text among them) would give no mismatch
  - `search` (cognee/api/v1/search/search.py:45), signature judge: In `search(node_name=...)` (a call in the Description cell of the add parameter table, references/core-workflow.md:64) the `...` is the value of the keyword argument `node_name=...`, a placeholder value, not a list member: the call passes only node_name and leaves out the required query_text, so it is a mismatch with no difference tag; left open by: An ellipsis (`...` or `…`) in a list stands for members it does not show and claims nothing about them: `(...)` and `(tasks, data, dataset, ...)` leave out no parameter; the other reading gives: Reading the `...` as an ellipsis in the argument list that stands for arguments it does not show (query_text among them) would give no mismatch
  - `COGXDocument` (cognee/modules/migration/cogx.py:230), signature judge: the shared text is the form's text before `; ` (the six base fields); the header fields SKILL.md:203 lists after "plus the COGX 0.2 header, all optional" are recorded as the check's `members` (properties), not as members the form writes, so the form omits them; left open by: A form that opens with text the skill states once for several names, then `; ` and the name's own members (inventory-contract.md), writes both: the members the shared text states are members that form writes, read before its own; the other reading gives: reading that header list as members the shared text states, the form writes every constructor field in source order and there is no mismatch
  - `COGXEntity` (cognee/modules/migration/cogx.py:265), signature judge: the shared text is the form's text before `; ` (the six base fields); the header fields SKILL.md:203 lists after "plus the COGX 0.2 header, all optional" are recorded as the check's `members` (properties), not as members the form writes, so the form omits them; left open by: A form that opens with text the skill states once for several names, then `; ` and the name's own members (inventory-contract.md), writes both: the members the shared text states are members that form writes, read before its own; the other reading gives: reading that header list as members the shared text states, the form writes every constructor field in source order and there is no mismatch
  - `COGXEpisode` (cognee/modules/migration/cogx.py:254), signature judge: the shared text is the form's text before `; ` (the six base fields); the header fields SKILL.md:203 lists after "plus the COGX 0.2 header, all optional" are recorded as the check's `members` (properties), not as members the form writes, so the form omits them; left open by: A form that opens with text the skill states once for several names, then `; ` and the name's own members (inventory-contract.md), writes both: the members the shared text states are members that form writes, read before its own; the other reading gives: reading that header list as members the shared text states, the form writes every constructor field in source order and there is no mismatch
  - `COGXFact` (cognee/modules/migration/cogx.py:279), signature judge: the shared text is the form's text before `; ` (the six base fields); the header fields SKILL.md:203 lists after "plus the COGX 0.2 header, all optional" are recorded as the check's `members` (properties), not as members the form writes, so the form omits them; left open by: A form that opens with text the skill states once for several names, then `; ` and the name's own members (inventory-contract.md), writes both: the members the shared text states are members that form writes, read before its own; the other reading gives: reading that header list as members the shared text states, the form writes every constructor field in source order and there is no mismatch
  - `COGXMemory` (cognee/modules/migration/cogx.py:314), signature judge: the shared text is the form's text before `; ` (the six base fields); the header fields SKILL.md:203 lists after "plus the COGX 0.2 header, all optional" are recorded as the check's `members` (properties), not as members the form writes, so the form omits them; left open by: A form that opens with text the skill states once for several names, then `; ` and the name's own members (inventory-contract.md), writes both: the members the shared text states are members that form writes, read before its own; the other reading gives: reading that header list as members the shared text states, the form writes every constructor field in source order and there is no mismatch
  - `COGXMemoryBlock` (cognee/modules/migration/cogx.py:325), signature judge: the shared text is the form's text before `; ` (the six base fields); the header fields SKILL.md:203 lists after "plus the COGX 0.2 header, all optional" are recorded as the check's `members` (properties), not as members the form writes, so the form omits them; left open by: A form that opens with text the skill states once for several names, then `; ` and the name's own members (inventory-contract.md), writes both: the members the shared text states are members that form writes, read before its own; the other reading gives: reading that header list as members the shared text states, the form writes every constructor field in source order and there is no mismatch
  - `run_pipeline` (cognee/pipelines/__init__.py:1), signature judge: a name the module resolves only through its PEP 562 module-level `__getattr__` (a lazy re-export it lists in `__all__`) is not bound at module level by a definition or an import, so cognee/pipelines/__init__.py does not export `run_pipeline`: a doc_errors item is reported at references/pipelines-and-datapoints.md:237; left open by: An import's module must export the name (Python: bind it at module level, by a definition or an import; TS/JS: export it, by a declaration, an export list or a re-export), resolved in the source tree; a module the tree does not hold is left uncompared; the other reading gives: no mismatch: read as exporting the name (the import runs, through `__getattr__`), there is no doc_errors item and no Info observation
  - `task` (cognee/pipelines/__init__.py:1), signature judge: a name the module resolves only through its PEP 562 module-level `__getattr__` (a lazy re-export it lists in `__all__`) is not bound at module level by a definition or an import, so cognee/pipelines/__init__.py does not export `task`: doc_errors items are reported at references/pipelines-and-datapoints.md:120 and references/pipelines-and-datapoints.md:237; left open by: An import's module must export the name (Python: bind it at module level, by a definition or an import; TS/JS: export it, by a declaration, an export list or a re-export), resolved in the source tree; a module the tree does not hold is left uncompared; the other reading gives: no mismatch: read as exporting the name (the import runs, through `__getattr__`), there are no doc_errors items and no Info observations
  - `Task` (cognee/modules/pipelines/tasks/task.py:208), signature judge: `accepts_ctx`, which the class body does not annotate but `__init__` assigns on every instance (`self.accepts_ctx = ...`, L298 and L300), is a member the declaration declares: no doc_errors item for the properties list at references/full-api-reference.md:619; left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes, read as Annotations reads a parameter's type and by Equivalent spellings, when it writes one;; the other reading gives: an Info one: if only class-body declarations count, a doc_errors item (Not checked by script: Task) at references/full-api-reference.md:619
- **Scoped Out by the Brief:** `SessionNodeSetConflictError` (cognee/infrastructure/session/session_node_set.py:64), `describe_resolution` (cognee/shared/env_file.py:127), `load_env_file` (cognee/shared/env_file.py:112), `run_migrations` (cognee/run_migrations.py:18), `setup_logging` (cognee/shared/logging_utils.py:345), `start_visualization_server` (cognee/shared/utils.py:734), `wait_for_background_tasks` (cognee/infrastructure/background_tasks.py:109)
- **Nested Entry Points:** `cognee/api/v1/api_keys/routers/__init__.py` inside `cognee/__init__.py`: `get_api_key_management_router`; `cognee/api/v1/cloud/routers/__init__.py` inside `cognee/__init__.py`: `get_checks_router`; `cognee/api/v1/permissions/routers/__init__.py` inside `cognee/__init__.py`: `get_permissions_router`; `cognee/api/v1/settings/routers/__init__.py` inside `cognee/__init__.py`: `get_settings_router`
- **Extraction Gaps:** `COGXRecord` (cognee/modules/migration/cogx.py:349), `COGX_VERSION` (cognee/modules/migration/cogx.py:23), `Drop` (cognee/pipelines/types.py:48), `EXPORT_FORMATS` (cognee/modules/migration/export.py:43), `IMPORT_MODES` (cognee/modules/migration/sources/base.py:19), `MemoryEntry` (cognee/memory/entries.py:213), `logger` (cognee/__init__.py:34), `session` (cognee/api/v1/session/__init__.py:8)

### Category Scores

| Category | Score |
|----------|-------|
| Export Coverage | 100% |
| Signature Accuracy | 98.93% |
| Type Coverage | 100% |

Provenance line check: source lines not checked for 3 of 110 entries: no definition-line rule for their file or export type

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
| 1 | references/core-workflow.md | `search` | SKILL.md shows search(query_text, query_type=SearchType.HYBRID_COMPLETION, ...) -> list[SearchResult], whose list states optionality and so makes query_text required. references/core-workflow.md shows the call search(node_name=...), which passes no query_text. | SKILL.md:135 | 64 | references/core-workflow.md |
| 2 | references/core-workflow.md | `recall` | SKILL.md shows recall(query_text: str, query_type: SearchType \| None = None, *, ...) -> list[RecallResponse] with query_text required. references/core-workflow.md shows the call recall(node_name=...), which passes no query_text. | SKILL.md:158 | 64 | references/core-workflow.md |

**Exports Cross-Checked:** 150
**Mismatches Found:** 2

## External Validation

### SKF Skill Check
- **Validated:** yes
- **Quality Score:** 90/100
- **Errors:** 0
- **Warnings:** 1
- **Diagnostics:** body.max_tokens (warn) at SKILL.md:1: body token estimate 7406 exceeds max 5000

### Tessl Review
- **Result:** off: set tessl_review_workspace in preferences.yaml to enable

### Combined External Score
- **External Validation Score:** 90.0%
- **Tools used:** SKF Skill Check

## Completeness Score

**Result:** **FAIL**, not scored: the hard gate blocked this run on 4 Critical or High gap(s), listed first in the Gap Report.

## Gap Report

**Total Gaps:** 54
**Blocking (Critical + High):** 4
**Non-blocking (Medium + Low + Info):** 50

### Remediation Summary

| Severity | Count | Estimated Effort |
|----------|-------|------------------|
| Critical | 2 | signature-mismatch (2): update each documented signature to the one the source defines |
| High | 2 | split-body-mismatch (2): correct the file each Source names so both files document the export alike, or, where the two forms document different declarations, add beside each form the citation and the module or owner its remediation names |
| Medium | 1 | stale-documentation (1): check each name against the source and the brief's scope, then update or remove its documentation or fix the scope (Update Skill does not repair it) |
| Low | 1 | external-validator (1): apply each SKF Skill Check diagnostic or Tessl Review suggestion to SKILL.md as its remediation says, or make SKF Skill Check run again when it did not run |
| Info | 48 | observation (48): apply each only when you agree, as its remediation says, since it is advisory (a documented extra needs no change) |
| **Total** | **54** | |

### GAP-001: Signature mismatch: recall (form 2 of 4)

**Severity:** Critical
**Category:** Coverage (signature-mismatch)
**Source:** cognee/api/v1/recall/recall.py:620
**Export:** recall

**Issue:** documented `recall(node_name=...)`, source `async def recall(query_text: str, query_type: SearchType | None = None, *, datasets: list[str] | None = None, dataset_ids: list[UUID] | None = None, top_k: int = 15, auto_route: bool = True, scope: str | list[str] | None = None, system_prompt: str | None = None, system_prompt_path: str = 'answer_simple_question.txt', node_type: type | None = NodeSet, node_name: list[str] | None = None, node_name_filter_operator: str = 'OR', only_context: bool = False, session_id: str | None = None, context_profile: str = 'qa', record_context_usage: bool = False, wide_search_top_k: int | None = None, triplet_distance_penalty: float | None = None, feedback_influence: float = get_base_config().default_feedback_influence, verbose: bool = False, retriever_specific_config: dict | None = None, response_model: type | None = None, neighborhood_depth: int | None = None, neighborhood_seed_top_k: int | None = None, include_references: bool = False, tool_connections: list[str] | None = None, tools_trigger: str = 'always', code_query: dict | None = None, user: object | None = None, llm_config: LLMConfig | None = None, embedding_config: EmbeddingConfig | None = None, max_routed_datasets: int | None = None) -> list[RecallResponse]`: call passes only node_name and leaves out the required parameter query_text (no default) (documented form 2 of 4: `recall(node_name=...)`)

**Remediation:** Update the documented signature of `recall` from `recall(node_name=...)` to `async def recall(query_text: str, query_type: SearchType | None = None, *, datasets: list[str] | None = None, dataset_ids: list[UUID] | None = None, top_k: int = 15, auto_route: bool = True, scope: str | list[str] | None = None, system_prompt: str | None = None, system_prompt_path: str = 'answer_simple_question.txt', node_type: type | None = NodeSet, node_name: list[str] | None = None, node_name_filter_operator: str = 'OR', only_context: bool = False, session_id: str | None = None, context_profile: str = 'qa', record_context_usage: bool = False, wide_search_top_k: int | None = None, triplet_distance_penalty: float | None = None, feedback_influence: float = get_base_config().default_feedback_influence, verbose: bool = False, retriever_specific_config: dict | None = None, response_model: type | None = None, neighborhood_depth: int | None = None, neighborhood_seed_top_k: int | None = None, include_references: bool = False, tool_connections: list[str] | None = None, tools_trigger: str = 'always', code_query: dict | None = None, user: object | None = None, llm_config: LLMConfig | None = None, embedding_config: EmbeddingConfig | None = None, max_routed_datasets: int | None = None) -> list[RecallResponse]`, the signature the source defines at `cognee/api/v1/recall/recall.py:620`.

### GAP-002: Signature mismatch: search (form 4 of 7)

**Severity:** Critical
**Category:** Coverage (signature-mismatch)
**Source:** cognee/api/v1/search/search.py:45
**Export:** search

**Issue:** documented `search(node_name=...)`, source `async def search(query_text: str, query_type: SearchType = SearchType.HYBRID_COMPLETION, user: User | None = None, datasets: list[str] | str | None = None, dataset_ids: list[UUID] | UUID | None = None, system_prompt_path: str = 'answer_simple_question.txt', system_prompt: str | None = None, top_k: int = 15, node_type: type | None = NodeSet, node_name: list[str] | None = None, node_name_filter_operator: str = 'OR', only_context: bool = False, session_id: str | None = None, wide_search_top_k: int | None = None, triplet_distance_penalty: float | None = None, feedback_influence: float = get_base_config().default_feedback_influence, verbose: bool = False, retriever_specific_config: dict | None = None, neighborhood_depth: int | None = None, neighborhood_seed_top_k: int | None = None, skills: list[str | Skill] | None = None, tools: list[str] | None = None, max_iter: int | None = None, include_references: bool = False, llm_config: LLMConfig | None = None, embedding_config: EmbeddingConfig | None = None, code_query: dict[str, Any] | None = None, max_routed_datasets: int | None = None) -> list[SearchResult]`: call passes only node_name and leaves out the required parameter query_text (no default) (documented form 4 of 7: `search(node_name=...)`)

**Remediation:** Update the documented signature of `search` from `search(node_name=...)` to `async def search(query_text: str, query_type: SearchType = SearchType.HYBRID_COMPLETION, user: User | None = None, datasets: list[str] | str | None = None, dataset_ids: list[UUID] | UUID | None = None, system_prompt_path: str = 'answer_simple_question.txt', system_prompt: str | None = None, top_k: int = 15, node_type: type | None = NodeSet, node_name: list[str] | None = None, node_name_filter_operator: str = 'OR', only_context: bool = False, session_id: str | None = None, wide_search_top_k: int | None = None, triplet_distance_penalty: float | None = None, feedback_influence: float = get_base_config().default_feedback_influence, verbose: bool = False, retriever_specific_config: dict | None = None, neighborhood_depth: int | None = None, neighborhood_seed_top_k: int | None = None, skills: list[str | Skill] | None = None, tools: list[str] | None = None, max_iter: int | None = None, include_references: bool = False, llm_config: LLMConfig | None = None, embedding_config: EmbeddingConfig | None = None, code_query: dict[str, Any] | None = None, max_routed_datasets: int | None = None) -> list[SearchResult]`, the signature the source defines at `cognee/api/v1/search/search.py:45`.

### GAP-052: Split-body mismatch: search (references/core-workflow.md)

**Severity:** High
**Category:** Coherence (split-body-mismatch)
**Source:** references/core-workflow.md:64
**Export:** search

**Issue:** SKILL.md shows search(query_text, query_type=SearchType.HYBRID_COMPLETION, ...) -> list[SearchResult], whose list states optionality and so makes query_text required. references/core-workflow.md shows the call search(node_name=...), which passes no query_text.

**Remediation:** Edit references/core-workflow.md:64: its call `search(node_name=...)` passes no `query_text`, which the declaration at cognee/api/v1/search/search.py:45 requires (no default). Take the form of SKILL.md:135, `search(query_text, query_type=SearchType.HYBRID_COMPLETION, ...) -> list[SearchResult]`, which agrees with cognee/api/v1/search/search.py:45: write the call with its required first argument, e.g. `search(query_text, node_name=[...])`.

### GAP-053: Split-body mismatch: recall (references/core-workflow.md)

**Severity:** High
**Category:** Coherence (split-body-mismatch)
**Source:** references/core-workflow.md:64
**Export:** recall

**Issue:** SKILL.md shows recall(query_text: str, query_type: SearchType | None = None, *, ...) -> list[RecallResponse] with query_text required. references/core-workflow.md shows the call recall(node_name=...), which passes no query_text.

**Remediation:** Edit references/core-workflow.md:64: its call `recall(node_name=...)` passes no `query_text`, which the declaration at cognee/api/v1/recall/recall.py:620 requires (no default). Take the form of SKILL.md:158, `recall(query_text: str, query_type: SearchType | None = None, *, ...) -> list[RecallResponse]`, which agrees with cognee/api/v1/recall/recall.py:620: write the call with its required first argument, e.g. `recall(query_text, node_name=[...])`.

### GAP-042: Stale documentation: run_migrations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** SKILL.md:148
**Export:** run_migrations

**Issue:** `SKILL.md:148` documents `run_migrations`, which the entry point `cognee/__init__.py` exports and `cognee/run_migrations.py:18` defines, a file `/home/armel/Projects/OSS/oms-wt-w6/forge-data/oms-cognee/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `run_migrations` belongs on the surface: `/home/armel/Projects/OSS/oms-wt-w6/forge-data/oms-cognee/skill-brief.yaml` scopes out `cognee/run_migrations.py:18`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `cognee/run_migrations.py` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `cognee/run_migrations.py` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `run_migrations` at SKILL.md:148.

### GAP-054: SKF Skill Check: body.max_tokens

**Severity:** Low
**Category:** External (external-validator)
**Source:** SKILL.md:1

**Issue:** body token estimate 7406 exceeds max 5000

**Remediation:** Reduce body to ~5000 tokens or fewer. Token count is a whitespace-split approximation.

### GAP-003: Partial signature: COGXDocument

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/cogx.py:230
**Export:** COGXDocument

**Issue:** the skill labels its documented form of `COGXDocument` partial, and it leaves out only members the source marks optional: documented `external_system="unknown", external_id, scope=COGXScope(), created_at=None, updated_at=None, metadata={}; *, kind="document", content, title=None, mime_type=None`, source `COGXDocument(*, external_system: str = "unknown", external_id: str, scope: COGXScope = COGXScope(), created_at: datetime | None = None, updated_at: datetime | None = None, metadata: dict[str, Any] = {}, origin: COGXOrigin | None = None, version: int | None = None, content_type: str | None = None, content_hash: str | None = None, checksum: str | None = None, tags: list[str] = [], contributors: list[COGXContributor] = [], accountable: str | None = None, ai_involvement: AIInvolvement | None = None, subject: list[str] = [], semantic_kind: SemanticKind | None = None, valid_from: datetime | None = None, valid_to: datetime | None = None, invalidated_by: str | None = None, evidence: list[COGXEvidence] = [], confidence: COGXConfidence | None = None, kind: Literal["document"] = "document", content: str, title: str | None = None, mime_type: str | None = None)`: the form writes defaults, so it claims its list is complete, but it leaves out the 16 optional COGX 0.2 header fields the pydantic constructor takes from COGXRecordBase (cogx.py:192-207): origin, version, content_type, content_hash, checksum, tags, contributors, accountable, ai_involvement, subject, semantic_kind, valid_from, valid_to, invalidated_by, evidence, confidence; every parameter it does write matches by name and optionality

**Remediation:** No change: the documented form of `COGXDocument` is labelled partial and leaves out only optional members of the signature the source defines at `cognee/modules/migration/cogx.py:230`.

### GAP-004: Partial signature: COGXEpisode

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/cogx.py:254
**Export:** COGXEpisode

**Issue:** the skill labels its documented form of `COGXEpisode` partial, and it leaves out only members the source marks optional: documented `external_system="unknown", external_id, scope=COGXScope(), created_at=None, updated_at=None, metadata={}; *, kind="episode", turns=[], title=None`, source `COGXEpisode(*, external_system: str = "unknown", external_id: str, scope: COGXScope = COGXScope(), created_at: datetime | None = None, updated_at: datetime | None = None, metadata: dict[str, Any] = {}, origin: COGXOrigin | None = None, version: int | None = None, content_type: str | None = None, content_hash: str | None = None, checksum: str | None = None, tags: list[str] = [], contributors: list[COGXContributor] = [], accountable: str | None = None, ai_involvement: AIInvolvement | None = None, subject: list[str] = [], semantic_kind: SemanticKind | None = None, valid_from: datetime | None = None, valid_to: datetime | None = None, invalidated_by: str | None = None, evidence: list[COGXEvidence] = [], confidence: COGXConfidence | None = None, kind: Literal["episode"] = "episode", turns: list[COGXTurn] = [], title: str | None = None)`: the form writes defaults, so it claims its list is complete, but it leaves out the 16 optional COGX 0.2 header fields the pydantic constructor takes from COGXRecordBase (cogx.py:192-207): origin, version, content_type, content_hash, checksum, tags, contributors, accountable, ai_involvement, subject, semantic_kind, valid_from, valid_to, invalidated_by, evidence, confidence; every parameter it does write matches by name and optionality

**Remediation:** No change: the documented form of `COGXEpisode` is labelled partial and leaves out only optional members of the signature the source defines at `cognee/modules/migration/cogx.py:254`.

### GAP-005: Partial signature: COGXEntity

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/cogx.py:265
**Export:** COGXEntity

**Issue:** the skill labels its documented form of `COGXEntity` partial, and it leaves out only members the source marks optional: documented `external_system="unknown", external_id, scope=COGXScope(), created_at=None, updated_at=None, metadata={}; *, kind="entity", name, entity_type=None, description=None, aliases=[], attributes={}`, source `COGXEntity(*, external_system: str = "unknown", external_id: str, scope: COGXScope = COGXScope(), created_at: datetime | None = None, updated_at: datetime | None = None, metadata: dict[str, Any] = {}, origin: COGXOrigin | None = None, version: int | None = None, content_type: str | None = None, content_hash: str | None = None, checksum: str | None = None, tags: list[str] = [], contributors: list[COGXContributor] = [], accountable: str | None = None, ai_involvement: AIInvolvement | None = None, subject: list[str] = [], semantic_kind: SemanticKind | None = None, valid_from: datetime | None = None, valid_to: datetime | None = None, invalidated_by: str | None = None, evidence: list[COGXEvidence] = [], confidence: COGXConfidence | None = None, kind: Literal["entity"] = "entity", name: str, entity_type: str | None = None, description: str | None = None, aliases: list[str] = [], attributes: dict[str, Any] = {})`: the form writes defaults, so it claims its list is complete, but it leaves out the 16 optional COGX 0.2 header fields the pydantic constructor takes from COGXRecordBase (cogx.py:192-207): origin, version, content_type, content_hash, checksum, tags, contributors, accountable, ai_involvement, subject, semantic_kind, valid_from, valid_to, invalidated_by, evidence, confidence; every parameter it does write matches by name and optionality

**Remediation:** No change: the documented form of `COGXEntity` is labelled partial and leaves out only optional members of the signature the source defines at `cognee/modules/migration/cogx.py:265`.

### GAP-006: Partial signature: COGXFact

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/cogx.py:279
**Export:** COGXFact

**Issue:** the skill labels its documented form of `COGXFact` partial, and it leaves out only members the source marks optional: documented `external_system="unknown", external_id, scope=COGXScope(), created_at=None, updated_at=None, metadata={}; *, kind="fact", subject_ref, predicate, object_ref, fact_text=None, valid_at=None, invalid_at=None, provenance=[]`, source `COGXFact(*, external_system: str = "unknown", external_id: str, scope: COGXScope = COGXScope(), created_at: datetime | None = None, updated_at: datetime | None = None, metadata: dict[str, Any] = {}, origin: COGXOrigin | None = None, version: int | None = None, content_type: str | None = None, content_hash: str | None = None, checksum: str | None = None, tags: list[str] = [], contributors: list[COGXContributor] = [], accountable: str | None = None, ai_involvement: AIInvolvement | None = None, subject: list[str] = [], semantic_kind: SemanticKind | None = None, valid_from: datetime | None = None, valid_to: datetime | None = None, invalidated_by: str | None = None, evidence: list[COGXEvidence] = [], confidence: COGXConfidence | None = None, kind: Literal["fact"] = "fact", subject_ref: str, predicate: str, object_ref: str, fact_text: str | None = None, valid_at: datetime | None = None, invalid_at: datetime | None = None, provenance: list[str] = [])`: the form writes defaults, so it claims its list is complete, but it leaves out the 16 optional COGX 0.2 header fields the pydantic constructor takes from COGXRecordBase (cogx.py:192-207): origin, version, content_type, content_hash, checksum, tags, contributors, accountable, ai_involvement, subject, semantic_kind, valid_from, valid_to, invalidated_by, evidence, confidence; every parameter it does write matches by name and optionality

**Remediation:** No change: the documented form of `COGXFact` is labelled partial and leaves out only optional members of the signature the source defines at `cognee/modules/migration/cogx.py:279`.

### GAP-007: Partial signature: COGXMemory

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/cogx.py:314
**Export:** COGXMemory

**Issue:** the skill labels its documented form of `COGXMemory` partial, and it leaves out only members the source marks optional: documented `external_system="unknown", external_id, scope=COGXScope(), created_at=None, updated_at=None, metadata={}; *, kind="memory", content, categories=[]`, source `COGXMemory(*, external_system: str = "unknown", external_id: str, scope: COGXScope = COGXScope(), created_at: datetime | None = None, updated_at: datetime | None = None, metadata: dict[str, Any] = {}, origin: COGXOrigin | None = None, version: int | None = None, content_type: str | None = None, content_hash: str | None = None, checksum: str | None = None, tags: list[str] = [], contributors: list[COGXContributor] = [], accountable: str | None = None, ai_involvement: AIInvolvement | None = None, subject: list[str] = [], semantic_kind: SemanticKind | None = None, valid_from: datetime | None = None, valid_to: datetime | None = None, invalidated_by: str | None = None, evidence: list[COGXEvidence] = [], confidence: COGXConfidence | None = None, kind: Literal["memory"] = "memory", content: str, categories: list[str] = [])`: the form writes defaults, so it claims its list is complete, but it leaves out the 16 optional COGX 0.2 header fields the pydantic constructor takes from COGXRecordBase (cogx.py:192-207): origin, version, content_type, content_hash, checksum, tags, contributors, accountable, ai_involvement, subject, semantic_kind, valid_from, valid_to, invalidated_by, evidence, confidence; every parameter it does write matches by name and optionality

**Remediation:** No change: the documented form of `COGXMemory` is labelled partial and leaves out only optional members of the signature the source defines at `cognee/modules/migration/cogx.py:314`.

### GAP-008: Partial signature: COGXMemoryBlock

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/cogx.py:325
**Export:** COGXMemoryBlock

**Issue:** the skill labels its documented form of `COGXMemoryBlock` partial, and it leaves out only members the source marks optional: documented `external_system="unknown", external_id, scope=COGXScope(), created_at=None, updated_at=None, metadata={}; *, kind="memory_block", label, value, limit=None`, source `COGXMemoryBlock(*, external_system: str = "unknown", external_id: str, scope: COGXScope = COGXScope(), created_at: datetime | None = None, updated_at: datetime | None = None, metadata: dict[str, Any] = {}, origin: COGXOrigin | None = None, version: int | None = None, content_type: str | None = None, content_hash: str | None = None, checksum: str | None = None, tags: list[str] = [], contributors: list[COGXContributor] = [], accountable: str | None = None, ai_involvement: AIInvolvement | None = None, subject: list[str] = [], semantic_kind: SemanticKind | None = None, valid_from: datetime | None = None, valid_to: datetime | None = None, invalidated_by: str | None = None, evidence: list[COGXEvidence] = [], confidence: COGXConfidence | None = None, kind: Literal["memory_block"] = "memory_block", label: str, value: str, limit: int | None = None)`: the form writes defaults, so it claims its list is complete, but it leaves out the 16 optional COGX 0.2 header fields the pydantic constructor takes from COGXRecordBase (cogx.py:192-207): origin, version, content_type, content_hash, checksum, tags, contributors, accountable, ai_involvement, subject, semantic_kind, valid_from, valid_to, invalidated_by, evidence, confidence; every parameter it does write matches by name and optionality

**Remediation:** No change: the documented form of `COGXMemoryBlock` is labelled partial and leaves out only optional members of the signature the source defines at `cognee/modules/migration/cogx.py:325`.

### GAP-009: Not checked by script: run_pipeline

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/pipelines-and-datapoints.md:237
**Export:** run_pipeline

**Issue:** the skill documents `run_pipeline` at `references/pipelines-and-datapoints.md:237` otherwise than the source: `from cognee.pipelines import task, run_pipeline`: cognee/pipelines/__init__.py binds no `run_pipeline` at module level by a definition or an import; it only lists the name in `__all__` (L45) and resolves it lazily through the module-level `__getattr__` over `_LEGACY_IMPORTS` (L22-L37), which imports cognee.modules.pipelines.operations.run_pipeline on first access (`cognee/pipelines/__init__.py:1`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-010: Not checked by script: task

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/pipelines-and-datapoints.md:120
**Export:** task

**Issue:** the skill documents `task` at `references/pipelines-and-datapoints.md:120` otherwise than the source: `from cognee.pipelines import task`: cognee/pipelines/__init__.py binds no `task` at module level by a definition or an import; it only lists the name in `__all__` (L48) and resolves it lazily through the module-level `__getattr__` over `_LEGACY_IMPORTS` (L22-L37), which imports cognee.modules.pipelines.tasks.task on first access (`cognee/pipelines/__init__.py:1`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-011: Not checked by script: task

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/pipelines-and-datapoints.md:237
**Export:** task

**Issue:** the skill documents `task` at `references/pipelines-and-datapoints.md:237` otherwise than the source: `from cognee.pipelines import task, run_pipeline`: cognee/pipelines/__init__.py binds no `task` at module level by a definition or an import; it only lists the name in `__all__` (L48) and resolves it lazily through the module-level `__getattr__` over `_LEGACY_IMPORTS` (L22-L37), which imports cognee.modules.pipelines.tasks.task on first access (`cognee/pipelines/__init__.py:1`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-012: Documented extra: CogneeApiError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:10
**Export:** CogneeApiError

**Issue:** `SKILL.md:298` documents `CogneeApiError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeApiError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:10` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-013: Documented extra: CogneeConfigurationError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:99
**Export:** CogneeConfigurationError

**Issue:** `SKILL.md:110` documents `CogneeConfigurationError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeConfigurationError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:99` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-014: Documented extra: CogneeSystemError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:69
**Export:** CogneeSystemError

**Issue:** `SKILL.md:299` documents `CogneeSystemError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeSystemError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:69` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-015: Documented extra: CogneeTransientError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:114
**Export:** CogneeTransientError

**Issue:** `SKILL.md:302` documents `CogneeTransientError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeTransientError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:114` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-016: Documented extra: CogneeValidationError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:84
**Export:** CogneeValidationError

**Issue:** `SKILL.md:184` documents `CogneeValidationError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeValidationError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:84` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-017: Documented extra: DataPoint

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/low_level.py:2
**Export:** DataPoint

**Issue:** `SKILL.md:292` documents `DataPoint`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DataPoint` is a documented extra, a name the source still declares at `cognee/low_level.py:2` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-018: Documented extra: DistillationResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/session_distillation/models.py:232
**Export:** DistillationResult

**Issue:** `references/full-api-reference.md:443` documents `DistillationResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DistillationResult` is a documented extra, a name the source still declares at `cognee/modules/session_distillation/models.py:232` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-019: Documented extra: Edge

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/formats.py:15
**Export:** Edge

**Issue:** `SKILL.md:228` documents `Edge`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Edge` is a documented extra, a name the source still declares at `cognee/modules/migration/formats.py:15` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-020: Documented extra: ImproveResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/improve/result.py:225
**Export:** ImproveResult

**Issue:** `SKILL.md:104` documents `ImproveResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ImproveResult` is a documented extra, a name the source still declares at `cognee/modules/improve/result.py:225` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-021: Documented extra: MemoryStatus

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/cognify/memory_status.py:79
**Export:** MemoryStatus

**Issue:** `references/full-api-reference.md:270` documents `MemoryStatus`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MemoryStatus` is a documented extra, a name the source still declares at `cognee/modules/cognify/memory_status.py:79` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-022: Documented extra: PipelineRunCompleted

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:84
**Export:** PipelineRunCompleted

**Issue:** `references/full-api-reference.md:308` documents `PipelineRunCompleted`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunCompleted` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:84` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-023: Documented extra: PipelineRunErrored

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:97
**Export:** PipelineRunErrored

**Issue:** `references/core-workflow.md:112` documents `PipelineRunErrored`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunErrored` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:97` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-024: Documented extra: PipelineRunInfo

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:35
**Export:** PipelineRunInfo

**Issue:** `references/full-api-reference.md:640` documents `PipelineRunInfo`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunInfo` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:35` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-025: Documented extra: PipelineRunStarted

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:76
**Export:** PipelineRunStarted

**Issue:** `references/full-api-reference.md:308` documents `PipelineRunStarted`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunStarted` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:76` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-026: Documented extra: UpdateResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/update/result.py:37
**Export:** UpdateResult

**Issue:** `references/core-workflow.md:424` documents `UpdateResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `UpdateResult` is a documented extra, a name the source still declares at `cognee/api/v1/update/result.py:37` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-027: Documented extra: __version__

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/__init__.py:22
**Export:** __version__

**Issue:** `SKILL.md:149` documents `__version__`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `__version__` is a documented extra, a name the source still declares at `cognee/__init__.py:22` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-028: Documented extra: add_data_points

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/tasks/storage/add_data_points.py:91
**Export:** add_data_points

**Issue:** `references/core-workflow.md:220` documents `add_data_points`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `add_data_points` is a documented extra, a name the source still declares at `cognee/tasks/storage/add_data_points.py:91` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-029: Documented extra: exceptions

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/__init__.py:1
**Export:** exceptions

**Issue:** `SKILL.md:296` documents `exceptions`, which the enumerated source API surface lacks and the source still declares; of the 7 files that declare it, the skill cites only the package `cognee/exceptions/__init__.py` and its same-named module `cognee/exceptions/exceptions.py`, so the gap is at the package

**Remediation:** No change: `exceptions` is a documented extra, a name the source still declares at `cognee/exceptions/__init__.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-030: Documented extra: find_remediation

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/remediation.py:131
**Export:** find_remediation

**Issue:** `SKILL.md:304` documents `find_remediation`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `find_remediation` is a documented extra, a name the source still declares at `cognee/exceptions/remediation.py:131` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-031: Documented extra: generate_pipeline_id

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/utils/generate_pipeline_id.py:4
**Export:** generate_pipeline_id

**Issue:** `references/pipelines-and-datapoints.md:289` documents `generate_pipeline_id`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `generate_pipeline_id` is a documented extra, a name the source still declares at `cognee/modules/pipelines/utils/generate_pipeline_id.py:4` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-032: Documented extra: get_default_tasks

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/cognify/cognify.py:1214
**Export:** get_default_tasks

**Issue:** `references/core-workflow.md:210` documents `get_default_tasks`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_default_tasks` is a documented extra, a name the source still declares at `cognee/api/v1/cognify/cognify.py:1214` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-033: Documented extra: get_errored_run_info

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:118
**Export:** get_errored_run_info

**Issue:** `references/full-api-reference.md:648` documents `get_errored_run_info`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_errored_run_info` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:118` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-034: Documented extra: get_pipeline_executor

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/pipeline_execution_mode.py:156
**Export:** get_pipeline_executor

**Issue:** `references/pipelines-and-datapoints.md:343` documents `get_pipeline_executor`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_pipeline_executor` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/pipeline_execution_mode.py:156` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-035: Documented extra: graph_model_from_spec

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/graph_models/compiler.py:132
**Export:** graph_model_from_spec

**Issue:** `references/full-api-reference.md:323` documents `graph_model_from_spec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `graph_model_from_spec` is a documented extra, a name the source still declares at `cognee/modules/graph_models/compiler.py:132` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-036: Documented extra: graph_spec_to_json_schema

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/graph_models/compiler.py:116
**Export:** graph_spec_to_json_schema

**Issue:** `references/full-api-reference.md:323` documents `graph_spec_to_json_schema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `graph_spec_to_json_schema` is a documented extra, a name the source still declares at `cognee/modules/graph_models/compiler.py:116` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-037: Documented extra: pipeline_needs_llm

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:180
**Export:** pipeline_needs_llm

**Issue:** `SKILL.md:278` documents `pipeline_needs_llm`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `pipeline_needs_llm` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:180` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-038: Documented extra: pipelines

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/__init__.py:1
**Export:** pipelines

**Issue:** `SKILL.md:145` documents `pipelines`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `pipelines` is a documented extra, a name the source still declares at `cognee/modules/pipelines/__init__.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-039: Documented extra: raise_if_cognify_errored

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/cognify/cognify.py:121
**Export:** raise_if_cognify_errored

**Issue:** `references/core-workflow.md:244` documents `raise_if_cognify_errored`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `raise_if_cognify_errored` is a documented extra, a name the source still declares at `cognee/api/v1/cognify/cognify.py:121` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-040: Documented extra: remediation_for

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/remediation.py:146
**Export:** remediation_for

**Issue:** `SKILL.md:304` documents `remediation_for`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `remediation_for` is a documented extra, a name the source still declares at `cognee/exceptions/remediation.py:146` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-041: Documented extra: resolve_authorized_user_datasets

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/resolve_authorized_user_datasets.py:14
**Export:** resolve_authorized_user_datasets

**Issue:** `references/pipelines-and-datapoints.md:194` documents `resolve_authorized_user_datasets`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `resolve_authorized_user_datasets` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/resolve_authorized_user_datasets.py:14` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-043: Documented extra: setup_and_check_environment

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/setup_and_check_environment.py:28
**Export:** setup_and_check_environment

**Issue:** `references/full-api-reference.md:310` documents `setup_and_check_environment`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `setup_and_check_environment` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/setup_and_check_environment.py:28` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-044: Documented extra: task

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:132
**Export:** task

**Issue:** `references/pipelines-and-datapoints.md:35` documents `task`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `task` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:132` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-045: Documented extra: task_summary

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:189
**Export:** task_summary

**Issue:** `references/pipelines-and-datapoints.md:36` documents `task_summary`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `task_summary` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:189` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-046: Documented extra: tools

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/tools/tools.py:1
**Export:** tools

**Issue:** `SKILL.md:181` documents `tools`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `tools` is a documented extra, a name the source still declares at `cognee/api/v1/tools/tools.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-047: Documented extra: validate_pipeline_tasks

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/validate_pipeline_tasks.py:5
**Export:** validate_pipeline_tasks

**Issue:** `references/full-api-reference.md:310` documents `validate_pipeline_tasks`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_pipeline_tasks` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/validate_pipeline_tasks.py:5` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-048: Documented extra: validate_provider_config

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/preflight/config_preflight.py:186
**Export:** validate_provider_config

**Issue:** `SKILL.md:234` documents `validate_provider_config`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_provider_config` is a documented extra, a name the source still declares at `cognee/modules/preflight/config_preflight.py:186` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-049: Documented extra: visualize_graph_json

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/visualize/visualize.py:272
**Export:** visualize_graph_json

**Issue:** `references/full-api-reference.md:378` documents `visualize_graph_json`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `visualize_graph_json` is a documented extra, a name the source still declares at `cognee/api/v1/visualize/visualize.py:272` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-050: Documented extra: visualize_multi_user_graph

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/visualize/visualize.py:584
**Export:** visualize_multi_user_graph

**Issue:** `references/full-api-reference.md:380` documents `visualize_multi_user_graph`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `visualize_multi_user_graph` is a documented extra, a name the source still declares at `cognee/api/v1/visualize/visualize.py:584` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-051: Documented extra: visualize_semantic_json

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/visualize/visualize.py:318
**Export:** visualize_semantic_json

**Issue:** `references/full-api-reference.md:379` documents `visualize_semantic_json`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `visualize_semantic_json` is a documented extra, a name the source still declares at `cognee/api/v1/visualize/visualize.py:318` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### Discovery Quality

**Discovery Test:** not run: the hard gate blocked the run
