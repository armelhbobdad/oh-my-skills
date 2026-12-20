---
skill_name: oms-cocoindex
skill_version: 1.0.0
source_commit: 5fe4f37a526e51516655832ec9814e7ca24ade9a
source_ref: v1.0.0
forge_tier: Deep
generated: 2026-04-25
last_update: 2026-04-25
last_update_workflow: skf-update-skill
last_update_type: gap-driven
t2_future_count: 0
---

# Evidence Report: oms-cocoindex

**Generated:** 2026-04-25
**Forge Tier:** Deep
**Source:** https://github.com/cocoindex-io/cocoindex @ `5fe4f37a526e51516655832ec9814e7ca24ade9a` (tag `v1.0.0`)
**Previous version:** 0.3.37 @ `87c5dbf087bf` (preserved at `skills/oms-cocoindex/0.3.37/`)
**Trigger:** drift-report-20260424-212355.md (CRITICAL drift, 130 findings — full-rewrite recommended)

## Tool Versions

- ast-grep: 0.42.0
- QMD: 2.0.1
- SKF: 1.0.0

## Update Operation — 2026-04-25

**Trigger:** audit-skill chain → user invocation of `/skf-update-skill` with drift report
**Forge Tier:** Deep
**Mode:** Normal (full-rewrite due to v0.3.37 → v1.0.0 paradigm shift)
**Workflow:** skf-update-skill

### Changes Detected

| Category | Count | Detail |
|---|---:|---|
| Files DELETED upstream | 18 | `flow.py`, `op.py`, `llm.py`, `index.py`, `lib.py`, `auth_registry.py`, `typing.py`, `utils.py`, `sources/_engine_builtin_specs.py`, `targets/_engine_builtin_specs.py`, `functions/_engine_builtin_specs.py`, `functions/colpali.py`, `functions/sbert.py`, `targets/{chromadb,doris,lancedb,turbopuffer,pinecone}.py` |
| Files MODIFIED in scope | 3 | `setting.py` (signature changes), `query_handler.py` (signature change + new export), `cli.py` (semantics rewrite) |
| Files ADDED to scope (after brief amendment) | 30 | `_internal/api.py`, 10 `connectors/*` packages, 4 `ops/*` modules + entity_resolution sub-package, 5 `resources/*` modules |
| Exports DELETED | 107 | All from drift report — verified by file deletions and grep |
| Exports NEW | 145 | Documented in v1.0.0 SKILL.md + 7 references |
| Exports MODIFIED | 2 | `Settings` (Postgres → LMDB), `QueryInfo` (similarity_metric removed) |
| Exports MOVED | 6 | Tracked in drift report (location-only — `GlobalExecutionOptions`, `ServerSettings`, `QueryHandlerResultFields`, `QueryOutput`, `cli`, `QueryInfo`) |
| Asset/script drift | 1 | `CLAUDE.md` (root-level) hash changed `36600de9…` → `ca263509…` |

### Brief Amendments Applied

The v0.3.37 brief targeted only the legacy flow-builder API surface. To capture v1.0.0's component-based paradigm, four scope-expansion amendments were applied in-flight (see `forge-data/oms-cocoindex/skill-brief.yaml.amendments[]`):

1. **promoted** `python/cocoindex/_internal/api.py` — the v1.0.0 public-API surface (~70 exports re-exported by `__init__.py`).
2. **promoted** `python/cocoindex/connectors/**/*.py` — 10 connector packages replacing v0.3.37 `sources.*` + `targets.*`.
3. **promoted** `python/cocoindex/ops/**/*.py` — replaces v0.3.37 `functions.*`.
4. **promoted** `python/cocoindex/resources/**/*.py` — discovered during step-03 extraction; the Quick Start example references `Chunk`, `FileLike`, `IdGenerator`, `VectorSchemaProvider` from this package.
5. **demoted-exclude** `python/cocoindex/_internal/**` — broad exclude removed entirely. The include allowlist now references only `_internal/api.py` (literal path), so the rest of `_internal/` stays out by absence — no negation glob needed.
6. **demoted-include** 21 deleted v0.3.37 file paths — removed cleanly from `scope.include` (audit trail in this report and in the drift report).

The brief `version` was bumped 0.3.37 → 1.0.0 to reflect the new source target. This mirrors the cognee 0.5.8 → 1.0.0 precedent referenced in the drift report's recommendation.

### Merge Results

- Exports added: 145 (full v1.0.0 surface in scope)
- Exports removed: 107 (all v0.3.37 exports — wholesale paradigm replacement)
- Exports modified: 2 (`Settings`, `QueryInfo`)
- Exports moved: 6 (location-only, all citation lines updated)
- [MANUAL] sections preserved: 3 (`quick-start-notes`, `api-notes`, `integration-notes` — placeholder-only content from v0.3.37, re-anchored to v1.0.0-equivalent sections in SKILL.md)
- Conflicts resolved: 0

### Skill Package Layout

```
skills/oms-cocoindex/
  0.3.37/oms-cocoindex/        # preserved as-is (status: archived)
  1.0.0/oms-cocoindex/         # new (status: active)
    SKILL.md                   # v1.0.0 component-based pipelines
    context-snippet.md         # regenerated — version + headline-exports + gotchas all changed
    metadata.json
    references/
      component-api.md         # App, Environment, mount/use_mount/mount_each/mount_target, fn, lifespan, runtime
      target-state.md          # TargetState, TargetHandler, declare_target_state(_with_child)
      live-components.md       # LiveComponent, LiveMapFeed, LiveMapView, LiveMapSubscriber
      connectors.md            # All 10 connector packages
      ops.md                   # litellm, sentence_transformers, text, entity_resolution
      resources.md             # Chunk, FileLike, IdGenerator, schema providers
      settings-cli.md          # Settings (LMDB), ServerSettings, query_handler, CLI subcommands
  active -> 1.0.0              # repointed
```

### Validation Summary

- Spec compliance: PENDING (skill-check check --fix runs in step-06 §7)
- [MANUAL] integrity: PASS (3 markers preserved byte-identical; re-anchored to equivalent sections)
- Confidence tiers: PASS (all 145 entries are T1, AST-extracted from v1.0.0 source tree)
- Provenance: PASS (159 `[AST:...]` citations across SKILL.md + 7 references; 20 spot-checked line numbers verified accurate)

### Description Guard

