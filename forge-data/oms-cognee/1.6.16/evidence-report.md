# Evidence Report: oms-cognee

## Update Operation — 2026-04-12

**Trigger:** audit-skill chain (from `drift-report-20260412-191200.md`, CRITICAL score)
**Forge Tier:** Deep
**Mode:** normal
**Source version:** v0.5.8 → **v1.0.0** (commit `b51dcce1` → `3c048aa4`)

### Changes Detected
- Files modified: 6 (`__init__.py`, `add.py`, `search.py`, `SearchType.py`, `delete/`, `run_migrations.py`)
- Files added: 9 (V2 API: `remember.py`, `recall.py`, `improve.py`, `forget.py`, `serve.py`, `disconnect.py`; `agent_memory/decorator.py`; `pipelines/types.py`; `pipelines/__init__.py`)
- Files deleted: 1 (`cognee/pipelines.py` — relocated)
- Exports affected: 16 (11 added, 2 removed, 3 modified signatures, 2 relocated)

### Merge Results
- Exports updated: 3 (`add`, `search`, `SearchType`)
- Exports added: 11 (`Drop`, `run_startup_migrations`, `remember`, `RememberResult`, `recall`, `improve`, `forget`, `serve`, `disconnect`, `visualize`, `agent_memory`)
- Exports removed: 2 (`low_level`, `run_migrations`)
- Exports relocated: 2 (`delete`, `pipelines`)
- [MANUAL] sections preserved: 2 (`quick-start-notes`, `additional-notes`) — byte-identical
- Conflicts resolved: 0 (clean merge)

### Validation Summary
- Spec compliance: PASS (quality score: 100/100)
- [MANUAL] integrity: PASS (2 sections verified byte-identical)
- Confidence tiers: PASS (34 exports all T1)
- Provenance: PASS (all exports have file:line citations)

### Description Guard
- Restored: false
- Triggering tool: —
- Original description preserved: true
- Notes: description was shortened in-workflow to meet 1024-char spec limit before any external tool touched the file

### Context Snippet
- Regenerated: true
- Triggers fired: headline-exports, version, gotchas
- Notes: Major version bump v0.5.8 → v1.0.0 with 11 new exports (V2 API, Drop, agent_memory); gotchas section added entries for low_level removal and run_migrations replacement.

## Update Operation — 2026-04-13

**Trigger:** from-test-report (`forge-data/oms-cognee/1.0.0/test-report-oms-cognee.md`, PASS 98.7% with 1 High gap)
**Forge Tier:** Deep
**Mode:** gap-driven
**Source version:** v1.0.0 (unchanged — commit `3c048aa4`)
**Workspace drift check:** ok (HEAD `3c048aa4` matches pinned)

### Changes Detected
- Files modified: 0 (source unchanged)
- Files added: 0
- Files deleted: 0
- Exports affected: 1 (GAP-001: `search` signature drift in references file)

### Merge Results
- Exports updated: 1 (`search` — references/full-api-reference.md signature block)
- Exports added: 0
- Exports removed: 0
- [MANUAL] sections preserved: 2 (`quick-start-notes`, `additional-notes`) — untouched (SKILL.md not modified)
- Conflicts resolved: 0 (clean merge)
- Gaps addressed: GAP-001 (High — appended `neighborhood_depth`, `neighborhood_seed_top_k` + validation caveat)
- Gaps deferred: GAP-002, GAP-003, GAP-004, GAP-005 (all Info, marked optional/not-recommended by the test report)

### Validation Summary
- Spec compliance: PASS (deferred to post-write; see §7)
- [MANUAL] integrity: PASS (2 sections verified, byte-identical — SKILL.md untouched)
- Confidence tiers: PASS (`search` T1, AST-verified, Deep tier consistent)
- Provenance: PASS (`search` citation spot-check verified at `cognee/api/v1/search/search.py:27`)

### Description Guard
- Restored: false
- Triggering tool: —
- Original description preserved: true
- Notes: gap-driven run did not touch SKILL.md frontmatter — only references/full-api-reference.md modified

### Context Snippet
- Regenerated: false
- Triggers fired: —
- Notes: Gap-driven repair in references/ file — headline exports, version, and gotchas unchanged; snippet remains valid against prior surface

## Update Operation — 2026-04-13T01:56Z

**Trigger:** test-report (forge-data/oms-cognee/1.0.0/test-report-oms-cognee.md, PASS 97.98%)
**Forge Tier:** Deep
**Mode:** gap-driven
**Workspace drift check:** ok (HEAD 3c048aa4 matches pinned 3c048aa4)

### Changes Detected
- Files modified: 3 (SKILL.md, references/full-api-reference.md, references/core-workflow.md)
- Files added: 0
- Files deleted: 0
- Exports affected: 2 (`search`, `add`)
- Gaps addressed: GAP-001 (Low — search() line drift L26→L27), GAP-002 (Low — add() line drift L21→L22 + missing `run_in_background` param in full-api-reference.md)
- Gaps deferred: GAP-003 (Info — section classification, optional), GAP-004 (Info — discovery testing, advisory)

### Spot-check Verification (live source at pinned commit 3c048aa4)
- `async def search(` at `cognee/api/v1/search/search.py:27` → verified
- `async def add(` at `cognee/api/v1/add/add.py:22` → verified
- `run_in_background: bool = False` at `cognee/api/v1/add/add.py:42` → verified (confirmed present in live signature between `importance_weight` and `**kwargs`)

### Merge Results
- Exports updated: 2 (provenance-line fixes + 1 missing-param backfill in ref file)
- Exports added: 0
- Exports removed: 0
- [MANUAL] sections preserved: 2 (quick-start-notes @ SKILL.md:85, additional-notes @ SKILL.md:246 — byte-identical)
- Conflicts resolved: 0

### Edits Applied
- `SKILL.md:81` — `search/search.py:L26` → `L27`
- `SKILL.md:129` — `search/search.py:L26` → `L27`
- `references/full-api-reference.md:30-44` — inserted `run_in_background: bool = False,` between `importance_weight` and `**kwargs` in `add()` signature block
- `references/full-api-reference.md:51` — `add/add.py:L21` → `L22`
- `references/core-workflow.md:43` — `add/add.py:L21` → `L22`

### Validation Summary
- Spec compliance: PASS (structural; post-write skill-check deferred to test re-run)
- [MANUAL] integrity: PASS (2/2 blocks byte-identical)
- Confidence tiers: PASS (2/2 exports T1 AST-verified)
- Provenance: PASS (0 stale L26/L21 references remain across SKILL.md + references/)

### Description Guard
- Restored: false
- Triggering tool: —
- Original description preserved: true
- Notes: —

### Context Snippet
- Regenerated: false
- Triggers fired: —
- Notes: Gap-driven line-drift repair — headline exports, version, and gotchas unchanged; snippet remains valid against prior surface

## Update Operation — 2026-10-07

**Trigger:** manual (`@Ferris US oms-cognee --target-ref v1.6.2`), following audit-skill drift report `drift-report-20261007-000457.md` (CRITICAL, 163 findings)
**Forge Tier:** Deep
**Mode:** normal
**Source commit:** 3c048aa4 → ba3631f2 (2298 added, 1155 modified, 340 deleted files); re-pinned from `v1.0.0` to `v1.6.2`

### Changes Detected
- Files modified: 26
- Files added: 171
- Files deleted: 0
- Exports affected: 69 (23 modified, 38 new, 2 deleted, 6 moved, 0 renamed)

