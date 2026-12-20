---
workflowType: 'test-skill'
skillName: 'oms-cognee'
skillDir: 'skills/oms-cognee/1.6.16/oms-cognee'
runId: '20261220T193022Z-bb7ffe10'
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
testDate: '2026-12-20T19:30:22Z'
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

**Mode Rationale:** metadata.json records `skill_type: 'single'`, so this is an individual skill and naive mode applies.

**Analysis Plan:**
- Coverage Check: the public API surface of cognee 1.6.16 read from the source at the pinned commit 29f88df, compared with SKILL.md and references/ for export coverage, signature accuracy and type coverage (Deep tier, AST available)
- Coherence Check: structural only in naive mode (references resolve, examples and sections are consistent); no coherence category is scored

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
- **Stale Documentation:** 44, documented extras included
- **Scoring Warnings:**
  - Type Coverage leaves out each name the stale-scope guard restored or the extraction recorded with no kind, such as an extraction gap (the provenance map, when one is given, gives it no kind Type Coverage reads at its file): `session`
- **Borderline Calls:**
  - `add` (references/full-api-reference.md:38), inventory reader: a heading that writes `cognee.add(...)` is such a form (the mention rule covers running text and description cells only), recorded as a partial usage for its `...` member; the same reading gives the headings of cognify (88), search (149), memify (204), update (227), get_schema_inventory (384), get_memory_provenance_graph and visualize_memory_provenance (396), export (505), push (532), validate (551) and report (566); left open by: a heading or an export table's first cell that writes `name()` is a form, recorded as written; the other reading gives: no gap: read as mentions they give no entry, and an ellipsis claims nothing either way
  - `cognee-cli remember` (SKILL.md:318), inventory reader: the sentence at SKILL.md:316 (cognee-cli "lives outside this skill's scope") gives no entry, but the fenced quick reference below it writes command forms, which the names keep since they have no other form, so each of the seven lines (318-324) gives a command entry; left open by: A sentence saying the skill does not cover a name ("out of scope for this skill", "not covered here") does not document it and gives it no entry, whatever form it writes the name in; any other place that documents the name (a form, `methods`, `properties` or `fields` of it, a heading that opens with it, an export table's first cell or a fenced declaration of it, or a place `inventory-floor.json` gives it) still gives it one; the other reading gives: no gap: read as a program the skill does not document, the seven command entries drop, and no source declaration is compared with a command
  - `COGXDocument` (SKILL.md:203), inventory reader: the row states the COGX 0.2 header members once, "all optional", so each shared member is written with "(optional)" and the type note the row gives it, after the base fields; the same for COGXEpisode, COGXEntity, COGXFact, COGXMemory and COGXMemoryBlock; left open by: each name's entry carries that shared text in its `params` (...): the shared text first, the members the place states once without the words that introduce them, then `; `, then the name's own members as the skill writes them; the other reading gives: a Critical signature-mismatch for each of the six models if the header members are written bare: the list states optionality elsewhere (base-field defaults), so bare members would claim to be required against optional source fields
  - `update`, inventory reader: SKILL.md:137 says in words "[16 params](...), `data_id`, `data`, `dataset_id` required → `dict`": the named parameters are prose about the link's list, not a parameter list, so the place records only `return_type` `dict` (no `at`); cognify's row (SKILL.md:134, "27 params + **kwargs") is read the same way; left open by: a function or method carries `params` (`""` or `[]` when it takes none; ...) and `return_type` as the skill documents them, and leaves a key out when the skill documents nothing for it; the other reading gives: no gap: as a list of bare names `data_id, data, dataset_id` it matches the three leading required parameters of every other form
  - `set` (references/config.md:100), inventory reader: the fenced `cognee.config.set(key: str, value, persist: bool = False)` writes parameter types and a default, which no call writes (signature-comparison-rules.md), so it is a signature: `params`; the same for get (config.md:114) and get_all (config.md:115, with `-> dict`); left open by: A function's, a method's or a class's form the skill writes as a call expression of its own name (after `await`, `new` or an assignment, through a receiver or module path such as `coco.`, or as a statement in a fenced example; ...) ... is recorded whole in `usage_signature`; the other reading gives: no gap: read as a call through the receiver, it passes the same names, which the declaration takes
  - `SearchType` (references/core-workflow.md:327), inventory reader: the `| SearchType | Return shape |` table lists SearchType's members in its first column, so its rows are SearchType's `fields`, at the header row; left open by: A table with any other header (...) is none: its rows give an entry only where another sentence here gives one; the other reading gives: no gap: without it the table gives no entry, and the other two SearchType places list the same 22 members
  - `ImproveResult` (SKILL.md:159), inventory reader: a sentence or parenthetical that names a class and lists its members by name writes its fields or properties; this gives the entries of ImproveResult, RememberKwargs and ImproveKwargs (SKILL.md:156, 159), PipelineRunInfo and PipelineRunErrored (core-workflow.md:112), UpdateResult (core-workflow.md:424, full-api-reference.md:252), CodeGraphConfig (full-api-reference.md:78, 134), MemoryStatus (full-api-reference.md:270), DistillationResult (full-api-reference.md:443), PipelineContext (pipelines-and-datapoints.md:99) and Edge (pipelines-and-datapoints.md:413); left open by: A name the skill documents is one that a place writes a form, `methods`, `properties` or `fields` of; the other reading gives: no signature gap: read as mentions, these places give no entry and the names with no other place drop out of the inventory; fields and properties are compared only in a Deep-tier members check
  - `delete_session` (SKILL.md:147), inventory reader: the skill documents `cognee.session` as a `types.SimpleNamespace` object, not a module, so its five functions are `method` entries with owner `session` (signature-comparison-rules.md reads a SimpleNamespace keyword's function as the owner's member); left open by: A function the skill documents in a module is a `function` named bare, never a `method`, even when it is called through the module's name; the other reading gives: no gap expected: as bare functions the same declarations in cognee/api/v1/session/session.py are compared
  - `improve` (SKILL.md:104), inventory reader: a sentence that names the type a call or function returns records it as `return_type`: improve (SKILL.md:104, ImproveResult), export (SKILL.md:125, GraphSnapshot), start_ui (SKILL.md:238, Optional[subprocess.Popen]), with_config (pipelines-and-datapoints.md:101, Task), task (pipelines-and-datapoints.md:130, TaskSpec) and get_errored_run_info (full-api-reference.md:648, written as the skill words it, "PipelineRunErrored or None"); left open by: a return type the skill writes for it in `return_type`; the other reading gives: no gap in the cross-check (each agrees with the other forms); left out, no return would be compared at those places
  - `session` (references/full-api-reference.md:435), inventory reader: a heading that names a namespace class or object only after its first word, directly followed by a table or list of its methods' signatures, is a place that writes its methods, so datasets (full-api-reference.md:254), session (435) and agents (486) keep a class entry there; a fenced call example or running text that calls members is not a methods list, so no class entry for prune (full-api-reference.md:425), config (config.md:3, full-api-reference.md:277), LLMGateway or TaskSpec; left open by: A place that writes a name but no form of it, and no `methods`, `properties` or `fields` its entry would carry (...) gives it no entry when another place gives the name one; the other reading gives: no gap: `methods` items are not compared, and each method keeps its own entry either way
  - `forget` (SKILL.md:160), inventory reader: a parameter list the cell splits into several code spans around prose notes (`*, data_id=None, dataset=None` (name), `dataset_id=None, ...`) is one list, its spans joined and the notes dropped; the same for push (SKILL.md:171) and GraphSnapshot (SKILL.md:216); left open by: a cell under a Key params or Key parameters header (...) is a description cell, where a parameter list written for the row's name (`clear_saved: bool = False`) is still that name's form; the other reading gives: a Critical signature-mismatch if only the first span is the form: it states defaults, so it claims a complete list and leaves out parameters the other forms write
  - `COGXDocument` (cognee/modules/migration/cogx.py:230), signature judge: the `(optional)` written after each of the 16 COGX 0.2 header members in the comma-separated params (`origin: COGXOrigin (optional)`, `version (optional)`, ... `confidence: COGXConfidence (optional)`) is an optional marker, so each claims optional, as COGXRecordBase (cogx.py:184-207) declares it with a default or default_factory: no mismatch; left open by: Optionality is stated only by a default, a `?` (on the name, or as `?:`) or an optional marker: `optional` in a docstring-style list, a Required column, a Default cell that gives a value; the other reading gives: if that `(optional)` in a params list is not a docstring-style optional marker, each of the 16 header members has no mark in a list that states optionality (by its defaults), so each claims to be required against the source's optional field: an untagged mismatch (Critical) at cogx.py:230
  - `COGXEntity` (cognee/modules/migration/cogx.py:265), signature judge: the `(optional)` written after each of the 16 COGX 0.2 header members in the shared params text is an optional marker, so each claims optional, as COGXRecordBase (cogx.py:184-207) declares it with a default or default_factory: no mismatch; left open by: Optionality is stated only by a default, a `?` (on the name, or as `?:`) or an optional marker: `optional` in a docstring-style list, a Required column, a Default cell that gives a value; the other reading gives: if that `(optional)` in a params list is not a docstring-style optional marker, each of the 16 header members claims to be required against the source's optional field: an untagged mismatch (Critical) at cogx.py:265
  - `COGXEpisode` (cognee/modules/migration/cogx.py:254), signature judge: the `(optional)` written after each of the 16 COGX 0.2 header members in the shared params text is an optional marker, so each claims optional, as COGXRecordBase (cogx.py:184-207) declares it with a default or default_factory: no mismatch; left open by: Optionality is stated only by a default, a `?` (on the name, or as `?:`) or an optional marker: `optional` in a docstring-style list, a Required column, a Default cell that gives a value; the other reading gives: if that `(optional)` in a params list is not a docstring-style optional marker, each of the 16 header members claims to be required against the source's optional field: an untagged mismatch (Critical) at cogx.py:254
  - `COGXFact` (cognee/modules/migration/cogx.py:279), signature judge: the `(optional)` written after each of the 16 COGX 0.2 header members in the shared params text is an optional marker, so each claims optional, as COGXRecordBase (cogx.py:184-207) declares it with a default or default_factory: no mismatch; left open by: Optionality is stated only by a default, a `?` (on the name, or as `?:`) or an optional marker: `optional` in a docstring-style list, a Required column, a Default cell that gives a value; the other reading gives: if that `(optional)` in a params list is not a docstring-style optional marker, each of the 16 header members claims to be required against the source's optional field: an untagged mismatch (Critical) at cogx.py:279
  - `COGXMemory` (cognee/modules/migration/cogx.py:314), signature judge: the `(optional)` written after each of the 16 COGX 0.2 header members in the shared params text is an optional marker, so each claims optional, as COGXRecordBase (cogx.py:184-207) declares it with a default or default_factory: no mismatch; left open by: Optionality is stated only by a default, a `?` (on the name, or as `?:`) or an optional marker: `optional` in a docstring-style list, a Required column, a Default cell that gives a value; the other reading gives: if that `(optional)` in a params list is not a docstring-style optional marker, each of the 16 header members claims to be required against the source's optional field: an untagged mismatch (Critical) at cogx.py:314
  - `COGXMemoryBlock` (cognee/modules/migration/cogx.py:325), signature judge: the `(optional)` written after each of the 16 COGX 0.2 header members in the shared params text is an optional marker, so each claims optional, as COGXRecordBase (cogx.py:184-207) declares it with a default or default_factory: no mismatch; left open by: Optionality is stated only by a default, a `?` (on the name, or as `?:`) or an optional marker: `optional` in a docstring-style list, a Required column, a Default cell that gives a value; the other reading gives: if that `(optional)` in a params list is not a docstring-style optional marker, each of the 16 header members claims to be required against the source's optional field: an untagged mismatch (Critical) at cogx.py:325
  - `run_pipeline` (cognee/pipelines/__init__.py:1), signature judge: cognee.pipelines lists run_pipeline in __all__ and returns it from a module-level __getattr__ (PEP 562) that imports cognee.modules.pipelines.operations.run_pipeline lazily; that binds no run_pipeline at module level by a definition or an import, so the module does not export the name as the rule reads an export: a doc_errors item for `from cognee.pipelines import task, run_pipeline`; left open by: An import's module must export the name (Python: bind it at module level, by a definition or an import; TS/JS: export it, by a declaration, an export list or a re-export), resolved in the source tree; a module the tree does not hold is left uncompared; the other reading gives: Reading the lazy __getattr__ (the import works at runtime) as the module exporting the name gives no doc_error and no Info observation
  - `task` (cognee/pipelines/__init__.py:1), signature judge: cognee.pipelines lists task in __all__ and returns it from a module-level __getattr__ (PEP 562) that imports cognee.modules.pipelines.tasks.task lazily; that binds no task at module level by a definition or an import, so the module does not export the name as the rule reads an export: doc_errors items for `from cognee.pipelines import task` and `from cognee.pipelines import task, run_pipeline`; left open by: An import's module must export the name (Python: bind it at module level, by a definition or an import; TS/JS: export it, by a declaration, an export list or a re-export), resolved in the source tree; a module the tree does not hold is left uncompared; the other reading gives: Reading the lazy __getattr__ (the import works at runtime) as the module exporting the name gives no doc_error and no Info observation for either import
  - `Task` (cognee/modules/pipelines/tasks/task.py:298), signature judge: accepts_ctx, which Task declares only by assigning self.accepts_ctx in its __init__ (lines 298 and 300), with no class-level annotation, is a member the class declares, so the properties item at references/full-api-reference.md:619 matches: no doc_error; left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes, read as Annotations reads a parameter's type and by Equivalent spellings, when it writes one; the other reading gives: Reading only class-body declarations as declared members gives an Info doc_errors item for accepts_ctx at references/full-api-reference.md:619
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

**Exports Cross-Checked:** 160
**Mismatches Found:** 0

## External Validation

### SKF Skill Check
- **Validated:** yes
- **Quality Score:** 90/100
- **Errors:** 0
- **Warnings:** 1
- **Diagnostics:** body.max_tokens (warn) at SKILL.md:1: body token estimate 7765 exceeds max 5000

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

**Total Gaps:** 49
**Blocking (Critical + High):** 0
**Non-blocking (Medium + Low + Info):** 49

### Remediation Summary

| Severity | Count | Estimated Effort |
|----------|-------|------------------|
| Critical | 0 | None |
| High | 0 | None |
| Medium | 2 | stale-documentation (1): check each name against the source and the brief's scope, then update or remove its documentation or fix the scope (Update Skill does not repair it); discovery (1): add to the description the trigger phrases each remediation names, or run the skipped discovery test as its remediation says |
| Low | 1 | external-validator (1): apply each SKF Skill Check diagnostic or Tessl Review suggestion to SKILL.md as its remediation says, or make SKF Skill Check run again when it did not run |
| Info | 46 | observation (46): apply each only when you agree, as its remediation says, since it is advisory (a documented extra needs no change) |
| **Total** | **49** | |

### GAP-038: Stale documentation: run_migrations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** SKILL.md:148
**Export:** run_migrations

**Issue:** `SKILL.md:148` documents `run_migrations`, which the entry point `cognee/__init__.py` exports and `cognee/run_migrations.py:18` defines, a file `forge-data/oms-cognee/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `run_migrations` belongs on the surface: `forge-data/oms-cognee/skill-brief.yaml` scopes out `cognee/run_migrations.py:18`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `cognee/run_migrations.py` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `cognee/run_migrations.py` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `run_migrations` at SKILL.md:148.

### GAP-049: discovery: 1/3 realistic prompts misrouted

**Severity:** Medium
**Category:** Discovery (discovery)
**Source:** SKILL.md:3

**Issue:** Prompt 'can you help me make my support bot keep track of what each customer told it before, so it can bring that back up next time they chat?' reached no skill (selected_skill null, reasoning: the catalog description does not clearly establish oms-cognee for per-customer chat-session recall). The other two prompts (a knowledge graph from PDFs and notes; transcripts an assistant looks up later) reached oms-cognee.

**Remediation:** Add conversational-memory trigger phrases to the description in SKILL.md:3 (through the brief's description, forge-data/oms-cognee/skill-brief.yaml): for example "give a chatbot or support bot persistent per-user or per-customer memory across conversations" and "store and retrieve what a user said in earlier chat sessions", next to the existing "ingesting text/files/URLs into memory" trigger.

### GAP-048: SKF Skill Check: body.max_tokens

**Severity:** Low
**Category:** External (external-validator)
**Source:** SKILL.md:1

**Issue:** body token estimate 7765 exceeds max 5000

**Remediation:** Reduce body to ~5000 tokens or fewer. Token count is a whitespace-split approximation.

### GAP-001: Not checked by script: run_pipeline

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/pipelines-and-datapoints.md:240
**Export:** run_pipeline

**Issue:** the skill documents `run_pipeline` at `references/pipelines-and-datapoints.md:240` otherwise than the source: cognee.pipelines does not bind run_pipeline at module level by a definition or an import: it only names it in __all__ and _LEGACY_IMPORTS and resolves it lazily through a module-level __getattr__ (line 31) from cognee.modules.pipelines.operations.run_pipeline (the BoundTask runner), so `from cognee.pipelines import task, run_pipeline` imports a name the module does not bind as the rule reads an export (the import still works at runtime). (`cognee/pipelines/__init__.py:1`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-002: Not checked by script: task

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/pipelines-and-datapoints.md:120
**Export:** task

**Issue:** the skill documents `task` at `references/pipelines-and-datapoints.md:120` otherwise than the source: cognee.pipelines does not bind task at module level by a definition or an import: it only names it in __all__ and _LEGACY_IMPORTS and resolves it lazily through a module-level __getattr__ (line 31) from cognee.modules.pipelines.tasks.task, so `from cognee.pipelines import task` imports a name the module does not bind as the rule reads an export (the import still works at runtime). (`cognee/pipelines/__init__.py:1`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-003: Not checked by script: task

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/pipelines-and-datapoints.md:240
**Export:** task

**Issue:** the skill documents `task` at `references/pipelines-and-datapoints.md:240` otherwise than the source: cognee.pipelines does not bind task at module level by a definition or an import: it only names it in __all__ and _LEGACY_IMPORTS and resolves it lazily through a module-level __getattr__ (line 31) from cognee.modules.pipelines.tasks.task, so `from cognee.pipelines import task, run_pipeline` imports a name the module does not bind as the rule reads an export (the import still works at runtime). (`cognee/pipelines/__init__.py:1`)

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

**Issue:** `references/full-api-reference.md:606` documents `CogneeApiError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeApiError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:10` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-006: Documented extra: CogneeConfigurationError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:99
**Export:** CogneeConfigurationError

**Issue:** `references/full-api-reference.md:613` documents `CogneeConfigurationError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeConfigurationError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:99` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-007: Documented extra: CogneeSystemError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:69
**Export:** CogneeSystemError

**Issue:** `references/full-api-reference.md:611` documents `CogneeSystemError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeSystemError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:69` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-008: Documented extra: CogneeTransientError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:114
**Export:** CogneeTransientError

**Issue:** `references/full-api-reference.md:614` documents `CogneeTransientError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CogneeTransientError` is a documented extra, a name the source still declares at `cognee/exceptions/exceptions.py:114` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-009: Documented extra: CogneeValidationError

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/exceptions/exceptions.py:84
**Export:** CogneeValidationError

**Issue:** `references/core-workflow.md:307` documents `CogneeValidationError`, which the enumerated source API surface lacks and the source still declares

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

**Issue:** `references/full-api-reference.md:325` documents `Edge`, which the enumerated source API surface lacks and the source still declares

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

**Issue:** `SKILL.md:159` documents `ImproveResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ImproveResult` is a documented extra, a name the source still declares at `cognee/modules/improve/result.py:225` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-015: Documented extra: MemoryStatus

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/cognify/memory_status.py:79
**Export:** MemoryStatus

**Issue:** `references/full-api-reference.md:270` documents `MemoryStatus`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MemoryStatus` is a documented extra, a name the source still declares at `cognee/modules/cognify/memory_status.py:79` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-016: Documented extra: PipelineContext

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineContext.py:6
**Export:** PipelineContext

**Issue:** `references/pipelines-and-datapoints.md:99` documents `PipelineContext`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineContext` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineContext.py:6` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-017: Documented extra: PipelineRunCompleted

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:84
**Export:** PipelineRunCompleted

**Issue:** `references/full-api-reference.md:645` documents `PipelineRunCompleted`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunCompleted` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:84` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-018: Documented extra: PipelineRunErrored

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:97
**Export:** PipelineRunErrored

**Issue:** `references/core-workflow.md:112` documents `PipelineRunErrored`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunErrored` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:97` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-019: Documented extra: PipelineRunInfo

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:35
**Export:** PipelineRunInfo

**Issue:** `references/core-workflow.md:112` documents `PipelineRunInfo`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunInfo` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:35` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-020: Documented extra: PipelineRunStarted

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/modules/pipelines/models/PipelineRunInfo.py:76
**Export:** PipelineRunStarted

**Issue:** `references/full-api-reference.md:644` documents `PipelineRunStarted`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PipelineRunStarted` is a documented extra, a name the source still declares at `cognee/modules/pipelines/models/PipelineRunInfo.py:76` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-021: Documented extra: RememberKwargs

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/remember/remember.py:118
**Export:** RememberKwargs

**Issue:** `SKILL.md:156` documents `RememberKwargs`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RememberKwargs` is a documented extra, a name the source still declares at `cognee/api/v1/remember/remember.py:118` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-022: Documented extra: UpdateResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/api/v1/update/result.py:37
**Export:** UpdateResult

**Issue:** `references/core-workflow.md:424` documents `UpdateResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `UpdateResult` is a documented extra, a name the source still declares at `cognee/api/v1/update/result.py:37` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-023: Documented extra: __version__

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/__init__.py:22
**Export:** __version__

**Issue:** `SKILL.md:149` documents `__version__`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `__version__` is a documented extra, a name the source still declares at `cognee/__init__.py:22` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-024: Documented extra: add_data_points

**Severity:** Info
**Category:** Structural (observation)
**Source:** cognee/tasks/storage/add_data_points.py:91
**Export:** add_data_points

**Issue:** `references/pipelines-and-datapoints.md:439` documents `add_data_points`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `add_data_points` is a documented extra, a name the source still declares at `cognee/tasks/storage/add_data_points.py:91` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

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

**Discovery Test:** WARN (2/3)

| # | Prompt | Selected Skill | Result |
|---|--------|----------------|--------|
| 1 | can you help me make my support bot keep track of what each customer told it before, so it can bring that back up next time they chat? | none (null) | FAIL |
| 2 | I've got a folder of PDFs and markdown notes, I want to build a knowledge graph out of them and ask questions against it from my assistant | oms-cognee | PASS |
| 3 | run the memory thing on these meeting transcripts so my assistant can look stuff up from them later | oms-cognee | PASS |

The three prompts were synthesized from the skill's capability summary (its description and examples hold no conversational prompt that names no export or library). No description optimization hints: SKF Skill Check reported no description rule and Tessl Review did not run.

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
