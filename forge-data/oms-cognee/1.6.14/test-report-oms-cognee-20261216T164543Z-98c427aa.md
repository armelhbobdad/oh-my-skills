---
workflowType: 'test-skill'
skillName: 'oms-cognee'
skillDir: '/home/armel/Projects/OSS/oms-wt-w6/skills/oms-cognee/1.6.14/oms-cognee'
runId: '20261216T164543Z-98c427aa'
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
testDate: '2026-12-16T16:45:43Z'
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

**Mode Rationale:** metadata.json sets `skill_type: 'single'`, an individual skill, so the run tests it in naive mode: API-surface coverage, with a structural coherence check and no coherence category in scoring.

**Analysis Plan:**
- Coverage Check: at the Deep tier (ast-grep, gh and QMD available), the recipe runner extracts the public API from the local source tree at the pinned commit 4fb106d (v1.6.14) and reconciles it with the names SKILL.md and its references document; subagents compare each documented signature with its declaration, with `--doc-errors` for import lines and members; the metadata export counts, the numerator ground truth and the provenance map's definition lines are cross-checked.
- Coherence Check: naive mode: structural checks only, that SKILL.md's references resolve and its body and reference files agree; not scored as a category.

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
| `ImproveKwargs` | - | yes | - | - | WARN |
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
| `RememberKwargs` | - | yes | - | - | WARN |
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
| `run_tasks_parallel` | function | yes | yes (Info) | cognee/modules/pipelines/operations/run_parallel.py:8 | WARN |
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
- **Signature Mismatches:** 0, plus 7 graded Low or Info and counted as matching
- **Stale Documentation:** 41, documented extras included
- **Scoring Warnings:**
  - Type Coverage leaves out each name the stale-scope guard restored or the extraction recorded with no kind, such as an extraction gap (the provenance map, when one is given, gives it no kind Type Coverage reads at its file): `session`