- Restored: true
- Triggering tool: `npx skill-check check --fix`
- Original description preserved: true (then deliberately edited post-restore for `description.use_when_phrase` rule)
- Notes: `skill-check --fix` prepended "Use when " to the description, producing the ungrammatical "Use when build data ingestion + ..." opener. The §0 four-phase guard detected the divergence and restored the original wording. After restore, the description was deliberately edited to replace "Use this skill when authoring..." with "Use when authoring..." to satisfy skill-check's `description.use_when_phrase` rule — this is an intentional post-restore edit, not a tool rewrite. The `version: 1.0.0` frontmatter field that `--fix` flagged as unknown was also removed (version is authoritatively tracked in `metadata.json`). Final skill-check score: 100/100, 0 errors, 0 warnings.

### Context Snippet

- Regenerated: true
- Triggers fired: headline-exports, version, gotchas
- Notes: v0.3.37 → v1.0.0 is a wholesale rewrite — every headline export changed (FlowBuilder → App, flow_def → @lifespan/@fn, sources/targets/functions → connectors/ops), version bumped, and the gotchas list completely turned over (DB backend switched Postgres → LMDB; LlmSpec/LlmApiType/VectorSimilarityMetric removed; deprecated aliases gone).

## Pinned References

- **Drift report (audit input):** `forge-data/oms-cocoindex/0.3.37/drift-report-20260424-212355.md`
- **Audit snapshot:** `forge-data/oms-cocoindex/0.3.37/audit-snapshot-20260424-212355.json`
- **Provenance map:** `forge-data/oms-cocoindex/1.0.0/provenance-map.json` (145 entries)
- **Previous provenance map:** `forge-data/oms-cocoindex/0.3.37/provenance-map.json` (114 entries — preserved for historical comparison)
- **Brief:** `forge-data/oms-cocoindex/skill-brief.yaml` (amended in-flight; previous shape recoverable from `git log -- forge-data/oms-cocoindex/skill-brief.yaml`)

## Out-of-Scope Observations

Items observed during extraction but not pulled into v1.0.0 skill scope:

- **`python/cocoindex/connectorkits.fingerprint`** — referenced from `resources/file.py:L34` (`fingerprint_bytes`). Likely a connector-author utility module; not user-facing for normal pipeline authoring. Not promoted to scope.
- **`python/cocoindex/inspect.py`** — exists but is empty/auxiliary in v1.0.0 (`grep -c "^class \|^def " returned no matches at top level`). May develop into public surface later; flag for next audit.
- **`python/cocoindex/_internal/{app,environment,runner,…}.py` implementation files (~5,700 lines)** — read for signature extraction but kept out of scope per the brief. Provenance citations anchor at `_internal/api.py` (the public re-export hub) for re-exported symbols, with secondary citations to the impl file when meaningful (e.g., `App` cited at `_internal/app.py:L208`). This is the same trade-off used in the cognee 0.5.8 → 1.0.0 update.
- **Engine bindings (`python/cocoindex/_internal/core.pyi`)** — pyo3-compiled Rust bindings, exposed as `cocoindex._internal.core`. Out of scope by brief design — users author in Python, not against engine internals.

## Toolchain Notes

- ast-grep CLI used directly (not MCP) for batch class/def extraction across 15+ `_internal/*.py` files. Same pattern used in v0.3.37 forge.
- The `class $NAME($$$BASE):` pattern returned zero matches (pattern-parser quirk also observed in v0.3.37 forge); fell back to `^class ` grep + targeted `sed -n` reads to extract signature lines. Confidence remains T1 (line numbers verified by spot-check).
- QMD extraction collection `oms-cocoindex-extraction` was registered in v0.3.37 forge but **never populated** (`Files: 0`). Drift report flagged this in §Provenance; for v1.0.0, the same collection remains empty. Run `qmd update oms-cocoindex-extraction` before the next audit to enable T2 semantic enrichment on diff.

## Migration Recommendations for Skill Consumers

The skill's `Migration from v0.3.37` section (SKILL.md) provides a concept-by-concept mapping. Critical user-impact items:

1. **State storage migrated Postgres → LMDB.** Existing v0.3.37 state in Postgres tables is unreadable by v1.0.0 — plan a re-index, not an in-place upgrade.
2. **`@cocoindex.flow_def` → `coco.App` + `@coco.fn`.** Not a rename; rewrite required.
3. **`functions.ExtractByLlm` → `ops.litellm.LiteLLMEmbedder`.** LiteLLM model strings replace v0.3.37's `LlmSpec`/`LlmApiType`/provider config classes.
4. **`cocoindex server` CLI subcommand removed.** `ServerSettings` type retained but no embedded server in v1.0.0.
5. **Vector similarity is per-connector** in v1.0.0 — `VectorSimilarityMetric` and `VectorIndexDef` are no longer top-level types.

---

# Historical Section: v0.3.37 (Original Generation, 2026-04-11)

The remainder of this report documents the original v0.3.37 forge run for archival completeness. See `forge-data/oms-cocoindex/0.3.37/evidence-report.md` for the full original report.

**Source:** v0.3.37 @ `87c5dbf0`
**Created by:** skf-create-skill, 2026-04-11
**Tool versions at creation:** ast-grep 0.42.0, QMD 2.0.1, SKF 1.0.0
**Original confidence distribution:** T1 = 102, T1-low = 0, T2 = 15, T3 = 10
**Original quality score:** 100/100 (skill-check), tessl content_score 50% (intentional two-tier design trade-off)

The full v0.3.37 evidence report is preserved at `forge-data/oms-cocoindex/0.3.37/evidence-report.md` and is unmodified by this update run.

## Update Operation — 2026-04-25 (gap-driven)

**Trigger:** test-report `test-report-oms-cocoindex-20260424T230401Z-257564-6daf.md` (PASS at 98.37%, threshold 80%; 6 gaps surfaced — 2 High, 1 Medium, 1 Low, 2 Info)
**Forge Tier:** Deep
**Mode:** Gap-driven (no source drift — same `source_commit` as compilation; only doc-surface fixes)
**Workflow:** skf-update-skill
**Workspace drift check:** ok (HEAD `5fe4f37a` == pinned `metadata.source_commit`)

### Changes Detected