### Merge Results
- Exports updated: 23
- Exports added: 38 in modified files (37 internal helpers left untracked by the public-surface provenance policy, `run_migrations` tracked), plus 22 new top-level public names from added files
- Exports removed: 2 (`run_startup_migrations`; the `session` module entry, re-homed as the `cognee/api/v1/session/__init__.py` SimpleNamespace)
- [MANUAL] sections preserved: 2 (quick-start-notes, additional-notes — byte-identical)
- Conflicts resolved: 0
- Audit remediation rows applied: 199 row-file applications (SKILL.md 72, full-api-reference.md 71, core-workflow.md 40, pipelines-and-datapoints.md 11, config.md 5); metadata.json and context-snippet.md rows applied in §2 and §5
- Independent review: 44 corrections across the five files; cross-file consistency sweep fixed 10 SKILL.md-vs-reference contradictions
- Provenance policy: public surface only (56 entries) by user decision; `apply` run literally would have written 437 entries

### Scope and Targeted Re-Extraction
- Authoritative files: {"candidates": 2, "promoted": 0, "skipped": 0, "deferred": 0, "pre_decided": 2, "already_tracked": 0, "decisions": [{"path": "AGENTS.md", "action": "in-scope", "heuristic": "agents.md", "reason": "brief scope.include already matches; scheduled for file_entries write"}, {"path": "CLAUDE.md", "action": "in-scope", "heuristic": "claude.md", "reason": "brief scope.include already matches; scheduled for file_entries write"}]}
- Scope reconciliation before detection: {"drift_report": "forge-data/oms-cognee/1.0.0/drift-report-20261007-000457.md", "candidates": 11, "promoted": 8, "skipped": 3, "deferred": 0, "pre_decided": 0, "decisions": [{"path": "cognee/api/v1/agents/agents.py", "action": "promoted", "evidence": "exports `agents` through `cognee/__init__.py`"}, {"path": "cognee/api/v1/push/push.py", "action": "promoted", "evidence": "exports `PushResult` through `cognee/__init__.py`"}, {"path": "cognee/api/v1/validate/validate.py", "action": "promoted", "evidence": "exports `ValidationIssue`, `ValidationReport`, `ValidationStatus` through `cognee/__init__.py`"}, {"path": "cognee/api/v1/visualize/memory_provenance.py", "action": "promoted", "evidence": "exports `get_memory_provenance_graph`, `visualize_memory_provenance` through `cognee/__init__.py`"}, {"path": "cognee/memory/entries.py", "action": "promoted", "evidence": "exports `FeedbackEntry`, `MemoryEntry`, `QAEntry`, `TraceEntry` through `cognee/__init__.py`"}, {"path": "cognee/modules/migration/export.py", "action": "promoted", "evidence": "exports `ExportResult` through `cognee/__init__.py`"}, {"path": "cognee/modules/session_lifecycle/models.py", "action": "promoted", "evidence": "exports `SessionModelUsage`, `SessionRecord` through `cognee/__init__.py`"}, {"path": "cognee/version.py", "action": "promoted", "evidence": "exports `get_cognee_version` through `cognee/__init__.py`"}, {"path": "cognee/infrastructure/background_tasks.py", "action": "skipped", "evidence": "exports `wait_for_background_tasks` through `cognee/__init__.py`"}, {"path": "cognee/shared/env_file.py", "action": "skipped", "evidence": "exports `describe_resolution`, `load_env_file` through `cognee/__init__.py`"}, {"path": "cognee/shared/logging_utils.py", "action": "skipped", "evidence": "exports `setup_logging` through `cognee/__init__.py`"}]}
- Scope reconciliation after detection: none (deletion ratio 0.057 = 2/35, below the 0.50 trigger)
- Targeted re-extraction: none

### Validation Summary
- Spec compliance: PASS (quality score 100/100: frontmatter 30, description 30, body 20, links 10, file 10; 0 errors, 0 warnings, nothing to --fix)
- [MANUAL] integrity: PASS (2/2 blocks byte-identical; staged and published checks both ok)
- Confidence tiers: WARN (relabeled to T1-low by the Relabel Rule: start_visualization_server, visualization_server, Drop, disconnect, visualize, enable_tracing, disable_tracing, get_all_traces, clear_traces, __version__)
- Provenance: PASS (56/56 entries, 0 missing/orphaned/stale, 42 node kinds checked; fixed 2 citation prefixes for enable_tracing [AST:]→[SRC:] after its Relabel Rule downgrade; 3 module/alias entries have no definition line to check)
- Diff: 0 new, 0 fixed issues (skill-check diff 1.0.0 vs 1.6.2)
- Security: SKIP (SNYK_TOKEN not configured)

### Description Guard
- Restored: false
- Triggering tool: —
- Original description preserved: true
- Notes: —

### Context Snippet
- Regenerated: true
- Triggers fired: headline-exports, version, gotchas
- Notes: Version bumped 1.0.0 → 1.6.2; run_startup_migrations replaced by run_migrations and the v1.6 public API (agents, push, export, report, validate, tools, memory entries) added to the api lines; SearchType default and the low_level/run_migrations/serve gotchas rewritten (wait_for_background_tasks left out: out of scope by user decision)


- Active symlink: active_symlink_update: flipped (1.0.0 -> 1.6.2); verify: ok (1.6.2)
- Workspace clone: source_tree_advance: advanced 3c048aa -> ba3631f

## Update Operation — 2026-11-02

**Trigger:** gap-driven repair from test report `test-report-oms-cognee-20261102T190545Z-5d320e4a.md` (FAIL, hard gate on 1 Critical), headless (`--from-test-report --headless`), SKF 4.0.0
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** ba3631f2 (read as it stands; workspace_drift_check: ok, full match)

### Changes Detected
- Files modified: 0 (gap-driven: no source drift detection)
- Files added: 0
- Files deleted: 0
- Exports affected: 34 gaps translated of 77 (1 Critical MODIFIED_EXPORT, 29 Medium NEW_EXPORT, 3 Medium MODIFIED_EXPORT stale-documentation, 1 Medium metadata update); 43 not routed (GAP-075 brief-scope-stale, GAP-077 multi-denominator, 41 Info observations)