- **Borderline Calls:**
  - `COGXDocument` (SKILL.md:203), inventory reader: The shared text for COGXDocument, COGXEpisode, COGXEntity, COGXFact, COGXMemory and COGXMemoryBlock is the base-field span `external_system="unknown", external_id, scope=COGXScope(), created_at=None, updated_at=None, metadata={}`; the 16 COGX 0.2 header fields the cell lists after the words 'all optional' are left out, because spelled out as bare names in a list that states defaults they would each claim to be required; left open by: Where the skill documents several names and states members they share once, in the same place (a table row, a paragraph) or over a table for all its rows (a sentence or caption just above it, or its column header), each name's entry carries that shared text in its `params` (in its `usage_signature`, for a usage form), never in a `methods` item, which still starts with the method's name: the shared text first, the members the place states once without the words that introduce them, then `; `, then the name's own members as the skill writes them; the other reading gives: With the header fields (origin, version, content_type, ...) spelled out as bare names, each would claim a required parameter: a Critical signature-mismatch against a model that defaults them. As read, a left-out optional member of this partial form is at most an Info omitted-optional observation
  - `cognify` (SKILL.md:134), inventory reader: The Key params cells of `cognee.cognify` (SKILL.md:134, `-> {dataset_id: PipelineRunInfo} ... or DryRunEstimate`) and `cognee.update` (SKILL.md:137, `-> dict`) link to the parameters and write only a return, so each is read as a form that writes only a return_type, with no `at`; left open by: An entry with no compared form gives its place as `at` too, a form that writes only a `return_type` (below) aside, so a gap about its name, such as a stale name's, cites that line; the other reading gives: Read as no form, neither row gives an entry. No gap either way: cognify's declaration has no return annotation, and update's returns dict
  - `run_pipeline` (references/full-api-reference.md:305), inventory reader: The detached code span `(steps, *, data=None, user=None, dataset=None, pipeline_name="pipeline", context=None) -> list` that the sentence attaches to the lightweight `run_pipeline` is read as that function's params and return_type. It cites run_pipeline.py, so it is never compared with the orchestrator's forms (pipeline.py); left open by: A function's, a method's or a class's form the skill writes as a call expression of its own name ... is recorded whole in `usage_signature` ... while a class's form written as a parameter list or a signature that is not such a call stays in `params`; the other reading gives: Read as description, the line gives no entry. No gap either way: it agrees with references/pipelines-and-datapoints.md:223
  - `Task` (SKILL.md:278), inventory reader: `Constructor: Task(executable, *args, ...)` is a call of the class's own name in running text, so it is recorded in usage_signature, as a call expression of its own name is; left open by: A constructor a place writes (`def __init__(self, ...)`, `constructor(...)`, in a class body, a methods list, a row's cell or running text) is its class's form, never a `method` entry: the class's `params`; the other reading gives: Recorded as params, the same members would be read as a default-marked parameter list. It matches the __init__ either way, so there is no gap
  - `run_tasks_parallel` (references/pipelines-and-datapoints.md:303), inventory reader: references/full-api-reference.md:309 writes the declared annotation `-> Callable[[Any], Generator[Any, Any, Any]]`, and references/pipelines-and-datapoints.md:303 writes `-> Task` (what the body returns). SKILL.md:145 states no return. The two reference forms disagree, so a split-body mismatch is reported; left open by: A return type gets no such reading: one form's return type that leaves out a member of the other form's union disagrees with it, since a caller following that form is not told it can get that member back; the other reading gives: Each file notes that the annotation says Callable and the body returns a Task. Read as agreement, there would be no split-body gap
  - `ConflictDetail` (references/full-api-reference.md:473), inventory reader: The reference bullets for ConflictDetail and ConflictFact list the model's `name: Type` spans and are recorded as `fields`, not a parameter list. They state no constructor optionality, so they are not cross-checked against the constructor calls at SKILL.md:185, which default `facts`, `selected_fact_id`, `kept_fact_ids`, `sources` and the rest; left open by: A name documented in several places is listed once per place, each entry with that place's form; the other reading gives: Read as a typed parameter list, the bullet states optionality (`resolution_source ... = "review"`, `write_pending: bool = False`). Its unmarked members would then claim to be required, giving a split-body mismatch with SKILL.md:185 for each member SKILL.md defaults
  - `start_ui` (SKILL.md:238), inventory reader: A return stated only in a prose sentence outside the form is description, so it gives no return_type. This covers start_ui ('returns `Optional[subprocess.Popen]` synchronously') and `task` at references/pipelines-and-datapoints.md:130 ('returns a `TaskSpec`'); left open by: a function or method carries `params` (`""` or `[]` when it takes none; ...) and `return_type` as the skill documents them, and leaves a key out when the skill documents nothing for it; the other reading gives: With return_type Optional[subprocess.Popen] for start_ui and TaskSpec for task, each source's return annotation would be compared. That gives a signature-mismatch only if the annotation differs (for task, if it also returns a decorator)
  - `add` (references/full-api-reference.md:38), inventory reader: A heading that writes `cognee.x(...)` (add, cognify, search, memify, update, get_schema_inventory, get_memory_provenance_graph, visualize_memory_provenance, export, push, validate, report) is read as a form: a usage whose ellipsis stands for members it does not show; left open by: a heading or an export table's first cell that writes `name()` is a form, recorded as written; the other reading gives: Read as mentions, these headings give no entries. No gap either way: an ellipsis claims nothing
  - `PipelineRunInfo` (references/core-workflow.md:112), inventory reader: A parenthetical member list written right after a type's name is read as that type's fields, so the type gets an entry there. This covers PipelineRunInfo at core-workflow.md:112, UpdateResult, DistillationResult, MemoryStatus, RememberKwargs and ImproveKwargs; left open by: A name the skill documents is one that a place writes a form, `methods`, `properties` or `fields` of; the other reading gives: Read as mentions, these types get no entries, so a listed field the source type lacks would go unreported (an Info member observation)
  - `COGXDocument` (cognee/modules/migration/cogx.py:230), signature judge: The form's shared text is the plan's `params` before `; ` (the six base fields); the 16 COGX 0.2 header fields SKILL.md:203 names in words after them, "all optional", are not in the form, which writes defaults and so claims a complete list: they are left out, an omitted-optional mismatch (Info under the row's Key params partial label); left open by: A form that opens with text the skill states once for several names, then `; ` and the name's own members (inventory-contract.md), writes both: the members the shared text states are members that form writes, read before its own; the other reading gives: No mismatch if the 16 header fields the row states once for all six record types are read as members this form writes, as optional; read instead as unmarked bare names in a list that states optionality, a Critical optionality mismatch
  - `COGXEntity` (cognee/modules/migration/cogx.py:265), signature judge: The form's shared text is the plan's `params` before `; ` (the six base fields); the 16 COGX 0.2 header fields SKILL.md:203 names in words after them, "all optional", are not in the form, which writes defaults and so claims a complete list: they are left out, an omitted-optional mismatch (Info under the row's Key params partial label); left open by: A form that opens with text the skill states once for several names, then `; ` and the name's own members (inventory-contract.md), writes both: the members the shared text states are members that form writes, read before its own; the other reading gives: No mismatch if the 16 header fields the row states once for all six record types are read as members this form writes, as optional; read instead as unmarked bare names in a list that states optionality, a Critical optionality mismatch
  - `COGXEpisode` (cognee/modules/migration/cogx.py:254), signature judge: The form's shared text is the plan's `params` before `; ` (the six base fields); the 16 COGX 0.2 header fields SKILL.md:203 names in words after them, "all optional", are not in the form, which writes defaults and so claims a complete list: they are left out, an omitted-optional mismatch (Info under the row's Key params partial label); left open by: A form that opens with text the skill states once for several names, then `; ` and the name's own members (inventory-contract.md), writes both: the members the shared text states are members that form writes, read before its own; the other reading gives: No mismatch if the 16 header fields the row states once for all six record types are read as members this form writes, as optional; read instead as unmarked bare names in a list that states optionality, a Critical optionality mismatch
  - `COGXFact` (cognee/modules/migration/cogx.py:279), signature judge: The form's shared text is the plan's `params` before `; ` (the six base fields); the 16 COGX 0.2 header fields SKILL.md:203 names in words after them, "all optional", are not in the form, which writes defaults and so claims a complete list: they are left out, an omitted-optional mismatch (Info under the row's Key params partial label); left open by: A form that opens with text the skill states once for several names, then `; ` and the name's own members (inventory-contract.md), writes both: the members the shared text states are members that form writes, read before its own; the other reading gives: No mismatch if the 16 header fields the row states once for all six record types are read as members this form writes, as optional; read instead as unmarked bare names in a list that states optionality, a Critical optionality mismatch
  - `COGXMemory` (cognee/modules/migration/cogx.py:314), signature judge: The form's shared text is the plan's `params` before `; ` (the six base fields); the 16 COGX 0.2 header fields SKILL.md:203 names in words after them, "all optional", are not in the form, which writes defaults and so claims a complete list: they are left out, an omitted-optional mismatch (Info under the row's Key params partial label); left open by: A form that opens with text the skill states once for several names, then `; ` and the name's own members (inventory-contract.md), writes both: the members the shared text states are members that form writes, read before its own; the other reading gives: No mismatch if the 16 header fields the row states once for all six record types are read as members this form writes, as optional; read instead as unmarked bare names in a list that states optionality, a Critical optionality mismatch
  - `COGXMemoryBlock` (cognee/modules/migration/cogx.py:325), signature judge: The form's shared text is the plan's `params` before `; ` (the six base fields); the 16 COGX 0.2 header fields SKILL.md:203 names in words after them, "all optional", are not in the form, which writes defaults and so claims a complete list: they are left out, an omitted-optional mismatch (Info under the row's Key params partial label); left open by: A form that opens with text the skill states once for several names, then `; ` and the name's own members (inventory-contract.md), writes both: the members the shared text states are members that form writes, read before its own; the other reading gives: No mismatch if the 16 header fields the row states once for all six record types are read as members this form writes, as optional; read instead as unmarked bare names in a list that states optionality, a Critical optionality mismatch
  - `run_pipeline` (cognee/pipelines/__init__.py:31), signature judge: `from cognee.pipelines import task, run_pipeline` (references/pipelines-and-datapoints.md:237): cognee/pipelines/__init__.py binds no `run_pipeline` at module level by a definition or an import, but lists it in `__all__` (line 45) and serves it through its PEP 562 module `__getattr__` (lines 22-37) from cognee.modules.pipelines.operations.run_pipeline, which defines it at line 37, so the import resolves at runtime; read as exported, no doc_error; left open by: An import's module must export the name (Python: bind it at module level, by a definition or an import; TS/JS: export it, by a declaration, an export list or a re-export), resolved in the source tree; a module the tree does not hold is left uncompared; the other reading gives: an Info doc_error (Not checked by script: run_pipeline) at references/pipelines-and-datapoints.md:237
  - `task` (cognee/pipelines/__init__.py:31), signature judge: `from cognee.pipelines import task` (references/pipelines-and-datapoints.md:120) and `from cognee.pipelines import task, run_pipeline` (references/pipelines-and-datapoints.md:237): cognee/pipelines/__init__.py binds no `task` at module level by a definition or an import, but lists it in `__all__` (line 48) and serves it through its PEP 562 module `__getattr__` (lines 22-37) from cognee.modules.pipelines.tasks.task, which defines it at line 132, so the import resolves at runtime; read as exported, no doc_error; left open by: An import's module must export the name (Python: bind it at module level, by a definition or an import; TS/JS: export it, by a declaration, an export list or a re-export), resolved in the source tree; a module the tree does not hold is left uncompared; the other reading gives: two Info doc_errors (Not checked by script: task) at references/pipelines-and-datapoints.md:120 and references/pipelines-and-datapoints.md:237
- **Scoped Out by the Brief:** `SessionNodeSetConflictError` (cognee/infrastructure/session/session_node_set.py:64), `describe_resolution` (cognee/shared/env_file.py:127), `load_env_file` (cognee/shared/env_file.py:112), `run_migrations` (cognee/run_migrations.py:18), `setup_logging` (cognee/shared/logging_utils.py:345), `start_visualization_server` (cognee/shared/utils.py:734), `wait_for_background_tasks` (cognee/infrastructure/background_tasks.py:109)
- **Nested Entry Points:** `cognee/api/v1/api_keys/routers/__init__.py` inside `cognee/__init__.py`: `get_api_key_management_router`; `cognee/api/v1/cloud/routers/__init__.py` inside `cognee/__init__.py`: `get_checks_router`; `cognee/api/v1/permissions/routers/__init__.py` inside `cognee/__init__.py`: `get_permissions_router`; `cognee/api/v1/settings/routers/__init__.py` inside `cognee/__init__.py`: `get_settings_router`
- **Extraction Gaps:** `COGXRecord` (cognee/modules/migration/cogx.py:349), `COGX_VERSION` (cognee/modules/migration/cogx.py:23), `Drop` (cognee/pipelines/types.py:48), `EXPORT_FORMATS` (cognee/modules/migration/export.py:43), `IMPORT_MODES` (cognee/modules/migration/sources/base.py:19), `MemoryEntry` (cognee/memory/entries.py:213), `logger` (cognee/__init__.py:34), `session` (cognee/api/v1/session/__init__.py:8)

### Category Scores

| Category | Score |
|----------|-------|
| Export Coverage | 100% |
| Signature Accuracy | 100% |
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
| 1 | references/pipelines-and-datapoints.md | `run_tasks_parallel` | references/full-api-reference.md shows `run_tasks_parallel(tasks: list[Task]) -> Callable[[Any], Generator[Any, Any, Any]]`, references/pipelines-and-datapoints.md `run_tasks_parallel(tasks: list[Task]) -> Task` | references/full-api-reference.md:309 | 303 | none |

**Exports Cross-Checked:** 150
**Mismatches Found:** 1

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
- **External Validation Score:** 90%
- **Tools used:** SKF Skill Check

## Completeness Score

**Result:** **FAIL**, not scored: the hard gate blocked this run on 1 Critical or High gap(s), listed first in the Gap Report.

## Gap Report

**Total Gaps:** 50
**Blocking (Critical + High):** 1
**Non-blocking (Medium + Low + Info):** 49

### Remediation Summary

| Severity | Count | Estimated Effort |
|----------|-------|------------------|
| Critical | 0 | None |
| High | 1 | split-body-mismatch (1): correct the file each Source names so both files document the export alike, or, where the two forms document different declarations, add beside each form the citation and the module or owner its remediation names |
| Medium | 1 | stale-documentation (1): check each name against the source and the brief's scope, then update or remove its documentation or fix the scope (Update Skill does not repair it) |
| Low | 1 | external-validator (1): apply each SKF Skill Check diagnostic or Tessl Review suggestion to SKILL.md as its remediation says, or make SKF Skill Check run again when it did not run |
| Info | 47 | observation (47): apply each only when you agree, as its remediation says, since it is advisory (a documented extra needs no change) |
| **Total** | **50** | |

### GAP-049: Split-body mismatch: run_tasks_parallel (references/full-api-reference.md, references/pipelines-and-datapoints.md)

**Severity:** High
**Category:** Coherence (split-body-mismatch)
**Source:** references/pipelines-and-datapoints.md:303
**Export:** run_tasks_parallel

**Issue:** references/full-api-reference.md shows run_tasks_parallel(tasks: list[Task]) -> Callable[[Any], Generator[Any, Any, Any]], references/pipelines-and-datapoints.md run_tasks_parallel(tasks: list[Task]) -> Task

**Remediation:** Both forms agree with the declaration at cognee/modules/pipelines/operations/run_parallel.py:8: references/full-api-reference.md:309 writes its declared return annotation `Callable[[Any], Generator[Any, Any, Any]]`, and references/pipelines-and-datapoints.md:303 writes `-> Task`, the value the body returns at cognee/modules/pipelines/operations/run_parallel.py:45 (a return annotation the body contradicts, which the signature rules read as agreeing). Only the return type differs. Edit references/pipelines-and-datapoints.md:303 so its form writes the return that references/full-api-reference.md:309 writes, keeping the note that the body returns a `Task`, so the two references give one return type for `run_tasks_parallel`.

### GAP-039: Stale documentation: run_migrations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** SKILL.md:148
**Export:** run_migrations

**Issue:** `SKILL.md:148` documents `run_migrations`, which the entry point `cognee/__init__.py` exports and `cognee/run_migrations.py:18` defines, a file `/home/armel/Projects/OSS/oms-wt-w6/forge-data/oms-cognee/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `run_migrations` belongs on the surface: `/home/armel/Projects/OSS/oms-wt-w6/forge-data/oms-cognee/skill-brief.yaml` scopes out `cognee/run_migrations.py:18`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `cognee/run_migrations.py` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `cognee/run_migrations.py` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `run_migrations` at SKILL.md:148.

### GAP-050: SKF Skill Check: body.max_tokens

**Severity:** Low
**Category:** External (external-validator)
**Source:** SKILL.md:1

**Issue:** body token estimate 7406 exceeds max 5000

**Remediation:** Reduce body to ~5000 tokens or fewer. Token count is a whitespace-split approximation.

### GAP-001: Partial signature: COGXDocument

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/cogx.py:230
**Export:** COGXDocument

**Issue:** the skill labels its documented form of `COGXDocument` partial, and it leaves out only members the source marks optional: documented `COGXDocument(external_system="unknown", external_id, scope=COGXScope(), created_at=None, updated_at=None, metadata={}; *, kind="document", content, title=None, mime_type=None)`, source `(*, external_system: str = "unknown", external_id: str, scope: COGXScope = Field(default_factory=COGXScope), created_at: datetime | None = None, updated_at: datetime | None = None, metadata: dict[str, Any] = Field(default_factory=dict), origin: COGXOrigin | None = None, version: int | None = None, content_type: str | None = None, content_hash: str | None = None, checksum: str | None = None, tags: list[str] = Field(default_factory=list), contributors: list[COGXContributor] = Field(default_factory=list), accountable: str | None = None, ai_involvement: AIInvolvement | None = None, subject: list[str] = Field(default_factory=list), semantic_kind: SemanticKind | None = None, valid_from: datetime | None = None, valid_to: datetime | None = None, invalidated_by: str | None = None, evidence: list[COGXEvidence] = Field(default_factory=list), confidence: COGXConfidence | None = None, kind: Literal["document"] = "document", content: str, title: str | None = None, mime_type: str | None = None)`: the documented list writes defaults, so it claims to be complete, and leaves out only the 16 optional COGX 0.2 header fields COGXRecordBase declares at lines 192-207 (origin, version, content_type, content_hash, checksum, tags, contributors, accountable, ai_involvement, subject, semantic_kind, valid_from, valid_to, invalidated_by, evidence, confidence); every member it writes matches the generated keyword-only constructor (base fields first), required and optional alike

**Remediation:** No change: the documented form of `COGXDocument` is labelled partial and leaves out only optional members of the signature the source defines at `cognee/modules/migration/cogx.py:230`.

### GAP-002: Partial signature: COGXEpisode

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/cogx.py:254
**Export:** COGXEpisode

**Issue:** the skill labels its documented form of `COGXEpisode` partial, and it leaves out only members the source marks optional: documented `COGXEpisode(external_system="unknown", external_id, scope=COGXScope(), created_at=None, updated_at=None, metadata={}; *, kind="episode", turns=[], title=None)`, source `(*, external_system: str = "unknown", external_id: str, scope: COGXScope = Field(default_factory=COGXScope), created_at: datetime | None = None, updated_at: datetime | None = None, metadata: dict[str, Any] = Field(default_factory=dict), origin: COGXOrigin | None = None, version: int | None = None, content_type: str | None = None, content_hash: str | None = None, checksum: str | None = None, tags: list[str] = Field(default_factory=list), contributors: list[COGXContributor] = Field(default_factory=list), accountable: str | None = None, ai_involvement: AIInvolvement | None = None, subject: list[str] = Field(default_factory=list), semantic_kind: SemanticKind | None = None, valid_from: datetime | None = None, valid_to: datetime | None = None, invalidated_by: str | None = None, evidence: list[COGXEvidence] = Field(default_factory=list), confidence: COGXConfidence | None = None, kind: Literal["episode"] = "episode", turns: list[COGXTurn] = Field(default_factory=list), title: str | None = None)`: the documented list writes defaults, so it claims to be complete, and leaves out only the 16 optional COGX 0.2 header fields COGXRecordBase declares at lines 192-207 (origin, version, content_type, content_hash, checksum, tags, contributors, accountable, ai_involvement, subject, semantic_kind, valid_from, valid_to, invalidated_by, evidence, confidence); every member it writes matches the generated keyword-only constructor (base fields first), required and optional alike

**Remediation:** No change: the documented form of `COGXEpisode` is labelled partial and leaves out only optional members of the signature the source defines at `cognee/modules/migration/cogx.py:254`.

### GAP-003: Partial signature: COGXEntity

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/cogx.py:265
**Export:** COGXEntity

**Issue:** the skill labels its documented form of `COGXEntity` partial, and it leaves out only members the source marks optional: documented `COGXEntity(external_system="unknown", external_id, scope=COGXScope(), created_at=None, updated_at=None, metadata={}; *, kind="entity", name, entity_type=None, description=None, aliases=[], attributes={})`, source `(*, external_system: str = "unknown", external_id: str, scope: COGXScope = Field(default_factory=COGXScope), created_at: datetime | None = None, updated_at: datetime | None = None, metadata: dict[str, Any] = Field(default_factory=dict), origin: COGXOrigin | None = None, version: int | None = None, content_type: str | None = None, content_hash: str | None = None, checksum: str | None = None, tags: list[str] = Field(default_factory=list), contributors: list[COGXContributor] = Field(default_factory=list), accountable: str | None = None, ai_involvement: AIInvolvement | None = None, subject: list[str] = Field(default_factory=list), semantic_kind: SemanticKind | None = None, valid_from: datetime | None = None, valid_to: datetime | None = None, invalidated_by: str | None = None, evidence: list[COGXEvidence] = Field(default_factory=list), confidence: COGXConfidence | None = None, kind: Literal["entity"] = "entity", name: str, entity_type: str | None = None, description: str | None = None, aliases: list[str] = Field(default_factory=list), attributes: dict[str, Any] = Field(default_factory=dict))`: the documented list writes defaults, so it claims to be complete, and leaves out only the 16 optional COGX 0.2 header fields COGXRecordBase declares at lines 192-207 (origin, version, content_type, content_hash, checksum, tags, contributors, accountable, ai_involvement, subject, semantic_kind, valid_from, valid_to, invalidated_by, evidence, confidence); every member it writes matches the generated keyword-only constructor (base fields first), required and optional alike

**Remediation:** No change: the documented form of `COGXEntity` is labelled partial and leaves out only optional members of the signature the source defines at `cognee/modules/migration/cogx.py:265`.

### GAP-004: Partial signature: COGXFact

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/cogx.py:279
**Export:** COGXFact

**Issue:** the skill labels its documented form of `COGXFact` partial, and it leaves out only members the source marks optional: documented `COGXFact(external_system="unknown", external_id, scope=COGXScope(), created_at=None, updated_at=None, metadata={}; *, kind="fact", subject_ref, predicate, object_ref, fact_text=None, valid_at=None, invalid_at=None, provenance=[])`, source `(*, external_system: str = "unknown", external_id: str, scope: COGXScope = Field(default_factory=COGXScope), created_at: datetime | None = None, updated_at: datetime | None = None, metadata: dict[str, Any] = Field(default_factory=dict), origin: COGXOrigin | None = None, version: int | None = None, content_type: str | None = None, content_hash: str | None = None, checksum: str | None = None, tags: list[str] = Field(default_factory=list), contributors: list[COGXContributor] = Field(default_factory=list), accountable: str | None = None, ai_involvement: AIInvolvement | None = None, subject: list[str] = Field(default_factory=list), semantic_kind: SemanticKind | None = None, valid_from: datetime | None = None, valid_to: datetime | None = None, invalidated_by: str | None = None, evidence: list[COGXEvidence] = Field(default_factory=list), confidence: COGXConfidence | None = None, kind: Literal["fact"] = "fact", subject_ref: str, predicate: str, object_ref: str, fact_text: str | None = None, valid_at: datetime | None = None, invalid_at: datetime | None = None, provenance: list[str] = Field(default_factory=list))`: the documented list writes defaults, so it claims to be complete, and leaves out only the 16 optional COGX 0.2 header fields COGXRecordBase declares at lines 192-207 (origin, version, content_type, content_hash, checksum, tags, contributors, accountable, ai_involvement, subject, semantic_kind, valid_from, valid_to, invalidated_by, evidence, confidence); every member it writes matches the generated keyword-only constructor (base fields first), required and optional alike

**Remediation:** No change: the documented form of `COGXFact` is labelled partial and leaves out only optional members of the signature the source defines at `cognee/modules/migration/cogx.py:279`.

### GAP-005: Partial signature: COGXMemory

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/cogx.py:314
**Export:** COGXMemory

**Issue:** the skill labels its documented form of `COGXMemory` partial, and it leaves out only members the source marks optional: documented `COGXMemory(external_system="unknown", external_id, scope=COGXScope(), created_at=None, updated_at=None, metadata={}; *, kind="memory", content, categories=[])`, source `(*, external_system: str = "unknown", external_id: str, scope: COGXScope = Field(default_factory=COGXScope), created_at: datetime | None = None, updated_at: datetime | None = None, metadata: dict[str, Any] = Field(default_factory=dict), origin: COGXOrigin | None = None, version: int | None = None, content_type: str | None = None, content_hash: str | None = None, checksum: str | None = None, tags: list[str] = Field(default_factory=list), contributors: list[COGXContributor] = Field(default_factory=list), accountable: str | None = None, ai_involvement: AIInvolvement | None = None, subject: list[str] = Field(default_factory=list), semantic_kind: SemanticKind | None = None, valid_from: datetime | None = None, valid_to: datetime | None = None, invalidated_by: str | None = None, evidence: list[COGXEvidence] = Field(default_factory=list), confidence: COGXConfidence | None = None, kind: Literal["memory"] = "memory", content: str, categories: list[str] = Field(default_factory=list))`: the documented list writes defaults, so it claims to be complete, and leaves out only the 16 optional COGX 0.2 header fields COGXRecordBase declares at lines 192-207 (origin, version, content_type, content_hash, checksum, tags, contributors, accountable, ai_involvement, subject, semantic_kind, valid_from, valid_to, invalidated_by, evidence, confidence); every member it writes matches the generated keyword-only constructor (base fields first), required and optional alike

**Remediation:** No change: the documented form of `COGXMemory` is labelled partial and leaves out only optional members of the signature the source defines at `cognee/modules/migration/cogx.py:314`.

### GAP-006: Partial signature: COGXMemoryBlock

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/cogx.py:325
**Export:** COGXMemoryBlock

**Issue:** the skill labels its documented form of `COGXMemoryBlock` partial, and it leaves out only members the source marks optional: documented `COGXMemoryBlock(external_system="unknown", external_id, scope=COGXScope(), created_at=None, updated_at=None, metadata={}; *, kind="memory_block", label, value, limit=None)`, source `(*, external_system: str = "unknown", external_id: str, scope: COGXScope = Field(default_factory=COGXScope), created_at: datetime | None = None, updated_at: datetime | None = None, metadata: dict[str, Any] = Field(default_factory=dict), origin: COGXOrigin | None = None, version: int | None = None, content_type: str | None = None, content_hash: str | None = None, checksum: str | None = None, tags: list[str] = Field(default_factory=list), contributors: list[COGXContributor] = Field(default_factory=list), accountable: str | None = None, ai_involvement: AIInvolvement | None = None, subject: list[str] = Field(default_factory=list), semantic_kind: SemanticKind | None = None, valid_from: datetime | None = None, valid_to: datetime | None = None, invalidated_by: str | None = None, evidence: list[COGXEvidence] = Field(default_factory=list), confidence: COGXConfidence | None = None, kind: Literal["memory_block"] = "memory_block", label: str, value: str, limit: int | None = None)`: the documented list writes defaults, so it claims to be complete, and leaves out only the 16 optional COGX 0.2 header fields COGXRecordBase declares at lines 192-207 (origin, version, content_type, content_hash, checksum, tags, contributors, accountable, ai_involvement, subject, semantic_kind, valid_from, valid_to, invalidated_by, evidence, confidence); every member it writes matches the generated keyword-only constructor (base fields first), required and optional alike

**Remediation:** No change: the documented form of `COGXMemoryBlock` is labelled partial and leaves out only optional members of the signature the source defines at `cognee/modules/migration/cogx.py:325`.

### GAP-007: Annotation contradicted: run_tasks_parallel (form 2 of 3)

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/operations/run_parallel.py:8
**Export:** run_tasks_parallel

**Issue:** the source annotates the return of `run_tasks_parallel` otherwise than the skill documents, and its body returns the documented type at `cognee/modules/pipelines/operations/run_parallel.py:45`: documented `(tasks: list[Task]) -> Task`, source `(tasks: list[Task]) -> Callable[[Any], Generator[Any, Any, Any]]`: documented return type Task differs from the declared annotation Callable[[Any], Generator[Any, Any, Any]]; the body returns Task(parallel_run) at line 45 (documented form 2 of 3: `(tasks: list[Task]) -> Task`)

**Remediation:** No change to the skill: it documents what `run_tasks_parallel` returns, as `cognee/modules/pipelines/operations/run_parallel.py:45` shows. Report the return annotation at `cognee/modules/pipelines/operations/run_parallel.py:8` upstream, since the body contradicts it.

### GAP-008: Documented extra: CogneeApiError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:10
**Export:** CogneeApiError

**Issue:** `SKILL.md:298` documents `CogneeApiError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeApiError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:10` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-009: Documented extra: CogneeConfigurationError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:99
**Export:** CogneeConfigurationError

**Issue:** `SKILL.md:110` documents `CogneeConfigurationError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeConfigurationError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:99` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-010: Documented extra: CogneeSystemError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:69
**Export:** CogneeSystemError

**Issue:** `SKILL.md:299` documents `CogneeSystemError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeSystemError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:69` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-011: Documented extra: CogneeTransientError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:114
**Export:** CogneeTransientError

**Issue:** `SKILL.md:302` documents `CogneeTransientError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeTransientError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:114` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-012: Documented extra: CogneeValidationError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:84
**Export:** CogneeValidationError

**Issue:** `SKILL.md:184` documents `CogneeValidationError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeValidationError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:84` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-013: Documented extra: DataPoint

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/low_level.py:2
**Export:** DataPoint

**Issue:** `SKILL.md:292` documents `DataPoint`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DataPoint` is a documented extra, a name the source still declares at `cognee/low_level.py:2` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-014: Documented extra: DistillationResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/session_distillation/models.py:232
**Export:** DistillationResult

**Issue:** `references/full-api-reference.md:443` documents `DistillationResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DistillationResult` is a documented extra, a name the source still declares at `cognee/modules/session_distillation/models.py:232` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-015: Documented extra: Edge

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/migration/formats.py:15
**Export:** Edge

**Issue:** `SKILL.md:228` documents `Edge`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Edge` is a documented extra, a name the source still declares at `cognee/modules/migration/formats.py:15` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-016: Documented extra: ImproveKwargs

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/improve/improve.py:90
**Export:** ImproveKwargs

**Issue:** `SKILL.md:159` documents `ImproveKwargs`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ImproveKwargs` is a documented extra, a name the source still declares at `cognee/api/v1/improve/improve.py:90` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-017: Documented extra: MemoryStatus

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/cognify/memory_status.py:79
**Export:** MemoryStatus

**Issue:** `references/full-api-reference.md:270` documents `MemoryStatus`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MemoryStatus` is a documented extra, a name the source still declares at `cognee/modules/cognify/memory_status.py:79` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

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

### GAP-023: Documented extra: UpdateResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/update/result.py:37
**Export:** UpdateResult

**Issue:** `references/core-workflow.md:424` documents `UpdateResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `UpdateResult` is a documented extra, a name the source still declares at `cognee/api/v1/update/result.py:37` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-024: Documented extra: __version__

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/__init__.py:22
**Export:** __version__

**Issue:** `SKILL.md:149` documents `__version__`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `__version__` is a documented extra, a name the source still declares at `cognee/__init__.py:22` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-025: Documented extra: add_data_points

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/tasks/storage/add_data_points.py:91
**Export:** add_data_points

**Issue:** `references/core-workflow.md:220` documents `add_data_points`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `add_data_points` is a documented extra, a name the source still declares at `cognee/tasks/storage/add_data_points.py:91` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-026: Documented extra: exceptions

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/__init__.py:1
**Export:** exceptions

**Issue:** `SKILL.md:296` documents `exceptions`, which the enumerated source API surface lacks and the source still declares; of the 7 files that declare it, the skill cites only the package `cognee/exceptions/__init__.py` and its same-named module `cognee/exceptions/exceptions.py`, so the gap is at the package

**Remediation:** No change: `exceptions` is a documented extra, a name the source still declares at `cognee/exceptions/__init__.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-027: Documented extra: find_remediation

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/remediation.py:131
**Export:** find_remediation

**Issue:** `SKILL.md:304` documents `find_remediation`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `find_remediation` is a documented extra, a name the source still declares at `cognee/exceptions/remediation.py:131` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-028: Documented extra: generate_pipeline_id

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/utils/generate_pipeline_id.py:4
**Export:** generate_pipeline_id

**Issue:** `references/pipelines-and-datapoints.md:289` documents `generate_pipeline_id`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `generate_pipeline_id` is a documented extra, a name the source still declares at `cognee/modules/pipelines/utils/generate_pipeline_id.py:4` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-029: Documented extra: get_default_tasks

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/cognify/cognify.py:1214
**Export:** get_default_tasks

**Issue:** `references/core-workflow.md:210` documents `get_default_tasks`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_default_tasks` is a documented extra, a name the source still declares at `cognee/api/v1/cognify/cognify.py:1214` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-030: Documented extra: get_errored_run_info

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:118
**Export:** get_errored_run_info

**Issue:** `references/full-api-reference.md:648` documents `get_errored_run_info`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_errored_run_info` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:118` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-031: Documented extra: get_pipeline_executor

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/pipeline_execution_mode.py:156
**Export:** get_pipeline_executor

**Issue:** `references/pipelines-and-datapoints.md:343` documents `get_pipeline_executor`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_pipeline_executor` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/pipeline_execution_mode.py:156` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-032: Documented extra: graph_model_from_spec

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/graph_models/compiler.py:132
**Export:** graph_model_from_spec

**Issue:** `references/full-api-reference.md:323` documents `graph_model_from_spec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `graph_model_from_spec` is a documented extra, a name the source still declares at `cognee/modules/graph_models/compiler.py:132` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-033: Documented extra: graph_spec_to_json_schema

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/graph_models/compiler.py:116
**Export:** graph_spec_to_json_schema

**Issue:** `references/full-api-reference.md:323` documents `graph_spec_to_json_schema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `graph_spec_to_json_schema` is a documented extra, a name the source still declares at `cognee/modules/graph_models/compiler.py:116` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-034: Documented extra: pipeline_needs_llm

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:180
**Export:** pipeline_needs_llm

**Issue:** `SKILL.md:278` documents `pipeline_needs_llm`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `pipeline_needs_llm` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:180` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-035: Documented extra: pipelines

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/__init__.py:1
**Export:** pipelines

**Issue:** `SKILL.md:145` documents `pipelines`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `pipelines` is a documented extra, a name the source still declares at `cognee/modules/pipelines/__init__.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-036: Documented extra: raise_if_cognify_errored

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/cognify/cognify.py:121
**Export:** raise_if_cognify_errored

**Issue:** `references/core-workflow.md:244` documents `raise_if_cognify_errored`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `raise_if_cognify_errored` is a documented extra, a name the source still declares at `cognee/api/v1/cognify/cognify.py:121` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-037: Documented extra: remediation_for

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/remediation.py:146
**Export:** remediation_for

**Issue:** `SKILL.md:304` documents `remediation_for`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `remediation_for` is a documented extra, a name the source still declares at `cognee/exceptions/remediation.py:146` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-038: Documented extra: resolve_authorized_user_datasets

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/resolve_authorized_user_datasets.py:14
**Export:** resolve_authorized_user_datasets

**Issue:** `references/pipelines-and-datapoints.md:194` documents `resolve_authorized_user_datasets`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `resolve_authorized_user_datasets` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/resolve_authorized_user_datasets.py:14` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-040: Documented extra: setup_and_check_environment

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/setup_and_check_environment.py:28
**Export:** setup_and_check_environment

**Issue:** `references/full-api-reference.md:310` documents `setup_and_check_environment`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `setup_and_check_environment` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/setup_and_check_environment.py:28` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-041: Documented extra: task

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:132
**Export:** task

**Issue:** `references/pipelines-and-datapoints.md:35` documents `task`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `task` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:132` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-042: Documented extra: task_summary

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/tasks/task.py:189
**Export:** task_summary

**Issue:** `references/pipelines-and-datapoints.md:36` documents `task_summary`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `task_summary` is a documented extra, a name the source still declares at `cognee/modules/pipelines/tasks/task.py:189` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-043: Documented extra: tools

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/tools/tools.py:1
**Export:** tools

**Issue:** `SKILL.md:181` documents `tools`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `tools` is a documented extra, a name the source still declares at `cognee/api/v1/tools/tools.py:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-044: Documented extra: validate_pipeline_tasks

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/layers/validate_pipeline_tasks.py:5
**Export:** validate_pipeline_tasks

**Issue:** `references/full-api-reference.md:310` documents `validate_pipeline_tasks`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_pipeline_tasks` is a documented extra, a name the source still declares at `cognee/modules/pipelines/layers/validate_pipeline_tasks.py:5` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-045: Documented extra: validate_provider_config

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/preflight/config_preflight.py:186
**Export:** validate_provider_config

**Issue:** `SKILL.md:234` documents `validate_provider_config`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_provider_config` is a documented extra, a name the source still declares at `cognee/modules/preflight/config_preflight.py:186` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-046: Documented extra: visualize_graph_json

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/visualize/visualize.py:272
**Export:** visualize_graph_json

**Issue:** `references/full-api-reference.md:378` documents `visualize_graph_json`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `visualize_graph_json` is a documented extra, a name the source still declares at `cognee/api/v1/visualize/visualize.py:272` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-047: Documented extra: visualize_multi_user_graph

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/visualize/visualize.py:584
**Export:** visualize_multi_user_graph

**Issue:** `references/full-api-reference.md:380` documents `visualize_multi_user_graph`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `visualize_multi_user_graph` is a documented extra, a name the source still declares at `cognee/api/v1/visualize/visualize.py:584` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-048: Documented extra: visualize_semantic_json

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/visualize/visualize.py:318
**Export:** visualize_semantic_json

**Issue:** `references/full-api-reference.md:379` documents `visualize_semantic_json`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `visualize_semantic_json` is a documented extra, a name the source still declares at `cognee/api/v1/visualize/visualize.py:318` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### Discovery Quality

**Discovery Test:** not run: the hard gate blocked the run