| Category | Count | Detail |
|---|---:|---|
| Files modified | 4 | `SKILL.md` (+47 lines), `references/component-api.md` (+20 lines), `metadata.json` (stats), `provenance-map.json` (LogicTracking re-pin + last_update block) |
| Files added | 0 | — |
| Files deleted | 0 | — |
| Exports verified (gap-driven spot-check) | 21 | `stop`, `start_blocking`, `stop_blocking`, `default_env`, `runtime`, `register_root_target_states_provider`, `exception_handler`, `component_subpath`, `get_component_context`, `show_progress`, `is_non_existence`, `memo_fingerprint`, `register_memo_key_function`, `unpickle_safe`, `serialize_by_pickle`, `is_live_component_class`, `detect_code_language`, `generate_id`, `generate_uuid`, `get_vector_schema`, `get_multi_vector_schema` |
| Exports moved (provenance re-pin) | 1 | `LogicTracking` — recorded `function.py:138`, actually at `function.py:65` (original v1.0.0 extraction recorded the wrong line) |
| Exports added to docs surface | 1 | `LogicTracking` — was in `metadata.exports[]` and `provenance-map` but missing from `SKILL.md` and `references/*.md` (GAP-001) |

### Gap Resolution

| Gap | Severity | Status | Resolution |
|---|---|---|---|
| GAP-001 | High | RESOLVED | `LogicTracking` row added to `## Key API Summary` table in SKILL.md; full TypeAlias subsection added under `## @coco.fn` in `references/component-api.md` (4 in-file refs) |
| GAP-002 | High (×21 sub-instances) | RESOLVED | Added `**Lifecycle & utilities:**` code block + `**Component-context helpers:**` paragraph + `**Advanced extension hooks:**` bullet list to `## Common Workflows`. All 21 functions now grep-reachable in Usage span (lines 12-162) |
| GAP-003 | Medium | RESOLVED | `metadata.stats.exports_public_api` reconciled `74 → 72` (true `__all__` count); `exports_documented_in_array: 115` and `documented_surface_components: 36` added for explicit dual-denominator |
| GAP-004 | Low | DEFERRED | tessl content suggestions (move tables to references, strip inline `[AST:...]` provenance, add migration-step checkpoints) — advisory only; skill still PASSES at 98.37%. Not addressed in this run to avoid larger structural rewrite; tracked for a future content refactor |
| GAP-005 | Info | RESOLVED | `documented_surface_components: 36` written to `metadata.stats` (makes the dual-denominator design machine-readable) |
| GAP-006 | Info | RESOLVED | YAML frontmatter added to this `evidence-report.md`, including `t2_future_count: 0` so future `skf-test-skill` runs can perform §2b migration verification (was previously skipping silently as Case 4 — legacy schema) |

### Merge Results

- Exports updated: 0
- Exports added (to docs): 1 (`LogicTracking`)
- Exports moved (provenance re-pin): 1 (`LogicTracking` 138 → 65)
- Exports removed: 0
- [MANUAL] sections preserved: 3 (`quick-start-notes`, `api-notes`, `integration-notes` in SKILL.md — all byte-identical post-merge)
- Conflicts resolved: 0 (clean merge)

### Validation Summary

- Spec compliance: PASS (manual structural check — required sections all present; skill-check post-write check pending in §7)
- [MANUAL] integrity: PASS (3/3 byte-identical)
- Confidence tiers: PASS (gap-driven mode preserves T1 from prior extraction; 1 line-only re-pin retains T1)
- Provenance completeness: PASS after LogicTracking re-pin to `function.py:65`
- All 21 GAP-002 functions now grep-reachable in Usage span (Quick Start ∪ Common Workflows, lines 12-162)
- LogicTracking now documented in SKILL.md (1 ref) and `references/component-api.md` (4 refs)

### Description Guard

- Restored: false
- Triggering tool: —
- Original description preserved: true
- Notes: — (description not modified by any §7 tool — clean run)

### Context Snippet

- Regenerated: true
- Triggers fired: headline-exports
- Notes: `LogicTracking` promoted into the snippet's `key-types:` line — the only surface change. No version bump and no new gotchas.

## Update Operation — 2026-11-02 (gap-driven)

**Trigger:** test-report `test-report-oms-cocoindex-20261102T190553Z-bac8090f.md` (FAIL, hard gate blocked on 2 Critical + 2 High; 117 gaps: 2 Critical, 2 High, 4 Medium, 8 Low, 101 Info), via `skf-update-skill --from-test-report --headless` under SKF 4.0.0
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** 5fe4f37a (read as it stands; workspace drift check ok, HEAD == pinned)

### Changes Detected
- Files modified: 0 (source not compared: same pinned commit)
- Files added: 0
- Files deleted: 0
- Exports affected: 15 gaps translated (verified 2, moved 7, missing 0, re-extracted 0, rescoped 0, unknown 3; 3 forwarded: GAP-116 and GAP-117 STRUCTURAL_FIX, GAP-106 metadata update)
- Not routed: GAP-105 (brief-scope-stale), GAP-107 (multi-denominator), 100 Info observations (documented extras, no change)