### Merge Results
- Exports updated: 4 (`recall` signature completed to all 29 source params, GAP-001; `run_migrations` row notes the shim's missing return annotation, GAP-066; `start_visualization_server`, GAP-068, and `DataPoint`, GAP-037, verified against the pinned source and left unchanged)
- Exports added: 29 (28 `cognee.migration` names in a new Key API Summary table plus a migration workflow, GAP-002..GAP-026 and GAP-028..GAP-030; `cognee.logger`, GAP-027), each cited `[SRC:file:Lline]` at the line the spot-check pinned
- Exports removed: 0
- [MANUAL] sections preserved: 2 (quick-start-notes, additional-notes — byte-identical)
- Conflicts resolved: 0
- references/full-api-reference.md: the out-of-scope list no longer names `logger` and the `migration` module
- Metadata patch (GAP-076, recount the diverging export counts): left to the automatic recount, which owns `stats` and `exports[]`; exports[] 56 → 86, exports_public_api 64 → 102
- Provenance: 30 entries added by `apply` (29 `source-read` T1-low entries at the pinned lines; `DataPoint` with no source line, as `apply` writes an unknown Medium MODIFIED_EXPORT the map does not hold)

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Validation Summary
- Spec compliance: WARN (quality score 90/100: frontmatter 30, description 30, body 10, links 10, file 10; 0 errors, 1 warning: body.max_tokens, body token estimate 5646 exceeds max 5000; nothing to --fix; no split: §7 splits only on body.max_lines)
- [MANUAL] integrity: PASS (2/2 blocks byte-identical; staged and in-place checks both ok)
- Confidence tiers: PASS (no label violation; t1 42, t1_low 44)
- Provenance: PASS (86/86 entries, 0 missing/orphaned/stale, 0 citation-prefix findings, 42 node kinds checked; 85 lines checked, 3 module/alias line checks skipped; `DataPoint` has no source line: unverified, a Medium stale-documentation gap the map did not hold)
- Diff: SKIP (gap-driven: no previous version folder)
- Security: SKIP (SNYK_TOKEN not configured)

### Description Guard
- Restored: false
- Triggering tool: —
- Original description preserved: true
- Notes: —

### Context Snippet
- Regenerated: true
- Triggers fired: headline-exports
- Notes: The cognee.migration sources (Mem0Source/ZepSource/LettaSource/COGXArchiveSource → remember()) joined the api-v2 line; version and gotchas unchanged.

- Active symlink: active_symlink_update: ok (1.6.2); verify: ok (1.6.2)
- Workspace clone: not moved (gap-driven: the repair read the pinned commit ba3631f, which the clone already holds)

## Update Operation: 2026-12-16

**Trigger:** manual (interactive, `--target-ref v1.6.14`, SKF 14.0.2)
**Forge Tier:** Deep
**Mode:** normal
**Source commit:** ba3631f2 → 4fb106d3 (1968 added, 1447 modified, 174 deleted files)

### Changes Detected
- Files modified: 29
- Files added: 121
- Files deleted: 0
- Exports affected: 119 (18 modified, 74 new, 27 moved, 0 deleted, 0 renamed); 2 tracked documents changed (AGENTS.md, CLAUDE.md)

### Merge Results
- Exports updated: 18
- Exports added: 24
- Exports removed: 0
- [MANUAL] sections preserved: 2
- Conflicts resolved: 0
- Gotchas restated: 0

### Scope and Targeted Re-Extraction
- Authoritative files: {"candidates": 2, "promoted": 0, "skipped": 0, "deferred": 0, "pre_decided": 0, "already_tracked": 2, "decisions": []}
- Scope reconciliation before detection: {"drift_report": "/home/armel/Projects/OSS/oms-wt-w6/forge-data/oms-cognee/1.6.2/drift-report-20261216-180751.md", "candidates": 12, "promoted": 2, "skipped": 7, "deferred": 0, "pre_decided": 3, "decisions": [{"path": "cognee/api/v1/memify/memify.py", "action": "skipped", "evidence": "exports `memify` through `cognee/__init__.py`"}, {"path": "cognee/infrastructure/session/session_node_set.py", "action": "skipped", "evidence": "exports `SessionNodeSetConflictError` through `cognee/__init__.py`"}, {"path": "cognee/modules/conflicts/methods.py", "action": "promoted", "evidence": "exports `list_conflicts`, `resolve_conflict` through `cognee/__init__.py`"}, {"path": "cognee/modules/conflicts/models.py", "action": "promoted", "evidence": "exports `ConflictDetail`, `ConflictFact` through `cognee/__init__.py`"}, {"path": "cognee/modules/pipelines/operations/pipeline.py", "action": "skipped", "evidence": "exports `run_pipeline` through `cognee/__init__.py`"}, {"path": "cognee/modules/pipelines/operations/run_parallel.py", "action": "skipped", "evidence": "exports `run_tasks_parallel` through `cognee/__init__.py`"}, {"path": "cognee/modules/pipelines/operations/run_tasks.py", "action": "skipped", "evidence": "exports `run_tasks` through `cognee/__init__.py`"}, {"path": "cognee/modules/pipelines/tasks/task.py", "action": "skipped", "evidence": "exports `Task` through `cognee/__init__.py`"}, {"path": "cognee/shared/utils.py", "action": "skipped", "evidence": "exports `start_visualization_server` through `cognee/__init__.py`"}]}
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Repairs Applied
- Structural fixes: none
- Metadata patches: none
- Metadata patch outcomes: none
- Reclassified exports: none

### Validation Summary
- Spec compliance: WARN (quality score 90/100: frontmatter 30, description 30, body 10, links 10, file 10; 0 errors, 1 warning: body.max_tokens, body token estimate 7406 exceeds max 5000; --fix changed nothing; body.max_tokens: no Tier 2 section without a [MANUAL] block left to move)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: PASS (110/110 entries, 109 exports; 0 missing/orphaned/stale; fix applied 15 citation prefixes [SRC:] → [AST:] in SKILL.md and references/full-api-reference.md for entries now extracted by ast-grep; 0 node-kind findings, 78 node kinds checked; 3 module/alias line checks skipped)
- Diff: 1 new, 1 fixed issues (the same rule both sides: body.max_tokens 5736 in 1.6.2 → 7406 in 1.6.14)
- Security: PASS (the built-in checks found nothing in 7 files)

### Description Guard
- Restored: false
- Triggering tool: —
- Original description preserved: —
- Notes: —

### Context Snippet
- Regenerated: true
- Triggers fired: headline-exports, version, gotchas
- Notes: Version 1.6.2 → 1.6.14; memify left the api line (SKILL.md marks it deprecated) and update() took the free slot; the gotchas line keeps the low_level and cognee.delete pitfalls and adds the memify deprecation, dropping the run_startup_migrations pitfall for want of a slot.

- Active symlink: active_symlink_update: flipped (1.6.2 -> 1.6.14); verify: ok (1.6.14)
- Workspace clone: not moved (verify-publish.md §9 skipped by user instruction: the shared clone stays at ba3631f2; test-skill stops with workspace-drift until it holds 4fb106d3)

## Update Operation: 2026-12-16

**Trigger:** test report 20261216T164543Z-98c427aa (interactive, `--from-test-report`, SKF 14.0.2)
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** 4fb106d3 (read as it stands)

### Changes Detected
- Files modified: 0
- Files added: 0
- Files deleted: 0
- Exports affected: 0 (gap-driven: 1 of the test report's 50 gaps translated, GAP-049 as a STRUCTURAL_FIX; 49 not routed)

### Merge Results
- Exports updated: 0
- Exports added: 0
- Exports removed: 0
- [MANUAL] sections preserved: 2
- Conflicts resolved: 0
- Gotchas restated: 0

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Repairs Applied
- Structural fixes: {"gap_id": "GAP-049", "summary": "Both forms agree with the declaration at cognee/modules/pipelines/operations/run_parallel.py:8: references/full-api-reference.md:309 writes its declared return annotation `Callable[[Any], Generator[Any, Any, Any]]`, and references/pipelines-and-datapoints.md:303 writes `-> Task`, the value the body returns at cognee/modules/pipelines/operations/run_parallel.py:45 (a return annotation the body contradicts, which the signature rules read as agreeing). Only the return type differs. Edit references/pipelines-and-datapoints.md:303 so its form writes the return that references/full-api-reference.md:309 writes, keeping the note that the body returns a `Task`, so the two references give one return type for `run_tasks_parallel`.", "file": "references/pipelines-and-datapoints.md", "line": 303}
- Metadata patches: none
- Metadata patch outcomes: none
- Reclassified exports: none

### Validation Summary
- Spec compliance: WARN (quality score 90/100: frontmatter 30, description 30, body 10, links 10, file 10; 0 errors, 1 warning: body.max_tokens, body token estimate 7406 exceeds max 5000; --fix changed nothing; body.max_tokens: no Tier 2 section without a [MANUAL] block left to move)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: PASS (110/110 entries, 109 exports; 0 missing/orphaned/stale; 0 citation findings (1374 citations scanned, 200 matched); fix and relabel changed nothing; 78 node kinds checked; 3 module/alias line checks skipped)
- Diff: SKIP (gap-driven: no previous version folder)
- Security: PASS (the built-in checks found nothing in 7 files)

### Description Guard
- Restored: false
- Triggering tool: —
- Original description preserved: —
- Notes: —

### Context Snippet
- Regenerated: false
- Triggers fired: —
- Notes: No trigger fired: the repair edited only references/pipelines-and-datapoints.md, so the api names, the version, the gotchas line (gotchas resolve returned the prior line, with no already-carried drop) and the quick-start and key-types anchors are unchanged.

- Active symlink: active_symlink_update: ok (1.6.14); verify: ok (1.6.14)
- Workspace clone: not moved (gap-driven: the repair read the pinned commit 4fb106d, which the clone already holds)

## Update Operation: 2026-12-16

**Trigger:** test report 20261216T173613Z-6eaf8ab6 (interactive, `--from-test-report`, SKF 14.0.2)
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** 4fb106d3 (read as it stands)

### Changes Detected
- Files modified: 0
- Files added: 0
- Files deleted: 0
- Exports affected: 2 (gap-driven: 4 of the test report's 54 gaps translated, GAP-001 (recall) and GAP-002 (search) as MODIFIED_EXPORT, GAP-052 (search) and GAP-053 (recall) as STRUCTURAL_FIX; 50 not routed)

### Merge Results
- Exports updated: 2 (recall and search, re-documented from their T1 records at the pinned commit; every signature the skill documents for them already equals those records, so no text changed)
- Exports added: 0
- Exports removed: 0
- [MANUAL] sections preserved: 2
- Conflicts resolved: 0
- Gotchas restated: 0

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: {"resolved_count": 0, "files_scanned": 0, "signature_files_scanned": 2, "exports_matched": 0, "tier": "Deep"}

### Repairs Applied
- Structural fixes: {"gap_id": "GAP-052", "summary": "Edit references/core-workflow.md:64: its call `search(node_name=...)` passes no `query_text`, which the declaration at cognee/api/v1/search/search.py:45 requires (no default). Take the form of SKILL.md:135, `search(query_text, query_type=SearchType.HYBRID_COMPLETION, ...) -> list[SearchResult]`, which agrees with cognee/api/v1/search/search.py:45: write the call with its required first argument, e.g. `search(query_text, node_name=[...])`.", "file": "references/core-workflow.md", "line": 64}
- Structural fixes: {"gap_id": "GAP-053", "summary": "Edit references/core-workflow.md:64: its call `recall(node_name=...)` passes no `query_text`, which the declaration at cognee/api/v1/recall/recall.py:620 requires (no default). Take the form of SKILL.md:158, `recall(query_text: str, query_type: SearchType | None = None, *, ...) -> list[RecallResponse]`, which agrees with cognee/api/v1/recall/recall.py:620: write the call with its required first argument, e.g. `recall(query_text, node_name=[...])`.", "file": "references/core-workflow.md", "line": 64}
- Metadata patches: none
- Metadata patch outcomes: none
- Reclassified exports: none

### Validation Summary
- Spec compliance: WARN (quality score 90/100: frontmatter 30, description 30, body 10, links 10, file 10; 0 errors, 1 warning: body.max_tokens, body token estimate 7406 exceeds max 5000; --fix changed nothing; body.max_tokens: no Tier 2 section without a [MANUAL] block left to move)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: PASS (110/110 entries, 109 exports; 0 missing/orphaned/stale; 0 citation findings (1374 citations scanned, 200 matched); fix and relabel changed nothing; 78 node kinds checked; 3 module/alias line checks skipped)
- Diff: SKIP (gap-driven: no previous version folder)
- Security: PASS (the built-in checks found nothing in 7 files)

### Description Guard
- Restored: false
- Triggering tool: —
- Original description preserved: —
- Notes: —

### Context Snippet
- Regenerated: false
- Triggers fired: —
- Notes: No trigger fired: the repair edited only references/core-workflow.md line 64, so the api names, the version, the gotchas line (gotchas resolve returned the prior line, with no already-carried drop) and the quick-start and key-types anchors are unchanged.

- Active symlink: active_symlink_update: ok (1.6.14); verify: ok (1.6.14)
- Workspace clone: not moved (gap-driven: the repair read the pinned commit 4fb106d, which the clone already holds)

## Update Operation: 2026-12-18

**Trigger:** manual (interactive, `--target-ref v1.6.16`, SKF 14.1.0)
**Forge Tier:** Deep
**Mode:** normal
**Source commit:** 4fb106d3 → 29f88df7 (19 added, 95 modified, 0 deleted files)

### Changes Detected
- Files modified: 3 (cognee/api/v1/datasets/datasets.py, cognee/api/v1/forget/forget.py, cognee/api/v1/ui/ui.py)
- Files added: 2 (cognee/api/v1/update/incremental.py and pyproject.toml: in the brief's scope, not cited by the map; both exist at v1.6.14)
- Files deleted: 0
- Exports affected: 16 (1 modified, `datasets`; 15 internal helpers of the three modified files reported as new)

### Merge Results
- Exports updated: 1 (`datasets`: line 271 -> 272, and its entry now lists all 14 public static methods, read from the class body)
- Exports added: 0 (19 names off the public surface left out, at the user's decision: the 15 helpers and 4 names of incremental.py)
- Exports removed: 0
- [MANUAL] sections preserved: 2
- Conflicts resolved: 0
- Gotchas restated: 0
- Tier counts rewritten in SKILL.md: none (the merge rewrote the Confidence line: T1 78, T1-low 32, and the 32 names of the map's T1-low entries)
- Citations moved by the merge: 30 (datasets.py 29, forget.py L732-L739 -> L741-L748); pyproject.toml L305 -> L310 in SKILL.md and L305-L310 in references/full-api-reference.md
- Text changed: version and commit mentions; `resolve_conflict` (v1.6.16 refuses an `explanation`; the "next release" wording is attributed to cognee/modules/conflicts/methods.py L49 and L185); the GLiNER extra's version ranges and its torch<2.16 reason

### Scope and Targeted Re-Extraction
- Authoritative files: {"candidates": 2, "promoted": 0, "skipped": 0, "deferred": 0, "pre_decided": 0, "already_tracked": 2, "decisions": []}
- Scope reconciliation before detection: {"drift_report": "forge-data/oms-cognee/1.6.14/drift-report-20261218-090720.md", "candidates": 5, "promoted": 0, "skipped": 0, "deferred": 0, "pre_decided": 5, "covered": 0, "excluded": 0, "covered_paths": [], "excluded_paths": [], "decisions": []}
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Repairs Applied
- Structural fixes: none
- Metadata patches: none
- Metadata patch outcomes: none
- Reclassified exports: none

### Validation Summary
- Spec compliance: WARN (quality score 90/100: frontmatter 30, description 30, body 10, links 10, file 10; 0 errors, 1 warning: body.max_tokens, body token estimate 7446 exceeds max 5000; --fix changed nothing; body.max_tokens: no Tier 2 section without a [MANUAL] block left to move)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: PASS (110/110 entries, 109 exports; 0 missing/orphaned/stale; 0 citation findings (1378 citations scanned, 200 matched); 78 node kinds checked; 3 module/alias line checks skipped; no finding for fix or relabel)
- Diff: 1 new, 1 fixed issues (the same body.max_tokens warning, its estimate 7406 -> 7446)
- Security: PASS (the built-in checks found nothing in 7 files)

### Description Guard
- Restored: false
- Triggering tool: none
- Original description preserved: none
- Notes: none

### Context Snippet
- Regenerated: true
- Triggers fired: version
- Notes: The version changed to 1.6.16; the api names, the gotchas line and the quick-start and key-types anchors are the prior snippet's.

- Active symlink: active_symlink_update: flipped (1.6.14 -> 1.6.16); verify: active_symlink_update: ok (1.6.16)
- Workspace clone: not moved, at the user's request (verify-publish.md section 9 skipped); it holds ba3631f2

## Update Operation: 2026-12-19 (two corrections the maintainer named, gap-driven repair of 1.6.16)

**Trigger:** the maintainer's request, run as `--from-test-report` beside test report 20261219T231444Z-0221a2de (pass, 99%), none of whose gaps this run applied
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** 29f88df7 (read as it stands)

### Changes Detected
- Files modified: 0
- Files added: 0
- Files deleted: 0
- Exports affected: 0: one clause of SKILL.md line 233 and the `dependencies` list of metadata.json

### Merge Results
- Exports updated: 0
- Exports added: 0
- Exports removed: 0
- [MANUAL] sections preserved: 2
- Conflicts resolved: 0
- Gotchas restated: 0
- Tier counts rewritten in SKILL.md: none
- All 17 listed dependencies were compared with `[project] dependencies` of pyproject.toml at 29f88df7: ten match, six took the source's range, and `instructor` left the list (only the extras `instructor`, `llama-cpp` and `dev` name it). No package was added. `ladybug` is listed without the environment marker of pyproject.toml L133; L132 gives macOS 13/14 `ladybug>=0.17.0,<0.18`
- The report's 48 gaps stay as they were, `run_migrations` (GAP-038) and `body.max_tokens` (GAP-048) among them

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Repairs Applied
- Structural fixes:
  - {"gap_id": null, "summary": "User's correction: HYBRID_COMPLETION defers to GRAPH_COMPLETION with only a logged warning, not silently (cognee/modules/search/methods/get_retriever_output.py:60-67)", "file": "SKILL.md", "line": 233}
- Metadata patches:
  - {"gap_id": null, "summary": "User's correction: the dependencies list takes the ranges of pyproject.toml [project] dependencies at v1.6.16 (six changed), and drops instructor, now only in extras", "set": {"dependencies": ["openai>=1.80.1", "litellm>=1.102.2,<2.0.0", "pydantic>=2.13", "sqlalchemy>=2.0.39,<3.0.0", "aiosqlite>=0.20.0,<1.0.0", "alembic>=1.13.3,<2", "lancedb>=0.39.0,<0.40.0", "pylance>=12.0.0,<12.1.0", "ladybug==0.22.3", "networkx>=3.4.2,<4", "fastembed>=0.9.1,<0.10", "fastapi>=0.116.2,<1.0.0", "uvicorn>=0.34.0,<1.0.0", "fastapi-users[sqlalchemy]>=15.0.2", "tiktoken>=0.8.0,<1.0.0", "structlog>=25.2.0,<26"]}}
- Metadata patch outcomes:
  - {"gap_id": null, "field": "dependencies", "outcome": "applied", "why": null}
- Reclassified exports: none

### Validation Summary
- Spec compliance: WARN (quality score 90/100: frontmatter 30, description 30, body 10, links 10, file 10; 0 errors, 1 warning: body.max_tokens, body token estimate 7450 exceeds max 5000; --fix changed nothing; body.max_tokens: no Tier 2 section without a [MANUAL] block left to move)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: PASS (110/110 entries, 109 exports; 0 missing/orphaned/stale; 0 citation findings (1378 citations scanned, 200 matched); 78 node kinds checked; 3 line checks skipped; no finding for fix or relabel)
- Diff: SKIP
- Security: PASS (the built-in checks found nothing in 7 files)

### Description Guard
- Restored: false
- Triggering tool: none
- Original description preserved: none
- Notes: none

### Context Snippet
- Regenerated: false
- Triggers fired: none
- Notes: The repair changed one clause of SKILL.md and the dependencies list: no headline name, version, gotchas line (`gotchas resolve` returned the prior line) or anchor changed, so the snippet stays as it was.

Active symlink: active_symlink_update: ok (1.6.16). Workspace clone: not moved (a repair reads the pinned commit 29f88df7).

## Update Operation: 2026-12-20 (79 corrections the maintainer named, gap-driven repair of 1.6.16)

**Trigger:** the maintainer's request, run as `--from-test-report` beside test report 20261219T235125Z-e9284f6b (pass, 99%), none of whose gaps this run applied
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** 29f88df7 (read as it stands)

### Changes Detected
- Files modified: 0
- Files added: 0
- Files deleted: 0
- Exports affected: 0: 79 corrections of statements in SKILL.md (20), references/full-api-reference.md (24), references/core-workflow.md (15), references/pipelines-and-datapoints.md (12) and references/config.md (8)

### Merge Results
- Exports updated: 0
- Exports added: 0
- Exports removed: 0
- [MANUAL] sections preserved: 2
- Conflicts resolved: 0
- Gotchas restated: 0
- Tier counts rewritten in SKILL.md: none
- The report's 48 gaps stay as they were, `run_migrations` (GAP-038) and `body.max_tokens` (GAP-048) among them

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Repairs Applied
- Structural fixes (each was read against the source at 29f88df7 by this run; the `run` results are the maintainer's, not repeated here):
  - {"correction_id": "skill-8", "summary": "Maintainer's correction; its evidence: forget.py:95-98, :330-372; run: another user's shared dataset and that user's session on it were deleted", "file": "SKILL.md", "line": 107}
  - {"correction_id": "skill-9 a", "summary": "Maintainer's correction; its evidence: forget.py:474-476, :529; run: the session's Q&A turn and trace step were gone, the data record stayed", "file": "SKILL.md", "line": 107}
  - {"correction_id": "skill-6", "summary": "Maintainer's correction; its evidence: decorator.py:53-56; LLMGateway.py:23-30 is the only reader; run with a stubbed model", "file": "SKILL.md", "line": 113}
  - {"correction_id": "pipelines-2 b", "summary": "Maintainer's correction; its evidence: run_tasks_data_item.py:230, :446 data=[data_item]; run: the old function as first task dropped every item; a def after a semicolon is a SyntaxError", "file": "SKILL.md", "line": 119}
  - {"correction_id": "skill-10", "summary": "Maintainer's correction; its evidence: expand_with_nodes_and_edges.py:102; run: find(name='Alice') gave nothing, find(name='alice') one node; run: an imported graph kept 'Alice Smith'", "file": "SKILL.md", "line": 125}
  - {"correction_id": "skill-9 b", "summary": "Maintainer's correction; its evidence: forget.py:474-476, :529, :675-676, :701-706; run for both cases", "file": "SKILL.md", "line": 160}
  - {"correction_id": "evidence a", "summary": "Maintainer's correction; its evidence: forget.py:544-549, :621-624; datasets.py:825-831; run with delete_edge_evidence replaced by one that raises", "file": "SKILL.md", "line": 160}
  - {"correction_id": "skill-5", "summary": "Maintainer's correction; its evidence: runtime.py:476-479; run: 0 trace writes with the default, 1 with the flag", "file": "SKILL.md", "line": 164}
  - {"correction_id": "api-5 b", "summary": "Maintainer's correction; its evidence: get_schema_inventory.py:113-124; run: the name of dataset A returned the nodes of B", "file": "SKILL.md", "line": 178}
  - {"correction_id": "api-7 b", "summary": "Maintainer's correction; its evidence: write_proposals.py:57; run: either flag alone raised ToolCallsDisabledError", "file": "SKILL.md", "line": 181}
  - {"correction_id": "skill-3", "summary": "Maintainer's correction; its evidence: load_or_create_datasets.py:30-33; run: memify(dataset='typo_name') returned {} and created the dataset", "file": "SKILL.md", "line": 231}
  - {"correction_id": "skill-2 a", "summary": "Maintainer's correction; its evidence: remember.py:1046-1050, :2664; run: remember(raise_on_error=False) raised RuntimeError, and gave 'errored' only with the setting; FeedbackEntry(qa_id='x') returned 'errored'; run: with both flags off it still raised; run: with the setting false a PDF that failed in add gave remember status 'completed'", "file": "SKILL.md", "line": 234}
  - {"correction_id": "skill-1", "summary": "Maintainer's correction; its evidence: serve.py:93-97, :120-124; run: a dead url replaced the saved good connection, and so did a probe that answered 500", "file": "SKILL.md", "line": 236}
  - {"correction_id": "skill-7 a", "summary": "Maintainer's correction; its evidence: add.py:384-386; cloud_client.py:198-230; run with a recording HTTP session; add.py:384-386 sends data, dataset_name and the code-graph options", "file": "SKILL.md", "line": 236}
  - {"correction_id": "skill-11 a", "summary": "Maintainer's correction; its evidence: ui.py:632-641, :694-702, :706-730", "file": "SKILL.md", "line": 238}
  - {"correction_id": "skill-4", "summary": "Maintainer's correction; its evidence: graph_summary_completion_retriever.py:71-72; run: 2 LLM calls against 1, and 1 against 0 with only_context", "file": "SKILL.md", "line": 259}
  - {"correction_id": "skill-2 b", "summary": "Maintainer's correction; its evidence: as skill-2 a", "file": "SKILL.md", "line": 286}
  - {"correction_id": "api-2 b", "summary": "Maintainer's correction; its evidence: DataPoint.py:111; run: without the annotation the class definition raised PydanticUserError", "file": "SKILL.md", "line": 294}
  - {"correction_id": "core-6", "summary": "Maintainer's correction; its evidence: run_tasks_data_item.py:205-222; update.py:386-388; run: after a re-add with ['b'] or [] the row kept ['a'], update(node_set=['b']) changed it", "file": "references/core-workflow.md", "line": 64}
  - {"correction_id": "core-5", "summary": "Maintainer's correction; its evidence: get_specific_user_permission_datasets.py:35-38; run: add(dataset_id=uuid4()) raised PermissionDeniedError; the docstring at add.py:212-213 is wrong", "file": "references/core-workflow.md", "line": 67}
  - {"correction_id": "core-7", "summary": "Maintainer's correction; its evidence: save_data_item_to_storage.py:161-172; run: file://rel.txt raised IngestionError although the file existed", "file": "references/core-workflow.md", "line": 87}
  - {"correction_id": "core-9", "summary": "Maintainer's correction; its evidence: resolve_dlt_sources.py:183-187; run: a CSV path came back unchanged", "file": "references/core-workflow.md", "line": 126}
  - {"correction_id": "skill-9 c + evidence b", "summary": "Maintainer's correction; its evidence: forget.py:518-571; run: forget(memory_only=True) on a dataset raised when the evidence delete failed, and could be repeated; run: after a failed forget, cognify() reported completed and processed nothing", "file": "references/core-workflow.md", "line": 232}
  - {"correction_id": "core-2", "summary": "Maintainer's correction; its evidence: run_tasks_data_item.py:300-301; cognify.py:1176-1190; run with and without the setting, and with both flags off", "file": "references/core-workflow.md", "line": 244}
  - {"correction_id": "core-4 a", "summary": "Maintainer's correction; its evidence: run: twelve completion types gave a list with one entry; empty retrieval gave [] and the dict of lanes; run with nothing retrieved: AGENTIC_COMPLETION still answered, and it and GRAPH_SUMMARY_COMPLETION gave str with a response_model; run: BROAD gave a str with a response_model too", "file": "references/core-workflow.md", "line": 325}
  - {"correction_id": "core-4 b", "summary": "Maintainer's correction; its evidence: said once, above the table (core-4 a)", "file": "references/core-workflow.md", "line": 331}
  - {"correction_id": "core-3 a", "summary": "Maintainer's correction; its evidence: LanceDBAdapter.py:2097-2119, PGVectorAdapter.py:321-345, TursoVectorAdapter.py:414-434; run on both types", "file": "references/core-workflow.md", "line": 338}
  - {"correction_id": "core-3 b", "summary": "Maintainer's correction; its evidence: the old citation shows the graph node, not the vector payload", "file": "references/core-workflow.md", "line": 338}
  - {"correction_id": "core-8", "summary": "Maintainer's correction; its evidence: get_search_type_retriever_instance.py:395; run: also with retriever_specific_config={'with_scores': True}", "file": "references/core-workflow.md", "line": 340}
  - {"correction_id": "core-10 a", "summary": "Maintainer's correction; its evidence: update.py:212-238; run with a fake remote client", "file": "references/core-workflow.md", "line": 414}
  - {"correction_id": "evidence c", "summary": "Maintainer's correction; its evidence: forget.py:621-624, update.py:385; run with delete_edge_evidence replaced by one that raises", "file": "references/core-workflow.md", "line": 422}
  - {"correction_id": "core-1 a", "summary": "Maintainer's correction; its evidence: run_tasks_data_item.py:300-301, update.py:414-430 (no except); run with a failing model call, four settings; the retries after the raise rebuilt the graph", "file": "references/core-workflow.md", "line": 424}
  - {"correction_id": "skill-7 b", "summary": "Maintainer's correction; its evidence: add.py:384-386; cloud_client.py:198-230; run with a recording HTTP session; a typed MemoryEntry keeps its node_set", "file": "references/full-api-reference.md", "line": 84}
  - {"correction_id": "core-2 b", "summary": "Maintainer's correction; its evidence: as core-2", "file": "references/full-api-reference.md", "line": 145}
  - {"correction_id": "core-3 c", "summary": "Maintainer's correction; its evidence: as core-3 a", "file": "references/full-api-reference.md", "line": 199}
  - {"correction_id": "core-3 d", "summary": "Maintainer's correction; its evidence: as core-3 b", "file": "references/full-api-reference.md", "line": 199}
  - {"correction_id": "api-1", "summary": "Maintainer's correction; its evidence: load_or_create_datasets.py:30-33; run: memify(dataset='typo_ds') returned {} and left the dataset", "file": "references/full-api-reference.md", "line": 223}
  - {"correction_id": "core-10 b", "summary": "Maintainer's correction; its evidence: as core-10 a", "file": "references/full-api-reference.md", "line": 250}
  - {"correction_id": "core-1 b", "summary": "Maintainer's correction; its evidence: as core-1 a; update.py:428-430, :444", "file": "references/full-api-reference.md", "line": 252}
  - {"correction_id": "api-13 + evidence d", "summary": "Maintainer's correction; its evidence: datasets.py:703, :825-831, :849; run: 'soft', 'hard' and 'bogus' gave the same receipt; a repeated delete after a failed one succeeded", "file": "references/full-api-reference.md", "line": 272}
  - {"correction_id": "api-3", "summary": "Maintainer's correction; its evidence: as pipelines-9", "file": "references/full-api-reference.md", "line": 288}
  - {"correction_id": "api-4", "summary": "Maintainer's correction; its evidence: as pipelines-10", "file": "references/full-api-reference.md", "line": 289}
  - {"correction_id": "pipelines-5 c", "summary": "Maintainer's correction; its evidence: get_specific_user_permission_datasets.py:35-38; run: run_pipeline(datasets=[uuid4()])", "file": "references/full-api-reference.md", "line": 310}
  - {"correction_id": "pipelines-6 b", "summary": "Maintainer's correction; its evidence: as pipelines-6", "file": "references/full-api-reference.md", "line": 314}
  - {"correction_id": "api-2", "summary": "Maintainer's correction; its evidence: DataPoint.py:111; run: PydanticUserError without the annotation", "file": "references/full-api-reference.md", "line": 325}
  - {"correction_id": "api-5", "summary": "Maintainer's correction; its evidence: get_schema_inventory.py:102-124; context_global_variables.py:411-418; run: after filling A and then B, the name 'A' returned the nodes of B; run: after cognify d2, search d1 and recall d1 the call still read d2; add, cognify, remember and export switched it; run: update, improve, visualize_graph, run_custom_pipeline and others switch it too", "file": "references/full-api-reference.md", "line": 394}
  - {"correction_id": "api-6", "summary": "Maintainer's correction; its evidence: memory_provenance.py:486-489, :881-884; run: with a graph engine that raises, include_memory=True raised; two datasets in one context gave the last one's memory; run: after a search in d2 it still read d1", "file": "references/full-api-reference.md", "line": 419}
  - {"correction_id": "api-12", "summary": "Maintainer's correction; its evidence: distill.py:1483-1489, in the range the line cites; run: the second call returned no_new_entries", "file": "references/full-api-reference.md", "line": 443}
  - {"correction_id": "api-10 + api-11", "summary": "Maintainer's correction; its evidence: operations.py:123-148; run: a connection 90 days old was listed for every range_key, and one bound only to a dataset was not", "file": "references/full-api-reference.md", "line": 498}
  - {"correction_id": "api-9", "summary": "Maintainer's correction; its evidence: connections.py:128, crypto.py:49-76; run without a key, and with one", "file": "references/full-api-reference.md", "line": 585}
  - {"correction_id": "api-7 + api-8", "summary": "Maintainer's correction; its evidence: write_proposals.py:55-65, :84-90; run: the statements were the UPDATE and a ROLLBACK", "file": "references/full-api-reference.md", "line": 588}
  - {"correction_id": "api-7 c", "summary": "Maintainer's correction; its evidence: write_proposals.py:272; run: it raised the same error with one flag missing", "file": "references/full-api-reference.md", "line": 590}
  - {"correction_id": "skill-11 b", "summary": "Maintainer's correction; its evidence: ui.py:619-730; cognee-mcp/src/server.py:481-520; read, not run (Docker)", "file": "references/full-api-reference.md", "line": 693}
  - {"correction_id": "pipelines-2 a", "summary": "Maintainer's correction; its evidence: run_tasks_data_item.py:230, :446; task.py:336-367; run in four positions: first task, after a generator, after a coroutine, lightweight runner", "file": "references/pipelines-and-datapoints.md", "line": 140}
  - {"correction_id": "pipelines-5", "summary": "Maintainer's correction; its evidence: get_specific_user_permission_datasets.py:35-38; run: both cases; the docstring at pipeline.py:110-113 is wrong about the UUID", "file": "references/pipelines-and-datapoints.md", "line": 186}
  - {"correction_id": "pipelines-6", "summary": "Maintainer's correction; its evidence: pipeline_execution_mode.py:104, :134; run: TypeError for the bare UUID, PipelineRunStarted for both other forms", "file": "references/pipelines-and-datapoints.md", "line": 352}
  - {"correction_id": "api-2 c", "summary": "Maintainer's correction; its evidence: as api-2", "file": "references/pipelines-and-datapoints.md", "line": 385}
  - {"correction_id": "pipelines-3", "summary": "Maintainer's correction; its evidence: field_edges.py:82-83, get_graph_from_model.py:74-84; run: no edge and no exception; the constructor form raised", "file": "references/pipelines-and-datapoints.md", "line": 410}
  - {"correction_id": "pipelines-7 a", "summary": "Maintainer's correction; its evidence: run: two linked nodes as data, both nodes and their edge were in the dataset's graph", "file": "references/pipelines-and-datapoints.md", "line": 424}
  - {"correction_id": "pipelines-7 b", "summary": "Maintainer's correction; its evidence: context_global_variables.py:411-418, graph/config.py:199-207; run in a fresh context and after runs on two datasets; run: after remember A, remember B, search A, recall A a standalone call wrote into B; run: after cognify d2 and visualize_graph d1 it wrote into d1", "file": "references/pipelines-and-datapoints.md", "line": 447}
  - {"correction_id": "pipelines-1 + pipelines-8", "summary": "Maintainer's correction; its evidence: run_tasks_data_item.py:230, :446; custom_pipeline_single_object_example.py:50-55; DataPoint.py:122-134; the block was run twice with add_data_points: one node per person", "file": "references/pipelines-and-datapoints.md", "line": 464}
  - {"correction_id": "pipelines-4 a", "summary": "Maintainer's correction; its evidence: run: two pipelines under one name, both with incremental_loading=True: only the first did any work", "file": "references/pipelines-and-datapoints.md", "line": 485}
  - {"correction_id": "pipelines-4 b", "summary": "Maintainer's correction; its evidence: run_tasks_data_item.py:205-222, :259-263; run as for pipelines-4 a", "file": "references/pipelines-and-datapoints.md", "line": 486}
  - {"correction_id": "pipelines-11", "summary": "Maintainer's correction; its evidence: grep: nothing calls get_chunk_engine(); run: set_chunk_size(123) left the automatic chunk size", "file": "references/config.md", "line": 46}
  - {"correction_id": "pipelines-9", "summary": "Maintainer's correction; its evidence: context_global_variables.py:138-144, vector/config.py:59-72, create_vector_engine.py:183-190; run for pgvector and turso", "file": "references/config.md", "line": 57}
  - {"correction_id": "pipelines-10", "summary": "Maintainer's correction; its evidence: context_global_variables.py:130-136, graph/config.py:73-90, the handler table; run: six providers fail with the setter alone, three handler pairs pass; supported_dataset_database_handlers.py:37-85 also registers postgres_graph_shared and neo4j_aura_dev", "file": "references/config.md", "line": 65}
  - {"correction_id": "pipelines-12", "summary": "Maintainer's correction; its evidence: graph/config.py:59, :140; cognify.py:417, :1216; run: cognify asked for KnowledgeGraph after the setter", "file": "references/config.md", "line": 71}
  - {"correction_id": "pipelines-16", "summary": "Maintainer's correction; its evidence: recall.py:264-281, :1169-1199; run: an answer plus memory_extracting, an answer plus memory_extraction_failed, memory_staged, memory_empty", "file": "references/config.md", "line": 86}
  - {"correction_id": "pipelines-13", "summary": "Maintainer's correction; its evidence: get_observe.py:278-298; run with 'langfuse' and 'langsmith'", "file": "references/config.md", "line": 93}
  - {"correction_id": "pipelines-14", "summary": "Maintainer's correction; its evidence: grep: cognify/config.py:16, :74 and the config API only", "file": "references/config.md", "line": 94}
  - {"correction_id": "pipelines-15", "summary": "Maintainer's correction; its evidence: summarize_text.py:51-70, cognify/config.py:22; run: not asked for by a default cognify; AttributeError without the field", "file": "references/config.md", "line": 95}
  - {"correction_id": "add-1", "summary": "Maintainer's correction; its evidence: contradicted by core-1 a on the same line: update() can raise", "file": "references/core-workflow.md", "line": 424}
  - {"correction_id": "add-2", "summary": "Maintainer's correction; its evidence: contradicted by pipelines-7 b: a standalone add_data_points() names no dataset", "file": "references/full-api-reference.md", "line": 671}
  - {"correction_id": "add-3", "summary": "Maintainer's correction; its evidence: crypto.py:49-76; run: without a key the call raised RuntimeError; the details are in api-9", "file": "SKILL.md", "line": 181}
  - {"correction_id": "add-4", "summary": "Maintainer's correction; its evidence: Python: a compound statement cannot follow a semicolon, so the one-liner was a SyntaxError", "file": "SKILL.md", "line": 116}
  - {"correction_id": "add-5", "summary": "Maintainer's correction; its evidence: the block used Any and SkipValidation without an import anywhere on the page: NameError when copied", "file": "references/pipelines-and-datapoints.md", "line": 375}
  - {"correction_id": "add-6", "summary": "Maintainer's correction; its evidence: the block used List without an import anywhere on the page: NameError when copied", "file": "references/pipelines-and-datapoints.md", "line": 466}
  - {"correction_id": "add-7", "summary": "Maintainer's correction; its evidence: remember.py:1046-1050; run: FeedbackEntry(qa_id='x') returned status 'errored'", "file": "references/full-api-reference.md", "line": 656}
  - {"correction_id": "skill-12", "summary": "Maintainer's correction; its evidence: contradicted by SKILL.md:157, which tells the reader to call it; background_tasks.py:3-11; run: after a background add, cognify or run_custom_pipeline the wait returned True at once and the work was lost, after a background remember or improve it was stored. Its absence from metadata.json exports stays: the skill brief leaves cognee/infrastructure/** out", "file": "references/full-api-reference.md", "line": 696}
- Metadata patches: none
- Metadata patch outcomes: none
- Reclassified exports: none

### Validation Summary
- Spec compliance: WARN (quality score 90/100: frontmatter 30, description 30, body 10, links 10, file 10; 0 errors, 1 warning: body.max_tokens, body token estimate 7741 exceeds max 5000, 7450 before this run; --fix changed nothing; no split, at the maintainer's request)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: PASS (110/110 entries, 109 exports; 0 missing/orphaned/stale; 0 citation findings (1439 citations scanned, 200 matched); 78 node kinds checked; 3 line checks skipped; no finding for fix or relabel)
- Diff: SKIP
- Security: PASS (the built-in checks found nothing in 7 files)

### Description Guard
- Restored: false
- Triggering tool: none
- Original description preserved: none
- Notes: none

### Context Snippet
- Regenerated: false
- Triggers fired: none
- Notes: The repair changed statements only: no headline name, version, gotchas line (`gotchas resolve` returned the prior line) or anchor changed, so the snippet stays as it was.

Active symlink: active_symlink_update: ok (1.6.16). Workspace clone: not moved (a repair reads the pinned commit 29f88df7).

## Update Operation: 2026-12-20 (6 more corrections the maintainer named, gap-driven repair of 1.6.16)

**Trigger:** the maintainer's request, run as `--from-test-report` beside test report 20261220T182918Z-2f182f43 (pass, 99%), none of whose gaps this run applied
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** 29f88df7 (read as it stands)

### Changes Detected
- Files modified: 0
- Files added: 0
- Files deleted: 0
- Exports affected: 0: 6 corrections of statements in SKILL.md (2), references/full-api-reference.md (3) and references/core-workflow.md (1)

### Merge Results
- Exports updated: 0
- Exports added: 0
- Exports removed: 0
- [MANUAL] sections preserved: 2
- Conflicts resolved: 0
- Gotchas restated: 0
- Tier counts rewritten in SKILL.md: none
- The report's 48 gaps stay as they were, `run_migrations` (GAP-038) and `body.max_tokens` (GAP-048) among them

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Repairs Applied
- Structural fixes (each was read against the source at 29f88df7 by this run; the `run` results are the maintainer's, not repeated here):
  - {"correction_id": "sweep-1 a", "summary": "Maintainer's correction; its evidence: session_aware_completion.py:428-452 returns only after retrieval; run of all 22 types with a stubbed LLM: these nine called it, the other thirteen did not (CYPHER and CODE with queries that work); cypher_search_retriever.py and natural_language_retriever.py:216 return None as context; contradicts skill-4", "file": "references/full-api-reference.md", "line": 195}
  - {"correction_id": "sweep-1 b", "summary": "Maintainer's correction; its evidence: as sweep-1 a", "file": "references/core-workflow.md", "line": 305}
  - {"correction_id": "sweep-2", "summary": "Maintainer's correction; its evidence: update.py:212-238: the warning lists eight arguments, and these three are not among them; contradicts core-10 a and b", "file": "SKILL.md", "line": 236}
  - {"correction_id": "sweep-3", "summary": "Maintainer's correction; its evidence: query_router.py:192-198 (COMPLETION_ONLY_TYPES holds three types), :288-292 (pinned_route forces only_context for those alone); the same nine types as sweep-1 a need the LLM", "file": "SKILL.md", "line": 158}
  - {"correction_id": "sweep-4", "summary": "Maintainer's correction; its evidence: field_edges.py:60-83; run: the bare Edge stored no edge, the tuple and Edge(target=...) stored friend_of with weight 0.9; contradicts pipelines-3", "file": "references/full-api-reference.md", "line": 325}
  - {"correction_id": "sweep-5", "summary": "Maintainer's correction; its evidence: get_specific_user_permission_datasets.py:35-38; run: export(uuid4()) raised PermissionDeniedError, export('nosuch') DatasetNotFoundError; same rule as core-5", "file": "references/full-api-reference.md", "line": 528}
- Metadata patches: none
- Metadata patch outcomes: none
- Reclassified exports: none

### Validation Summary
- Spec compliance: WARN (quality score 90/100: frontmatter 30, description 30, body 10, links 10, file 10; 0 errors, 1 warning: body.max_tokens, body token estimate 7765 exceeds max 5000, 7741 before this run; --fix changed nothing; no split, at the maintainer's request)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: PASS (110/110 entries, 109 exports; 0 missing/orphaned/stale; 0 citation findings (1443 citations scanned, 200 matched); 78 node kinds checked; 3 line checks skipped; no finding for fix or relabel)
- Diff: SKIP
- Security: PASS (the built-in checks found nothing in 7 files)

### Description Guard
- Restored: false
- Triggering tool: none
- Original description preserved: none
- Notes: none

### Context Snippet
- Regenerated: false
- Triggers fired: none
- Notes: The repair changed statements only: no headline name, version, gotchas line (`gotchas resolve` returned the prior line) or anchor changed, so the snippet stays as it was.

Active symlink: active_symlink_update: ok (1.6.16). Workspace clone: not moved (a repair reads the pinned commit 29f88df7).