### Merge Results
- Exports updated: 3 (`topic_as_map` GAP-001, `mount_collection_target` GAP-002, `LLMResolver` → `LlmPairResolver` GAP-027); `Chunk` (GAP-007) checked against `resources/chunk.py:26`, documentation unchanged
- Exports added: 0
- Exports removed: 0
- Exports moved (citations and provenance lines): 7 (`AnyCallable` 138→63, `AsyncCallable` 138→62, `TargetActionSink.from_fn` 150→151, `TargetActionSink.from_async_fn` 157→158, `cli.update` 678→692 (doc citation L652→L692), `cli.drop` 745→761, `cli.init` 811→819); `ServerSettings.parse_cors_origins` left unknown (definition lines 117, 121, 124: overloads)
- Structural fixes: GAP-117 dropped the `await` on `generate_uuid` at SKILL.md:144 (sync `def` at `resources/id.py:61`); GAP-116 (split-body) needs no reference edit once the body matches `references/resources.md:134`
- Metadata patch: GAP-106 left to the automatic recount (no hand patch)
- [MANUAL] sections preserved: 3
- Conflicts resolved: 0

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Validation Summary
- Spec compliance: PASS (skill-check quality score 100/100, 0 errors, 0 warnings, nothing fixed)
- [MANUAL] integrity: PASS
- Confidence tiers: WARN (relabeled `cocoindex (package)`, `LogicTracking`, `AnyCallable`, `AsyncCallable`, `ExceptionHandler` from `direct-read` T1 to `source-read` T1-low; backfilled `signature_source: T1` on 145 legacy `ast-grep` entries)
- Provenance: WARN (fixed 4 citation prefixes AST→SRC: SKILL.md:82, :174, :265, references/component-api.md:186; left as WARN: `ServerSettings.parse_cors_origins` line 123 is not its definition (definition lines 117, 121, 124: overloads); node kinds `type_alias` invalid for `LifespanFn`, `PendingTargetStateProvider`, `StableKey` (kind-at: no-match); 36 orphaned entries (member and helper entries outside `exports[]`, carried over); 12 entries have no line to check, among them the `Chunk` and `LLMResolver` entries this repair's apply added with no source location)
- Diff: SKIP (gap-driven: no previous version folder)
- Security: SKIP (SNYK_TOKEN not configured)
- Active link: active_symlink_update: ok (1.0.0)
- Workspace clone: not moved (gap-driven repair at the pinned commit)

### Description Guard
- Restored: false
- Triggering tool: —
- Original description preserved: true
- Notes: —

### Context Snippet
- Regenerated: false
- Triggers fired: —
- Notes: Gap-driven repair: the corrected signatures (topic_as_map, mount_collection_target) and the LlmPairResolver rename sit below the snippet surface, the version is unchanged and no gotcha changed.

## Update Operation — 2026-11-02 (gap-driven, round 2)

**Trigger:** test-report `test-report-oms-cocoindex-20261102T194626Z-f0fcead7.md` (FAIL, hard gate blocked on 1 High; 108 gaps: 0 Critical, 1 High, 3 Medium, 1 Low, 103 Info), via `skf-update-skill --from-test-report --headless` under SKF 4.0.0
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** 5fe4f37a (read as it stands; workspace drift check ok, HEAD == pinned)

### Changes Detected
- Files modified: 0 (source not compared: same pinned commit)
- Files added: 0
- Files deleted: 0
- Exports affected: 4 gaps translated (verified 0, moved 0, missing 0, re-extracted 0, rescoped 0, unknown 2; 2 forwarded: GAP-108 STRUCTURAL_FIX, GAP-106 metadata update)
- Not routed: GAP-105 (brief-scope-stale), 103 Info observations (documented extras, no change)

### Merge Results
- Exports updated: 1 (`Chunk` GAP-006: the citation line under the `Chunk` / `TextPosition` block in `references/resources.md` now names both classes and cites their definition lines `resources/chunk.py:L9` and `:L26`, the lines the map records, instead of the decorator lines L8 / L25; documentation itself unchanged, it matches the source)
- Exports added: 0
- Exports removed: 0
- Exports moved: 0 (`ServerSettings.parse_cors_origins` GAP-107 left unknown: definition lines 117, 121, 124 are two `@overload` stubs and the implementation, so no single line)
- Structural fixes: GAP-108 (split-body, `DropHandle`) fixed in the SKILL.md body at SKILL.md:241, not in `references/component-api.md`: the body comment `# returned by App.drop()` contradicted the pinned source (`App.drop` is `async def drop(self) -> None` at `_internal/app.py:368`; no public method returns `DropHandle`), and the reference already matched the source. The body comment now reads `Awaitable[None]; .stats(), .watch() (AsyncIterator[UpdateSnapshot[None]]). App.drop() itself returns None` (`_internal/app.py:143`-`190`)
- Metadata patch: GAP-106 (barrel counts diverge, `exports_public_api` 140 vs `exports[]` 119) served by the automatic recount, no hand patch: both counts are machine-owned. The recount keeps 140 (about 65 of the names come from the ten `connectors/*/__init__.py` barrels, which `exports[]` lists as one module entry each), so the drift remains
- [MANUAL] sections preserved: 3
- Conflicts resolved: 0

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Validation Summary
- Spec compliance: PASS (skill-check quality score 100/100, 0 errors, 0 warnings, nothing fixed)
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: WARN (fixed nothing: `fix` applied 0 changes; left as WARN: `ServerSettings.parse_cors_origins` line 123 is not its definition (definition lines 117, 121, 124: two `@overload` stubs and the implementation); node kinds `type_alias` invalid for `LifespanFn`, `PendingTargetStateProvider`, `StableKey` (kind-at: no-match); 36 orphaned entries (member and helper entries outside `exports[]`, carried over); 12 entries have no line to check, among them the `Chunk` and `LLMResolver` entries with no source location; 0 citation findings, 141 of 187 skill citations match a map entry)
- Diff: SKIP (gap-driven: no previous version folder)
- Security: SKIP (SNYK_TOKEN not configured)
- Active link: active_symlink_update: ok (1.0.0)
- Workspace clone: not moved (gap-driven repair at the pinned commit)

### Description Guard
- Restored: false
- Triggering tool: —
- Original description preserved: true
- Notes: —

### Context Snippet
- Regenerated: false
- Triggers fired: —
- Notes: Gap-driven repair: the DropHandle comment and the Chunk citation sit below the snippet surface, the version is unchanged and no gotcha changed.

## Update Operation: 2026-12-18

**Trigger:** manual
**Forge Tier:** Deep
**Mode:** normal
**Source commit:** 5fe4f37a → e64f3d6b (1116 added, 331 modified, 25 deleted files)

### Changes Detected
- Files modified: 23
- Files added: 53
- Files deleted: 2
- Exports affected: 235 in changed files (43 modified, 123 new, 52 moved, 1 renamed, 16 deleted), plus 290 new exports in added files and 8 removed with the 2 deleted files

### Merge Results
- Exports updated: 43
- Exports added: 413 (123 in changed files, 290 in added files)
- Exports removed: 8 (`setting.py` and `query_handler.py`: gone from v1.4.0). The 16 other names graded deleted differ only by a module prefix: they stay documented and are recorded under their plain name
- [MANUAL] sections preserved: 3
- Conflicts resolved: 0
- Gotchas restated: 0
- Tier counts rewritten in SKILL.md: none
- After the merge was published: two tables of the internal `_cypher.py` names, which the brief excludes, were removed from `references/connectors-graph.md`, and the checks of merge-write.md §6b were run again
- `source_library` corrected by hand in `provenance-map.json` for 170 entries: 168 new, and 2 earlier ones (`topic_as_map` of kafka, `mount_collection_target` of qdrant), so that each connector, ops and resources entry names its own module group

### Scope and Targeted Re-Extraction
- Authoritative files: 3 candidates: AGENTS.md promoted (it now holds the text the brief tracks through CLAUDE.md, which only imports it), examples/AGENTS.md skipped (user declined), CLAUDE.md already tracked
- Scope reconciliation before detection: 18 paths of drift-report-20261218-225346.md, all covered by the brief's globs (none promoted, skipped or excluded)
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Repairs Applied
- Structural fixes: none
- Metadata patches: none
- Metadata patch outcomes: none
- Reclassified exports: none

### Validation Summary
- Spec compliance: PASS (SKF Skill Check quality score 95/100, 0 errors, 1 warning, nothing fixed: `links.local_markdown_resolves` reads the code span `ContextKey[T](key, *, detect_change=False)` at SKILL.md:150 as a Markdown link; it is none)
- Body split: not needed (SKILL.md is within the body limits)
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: WARN (`fix` corrected 25 citation prefixes, `[SRC:]` to `[AST:]`, in `references/connectors-files.md`, `connectors-graph.md`, `connectors-streams.md` and `connectors-vector.md`; no source line and no node kind needed a fix. Missing: none. Unverified: `CodeAst` at `python/cocoindex/ops/code.py:329`, a deprecated alias of `CodeSource` that a module-level `__getattr__` serves, so no line defines it. Left as WARN: 29 orphaned entries, which are member, helper and package entries outside `exports[]`: `AnyCallable`, `App.drop`, `App.drop_blocking`, `App.update`, `App.update_blocking`, `AsyncCallable`, `ComponentMountHandle.ready`, `EnvironmentBuilder.provide`, `EnvironmentBuilder.provide_async_with`, `EnvironmentBuilder.provide_with`, `EnvironmentBuilder.set_exception_handler`, `LiveComponentOperator.delete`, `LiveComponentOperator.mark_ready`, `LiveComponentOperator.update`, `LiveComponentOperator.update_full`, `Settings.from_env`, `TargetActionSink.from_async_fn`, `TargetActionSink.from_fn`, `TargetHandler.reconcile`, `TargetStateProvider.attachment`, `TargetStateProvider.target_state`, `_FunctionDecorator.__call__`, `_FunctionDecorator.as_async`, `_load_app`, `cocoindex (package)`, `create_core_component_processor`, `fn_ret_deserializer`, `is_live_component_class`, `ops.text.RecursiveSplitter.split`. 12 entries name a package or module, so they have no definition line to check: 10 connector packages, `ops.entity_resolution` and `cocoindex (package)`. The second `Chunk` entry, carried over from the 1.0.0 map without a source file, has nothing to check either. 674 of 1771 skill citations match a map entry)
- Diff: 1 new diagnostic against 1.0.0 (the SKILL.md:150 one above), 0 fixed
- Security: PASS (the built-in checks found nothing in 17 files)
- Active link: active_symlink_update: flipped (1.0.0 -> 1.4.0)
- Workspace clone: not moved, at the user's request; it still holds 5fe4f37a (v1.0.0), so Test Skill stops with workspace-drift until it holds e64f3d6b

### Description Guard
- Restored: false
- Triggering tool: none
- Original description preserved: none
- Notes: none

### Context Snippet
- Regenerated: true
- Triggers fired: version, gotchas
- Notes: The version went from 1.0.0 to 1.4.0 and two of the three prior gotchas no longer hold, so two new ones took their slots; the api and key-types lines still hold.

## Update Operation: 2026-12-19

**Trigger:** test report 20261219T002622Z-d12740c2
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** e64f3d6b (read as it stands)

### Changes Detected
- Files modified: 0
- Files added: 0
- Files deleted: 0
- Exports affected: 3 (`timeout`, `fn`, `logic_tracked`), each verified at its provenance line

### Merge Results
- Exports updated: 2 (`timeout`, `fn`)
- Exports added: 1 (`logic_tracked`, an entry of its own in `references/memoization.md`; the provenance map already held it)
- Exports removed: 0
- [MANUAL] sections preserved: 3
- Conflicts resolved: 0
- Gotchas restated: 0
- Tier counts rewritten in SKILL.md: none
- At the user's instruction: the class citations of the two `FilePath.resolve` blocks moved to the first line after each block, in `references/connectors-files.md` and `references/resources.md` (GAP-003 and GAP-004, which update-skill does not route; their remediations were not applied, since each form is its own class's declaration)

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: resolved_count 0, files_scanned 0, signature_files_scanned 3, exports_matched 0, tier Deep

### Repairs Applied
- Structural fixes: none (GAP-174 and GAP-175 are settled by the rewrite of `timeout` and `fn`)
- Metadata patches: none
- Metadata patch outcomes: none
- Reclassified exports: none

### Validation Summary
- Spec compliance: PASS (SKF Skill Check quality score 95/100, 0 errors, 1 warning, nothing fixed: `links.local_markdown_resolves` reads the code span `ContextKey[T](key, *, detect_change=False)` at SKILL.md:150 as a Markdown link, which is GAP-176, left as it is)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: WARN (no source line, citation prefix or node kind needed a fix. Missing: none. Unverified: `CodeAst` at `python/cocoindex/ops/code.py:329`. Left as WARN: 29 orphaned entries outside `exports[]`: `AnyCallable`, `App.drop`, `App.drop_blocking`, `App.update`, `App.update_blocking`, `AsyncCallable`, `ComponentMountHandle.ready`, `EnvironmentBuilder.provide`, `EnvironmentBuilder.provide_async_with`, `EnvironmentBuilder.provide_with`, `EnvironmentBuilder.set_exception_handler`, `LiveComponentOperator.delete`, `LiveComponentOperator.mark_ready`, `LiveComponentOperator.update`, `LiveComponentOperator.update_full`, `Settings.from_env`, `TargetActionSink.from_async_fn`, `TargetActionSink.from_fn`, `TargetHandler.reconcile`, `TargetStateProvider.attachment`, `TargetStateProvider.target_state`, `_FunctionDecorator.__call__`, `_FunctionDecorator.as_async`, `_load_app`, `cocoindex (package)`, `create_core_component_processor`, `fn_ret_deserializer`, `is_live_component_class`, `ops.text.RecursiveSplitter.split`. 677 of 1779 skill citations match a map entry)
- Diff: SKIP
- Security: PASS (the built-in checks found nothing in 17 files)
- Active link: active_symlink_update: ok (1.4.0)

### Description Guard
- Restored: false
- Triggering tool: none
- Original description preserved: true
- Notes: none

### Context Snippet
- Regenerated: false
- Triggers fired: none
- Notes: The version, the api names, the gotchas line and the section anchors are unchanged, so the snippet still holds.

## Update Operation: 2026-12-19 (second)

**Trigger:** user request of five corrections (REQ-1 to REQ-5), started with `--from-test-report` on test report 20261219T002622Z-d12740c2, whose gaps the operation above repaired; no gap of the report was applied here
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** e64f3d6b (read as it stands)

### Changes Detected
- Files modified: 0
- Files added: 0
- Files deleted: 0
- Exports affected: 3 (`_FunctionDecorator.__call__`, `TargetActionSink`, `use_state`), each verified at its provenance line

### Merge Results
- Exports updated: 3 (`_FunctionDecorator.__call__`: its citation in `references/component-api.md` and its provenance entry's params and return type; `TargetActionSink`: the class's bases and the return types of `from_fn` and `from_async_fn` in `references/target-state.md`; `use_state`: the implementation's signature in `references/component-api.md`)
- Exports added: 0
- Exports removed: 0
- [MANUAL] sections preserved: 3
- Conflicts resolved: 0
- Gotchas restated: 0
- Tier counts rewritten in SKILL.md: none

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: resolved_count 0, files_scanned 0, signature_files_scanned 3, exports_matched 0, tier Deep

### Repairs Applied
- Structural fixes: REQ-4: SKILL.md CLI synopsis: add [--fingerprints] to `cocoindex show` and [--token-path PATH] to `cocoindex auth sign-in` and `auth sign-out`, as references/settings-cli.md gives them (SKILL.md:229)
- Metadata patches: REQ-5: Set the four fields the update to 1.4.0 carried over from 1.0.0: `compatibility` "==1.4.0", `previous_version` "1.0.0", `previous_source_commit` "5fe4f37a526e51516655832ec9814e7ca24ade9a", `update_trigger` "drift report drift-report-20261218-225346.md (CRITICAL, 288 findings)"
- Metadata patch outcomes: REQ-5: `compatibility` applied; `previous_version` applied; `previous_source_commit` applied; `update_trigger` applied
- Reclassified exports: none

### Validation Summary
- Spec compliance: PASS (SKF Skill Check quality score 95/100, 0 errors, 1 warning, nothing fixed: `links.local_markdown_resolves` reads the code span `ContextKey[T](key, *, detect_change=False)` at SKILL.md:150 as a Markdown link, which is GAP-176, left as it is)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: WARN (no source line, citation prefix or node kind needed a fix. Missing: none. Unverified: `CodeAst` at `python/cocoindex/ops/code.py:329`. Left as WARN: 29 orphaned entries outside `exports[]`, the same as in the operation above: `AnyCallable`, `App.drop`, `App.drop_blocking`, `App.update`, `App.update_blocking`, `AsyncCallable`, `ComponentMountHandle.ready`, `EnvironmentBuilder.provide`, `EnvironmentBuilder.provide_async_with`, `EnvironmentBuilder.provide_with`, `EnvironmentBuilder.set_exception_handler`, `LiveComponentOperator.delete`, `LiveComponentOperator.mark_ready`, `LiveComponentOperator.update`, `LiveComponentOperator.update_full`, `Settings.from_env`, `TargetActionSink.from_async_fn`, `TargetActionSink.from_fn`, `TargetHandler.reconcile`, `TargetStateProvider.attachment`, `TargetStateProvider.target_state`, `_FunctionDecorator.__call__`, `_FunctionDecorator.as_async`, `_load_app`, `cocoindex (package)`, `create_core_component_processor`, `fn_ret_deserializer`, `is_live_component_class`, `ops.text.RecursiveSplitter.split`. 678 of 1779 skill citations match a map entry)
- Diff: SKIP
- Security: PASS (the built-in checks found nothing in 17 files)
- Active link: active_symlink_update: ok (1.4.0)

### Description Guard
- Restored: false
- Triggering tool: none
- Original description preserved: true
- Notes: none

### Context Snippet
- Regenerated: false
- Triggers fired: none
- Notes: The version, the api names, the gotchas line and the section anchors are unchanged, so the snippet still holds.

## Update Operation: 2026-12-20

**Trigger:** user request of 34 corrections (30 of text, 4 of metadata.json), started with `--from-test-report` on test report 20261220T025347Z-0b9a84ab, which passed at 99.15%; none of them is a gap of that report, and no gap of the report was applied here
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** e64f3d6b (read as it stands)

### Changes Detected
- Files modified: 0
- Files added: 0
- Files deleted: 0
- Exports affected: 0

### Merge Results
- Exports updated: 0
- Exports added: 0
- Exports removed: 0
- [MANUAL] sections preserved: 3
- Conflicts resolved: 0
- Gotchas restated: 0
- Tier counts rewritten in SKILL.md: none

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Repairs Applied
- Structural fixes (text corrections, each checked against the source at v1.4.0 first):
  - correction-T1 (references/live-components.md:67): rust/core/src/engine/live_component.rs:672-684 reads StateKind::Live only; run on 1.4.0: (None, None), then (None, 'W')
  - correction-T2 (references/live-components.md:64): component_ctx.py:249 raise current_exc; component.rs Err(propagated); docs exception_handlers.mdx:68; run on 1.4.0: KeyError raised
  - correction-T3 (references/live-components.md:45): live_component.py:689-694 awaits update_full with no try; run on 1.4.0: one cycle, then KeyError
  - correction-T4 (references/memoization.md:40): memo_fingerprint.py:698-707 lists both in its own __all__
  - correction-T5a (references/internals.md:3): memo_fingerprint.py:698-707 and connectorkits/fingerprint.py:41-47 list four of them
  - correction-T5b (SKILL.md:176): as T5a
  - correction-T6 (references/component-api.md:258): function.py:1006-1013 and :1595; run on 1.4.0: called outside a component, the body ran twice and no error
  - correction-T7 (references/settings-cli.md:53): gpu_pool.rs detect_num_gpus; cli.py:74; telemetry/mod.rs:101-110
  - correction-T8 (references/target-state.md:3): app.py:432-448; SKILL.md:256 already maps Flow.drop() to app.drop()
  - correction-T9 (references/settings-cli.md:148): connectors/google_drive/_oauth.py:469 runs a loopback HTTPServer during cocoindex auth
  - correction-T10 (references/resources.md:91): pattern_matcher.rs:86-126, :176-190; run on 1.4.0: is_file_included True
  - correction-T11 (references/component-api.md:535): function.py:1127, :1682 set _in_memo_fn for inline calls only; tests/core/test_use_state.py:355; run on 1.4.0
  - correction-C1 (references/connectors-files.md:747): google_docs/_target.py:443 and _internal/context_keys.py:262-263
  - correction-C2 (references/connectors-files.md:261): clean install of cocoindex[azure_blob]==1.4.0: ImportError Unable to create async transport. Please check aiohttp is installed.
  - correction-C3 (references/connectors-vector.md:690): zvec/_target.py:290
  - correction-C4 (references/connectors-vector.md:275): lancedb/_target.py:124
  - correction-C5 (references/connectors-vector.md:277): lancedb/_target.py:319-327
  - correction-C6 (references/connectors-vector.md:133): qdrant/_target.py:774-780, rust/py/src/stable_path.rs:54; run on 1.4.0: a target key of 2**63 and of 2**64 - 1 raises OverflowError
  - correction-C7 (references/connectors.md:44): google_docs/__init__.py exports no other form
  - correction-C8 (references/connectors.md:53): no managed_by in those four packages, one or more in each of the 13 others (counted by this run; the request said 12)
  - correction-C9 (references/connectors.md:54): json.dumps(value, default=str) in each; run on 1.4.0 with sqlite's encoder
  - correction-C10a (references/connectors-sql.md:136): points at C9
  - correction-C10b (references/connectors-sql.md:264): points at C9
  - correction-C10c (references/connectors-sql.md:560): points at C9
  - correction-C10d (references/connectors-sql.md:684): points at C9
  - correction-C10e (references/connectors-vector.md:276): points at C9
  - correction-T12 (SKILL.md:279): rust/core/src/engine/live_component.rs:1021 ensure_mark_ready when process_live returns; run on 1.4.0: a process_live that returns without mark_ready() lets the update end
  - correction-C2b (references/connectors.md:13): as C2
  - correction-C3b (references/connectors-vector.md:690): the citation of bool
  - correction-C4b (references/connectors-vector.md:275): the citation of bool
- Metadata patches:
  - correction-metadata-dependencies: the eight core requirements pyproject.toml of v1.4.0 declares: {"dependencies": ["typing-extensions>=4.12", "click>=8.1.8", "rich>=14.0.0", "python-dotenv>=1.1.0", "watchdog>=7.0.0", "numpy>=1.23.2", "psutil>=7.2.1", "msgspec>=0.19.0"]}
  - correction-metadata-ast_node_count: the 451 exports the recipe runner matched at v1.4.0 (aggregates.exports, full mode, with the brief); 145 was 1.0.0's: {"ast_node_count": 451}
  - correction-metadata-stats.exports_documented_in_array: the length of exports, 412; 115 was 1.0.0's: {"stats.exports_documented_in_array": 412}
  - correction-metadata-stats.documented_surface_components: the names of exports that hold a dot, 24; 36 was 1.0.0's: {"stats.documented_surface_components": 24}
- Metadata patch outcomes: `dependencies` applied; `ast_node_count` applied; `stats.exports_documented_in_array` applied; `stats.documented_surface_components` applied
- Reclassified exports: none

### Validation Summary
- Spec compliance: PASS (SKF Skill Check quality score 95/100, 0 errors, 1 warning, nothing fixed: `links.local_markdown_resolves` reads the code span `ContextKey[T](key, *, detect_change=False)` at SKILL.md:150 as a Markdown link, which is GAP-189, left as it is)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: WARN (no source line, citation prefix or node kind needed a fix. Missing: none. Unverified: `CodeAst` at `python/cocoindex/ops/code.py:329`. Left as WARN: 29 orphaned entries outside `exports[]`, the same as in the operation above: `AnyCallable`, `App.drop`, `App.drop_blocking`, `App.update`, `App.update_blocking`, `AsyncCallable`, `ComponentMountHandle.ready`, `EnvironmentBuilder.provide`, `EnvironmentBuilder.provide_async_with`, `EnvironmentBuilder.provide_with`, `EnvironmentBuilder.set_exception_handler`, `LiveComponentOperator.delete`, `LiveComponentOperator.mark_ready`, `LiveComponentOperator.update`, `LiveComponentOperator.update_full`, `Settings.from_env`, `TargetActionSink.from_async_fn`, `TargetActionSink.from_fn`, `TargetHandler.reconcile`, `TargetStateProvider.attachment`, `TargetStateProvider.target_state`, `_FunctionDecorator.__call__`, `_FunctionDecorator.as_async`, `_load_app`, `cocoindex (package)`, `create_core_component_processor`, `fn_ret_deserializer`, `is_live_component_class`, `ops.text.RecursiveSplitter.split`)
- Diff: SKIP
- Security: PASS (the built-in checks found nothing in 17 files)
- Active link: active_symlink_update: ok (1.4.0)

### Description Guard
- Restored: false
- Triggering tool: none
- Original description preserved: true
- Notes: none

### Context Snippet
- Regenerated: false
- Triggers fired: none
- Notes: The version, the api names, the gotchas line and the section anchors are unchanged. The live component gotcha keeps its wording, since SKILL.md:279 still states its main claim.

## Update Operation: 2026-12-20

**Trigger:** user request of 15 text corrections (14 in references/, 1 in context-snippet.md), started with `--from-test-report` on test report 20261220T025347Z-0b9a84ab, which passed at 99.15%; none of them is a gap of that report, and no gap of the report was applied here
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** e64f3d6b (read as it stands)

### Changes Detected
- Files modified: 0
- Files added: 0
- Files deleted: 0
- Exports affected: 0

### Merge Results
- Exports updated: 0
- Exports added: 0
- Exports removed: 0
- [MANUAL] sections preserved: 3
- Conflicts resolved: 0
- Gotchas restated: 0
- Tier counts rewritten in SKILL.md: none

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Repairs Applied
- Structural fixes (text corrections, each checked against the source at v1.4.0 first, the behaviour claims by running cocoindex 1.4.0):
  - correction-U1 (references/live-components.md:64): component_ctx.py:387; run: handler around the mount gets 'pass' and never the child's failure, a handler inside process() gets it
  - correction-U3a (references/live-components.md:45): live_component.py:660, :694; run with a failing sink: logged, next cycle ran
  - correction-U3b (references/live-components.md:45): run: first cycle: KeyError out of the update; later cycle: update(live=True) returned None
  - correction-U7 (references/component-api.md:496): component_ctx.py:387-392: a component's own context starts from env.exception_handler; run: direct, through a function and mount_each are covered, a child of a mounted or use_mount component is not, the environment's handler gets it
  - correction-U2a (references/connectors.md:55): valkey is one more: valkey/_target.py:384
  - correction-U2b (references/connectors.md:55): valkey/_target.py:384 fields[k] = str(v)
  - correction-U4a (references/connectors-vector.md:133): the bare ** is Markdown bold
  - correction-U4b (references/connectors-vector.md:133): as U4a
  - correction-U4c (references/connectors-vector.md:133): the i64 a key is kept in
  - correction-U8 (references/connectors-vector.md:275): run on 1.4.0: the mapping holds np.int8 to np.int64, np.uint8 to np.uint64 and np.float16 to np.float64; np.bool_, np.longlong, np.ulonglong and np.longdouble become JSON text. The user made the text exact during the run
  - correction-U5 (references/internals.md:3): function.py:2194, :2318 are methods; CodeAst is served by a module __getattr__
  - correction-U6 (references/resources.md:90): run: included_patterns=['*.md'] returns r.md, sub/a.md and a/b/c.md
  - correction-U9 (references/target-state.md:3): app.drop(), named just before, is in app.py
  - correction-U5b (references/internals.md:3): as U5
- Metadata patches: none
- Metadata patch outcomes: none
- Reclassified exports: none

### Validation Summary
- Spec compliance: PASS (SKF Skill Check quality score 95/100, 0 errors, 1 warning, nothing fixed: `links.local_markdown_resolves` reads the code span `ContextKey[T](key, *, detect_change=False)` at SKILL.md:150 as a Markdown link, which is GAP-189, left as it is)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: WARN (no source line, citation prefix or node kind needed a fix. Missing: none. Unverified: `CodeAst` at `python/cocoindex/ops/code.py:329`. Left as WARN: 29 orphaned entries outside `exports[]`, as before this run: `AnyCallable`, `App.drop`, `App.drop_blocking`, `App.update`, `App.update_blocking`, `AsyncCallable`, `ComponentMountHandle.ready`, `EnvironmentBuilder.provide`, `EnvironmentBuilder.provide_async_with`, `EnvironmentBuilder.provide_with`, `EnvironmentBuilder.set_exception_handler`, `LiveComponentOperator.delete`, `LiveComponentOperator.mark_ready`, `LiveComponentOperator.update`, `LiveComponentOperator.update_full`, `Settings.from_env`, `TargetActionSink.from_async_fn`, `TargetActionSink.from_fn`, `TargetHandler.reconcile`, `TargetStateProvider.attachment`, `TargetStateProvider.target_state`, `_FunctionDecorator.__call__`, `_FunctionDecorator.as_async`, `_load_app`, `cocoindex (package)`, `create_core_component_processor`, `fn_ret_deserializer`, `is_live_component_class`, `ops.text.RecursiveSplitter.split`)
- Diff: SKIP
- Security: PASS (the built-in checks found nothing in 17 files)
- Active link: active_symlink_update: ok (1.4.0)

### Description Guard
- Restored: false
- Triggering tool: none
- Original description preserved: true
- Notes: none

### Context Snippet
- Regenerated: true
- Triggers fired: gotchas (at the user's request, correction-U10; by write.md section 5 alone no trigger fires, since the old wording's main claim still stands in SKILL.md)
- Notes: Only the third pitfall of the gotchas line changed, to the wording SKILL.md:279 gives; the version, the api names and the section anchors are unchanged.

## Update Operation: 2026-12-20 (second)

**Trigger:** user request of 2 text corrections (both in references/), started with `--from-test-report` on test report 20261220T025347Z-0b9a84ab, which passed at 99.15%; neither is a gap of that report, and no gap of the report was applied here
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** e64f3d6b (read as it stands)

### Changes Detected
- Files modified: 0
- Files added: 0
- Files deleted: 0
- Exports affected: 0

### Merge Results
- Exports updated: 0
- Exports added: 0
- Exports removed: 0
- [MANUAL] sections preserved: 3
- Conflicts resolved: 0
- Gotchas restated: 0
- Tier counts rewritten in SKILL.md: none

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Repairs Applied
- Structural fixes (text corrections, each checked against the source at v1.4.0 first and by running cocoindex 1.4.0):
  - correction-W1 (references/component-api.md:496): live_component.rs:1027 and :1030; run: raised before `mark_ready()`, the error comes out of the update and no handler is called; raised after it, the engine logs "process_live failed after mark_ready", no handler is called and the update ends normally
  - correction-W2 (references/resources.md:90): file.py:237 names `*.py`, not `*.md`; run: `included_patterns=["*.py"]` matches d/e/a.py as well as a.py
- Metadata patches: none
- Metadata patch outcomes: none
- Reclassified exports: none

### Validation Summary
- Spec compliance: PASS (SKF Skill Check quality score 95/100, 0 errors, 1 warning, nothing fixed: `links.local_markdown_resolves` reads the code span `ContextKey[T](key, *, detect_change=False)` at SKILL.md:150 as a Markdown link, which is GAP-189, left as it is)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: WARN (no source line, citation prefix or node kind needed a fix. Missing: none. Unverified: `CodeAst` at `python/cocoindex/ops/code.py:329`. Left as WARN: 29 orphaned entries outside `exports[]`, as before this run: `AnyCallable`, `App.drop`, `App.drop_blocking`, `App.update`, `App.update_blocking`, `AsyncCallable`, `ComponentMountHandle.ready`, `EnvironmentBuilder.provide`, `EnvironmentBuilder.provide_async_with`, `EnvironmentBuilder.provide_with`, `EnvironmentBuilder.set_exception_handler`, `LiveComponentOperator.delete`, `LiveComponentOperator.mark_ready`, `LiveComponentOperator.update`, `LiveComponentOperator.update_full`, `Settings.from_env`, `TargetActionSink.from_async_fn`, `TargetActionSink.from_fn`, `TargetHandler.reconcile`, `TargetStateProvider.attachment`, `TargetStateProvider.target_state`, `_FunctionDecorator.__call__`, `_FunctionDecorator.as_async`, `_load_app`, `cocoindex (package)`, `create_core_component_processor`, `fn_ret_deserializer`, `is_live_component_class`, `ops.text.RecursiveSplitter.split`)
- Diff: SKIP
- Security: PASS (the built-in checks found nothing in 17 files)
- Active link: active_symlink_update: ok (1.4.0)

### Description Guard
- Restored: false
- Triggering tool: none
- Original description preserved: none
- Notes: none

### Context Snippet
- Regenerated: false
- Triggers fired: none
- Notes: The version, the api names, the gotchas line and the section anchors are unchanged.
