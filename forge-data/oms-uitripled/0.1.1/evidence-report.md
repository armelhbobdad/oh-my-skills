# Evidence Report: oms-uitripled

**Generated:** 2026-04-11
**Forge Tier:** Deep
**Source:** https://github.com/moumen-soliman/uitripled @ a5ffb45be05335d2c547436664cfbfb8c22d04df (master HEAD)

## Tool Versions
- ast-grep: 0.42.0
- QMD: 2.0.1
- SKF: 1.0.0

## Extraction Summary
- Files scanned: ~250 (232 react-shadcn tsx/ts + 6 utils + 3 CLI + registry.json + 2 llms docs + READMEs)
- Exports found: 22 documented public-API entries (providers, hooks, utils, CLI surface, registry schema, 171 component catalog items)
- Confidence: T1=20, T1-low=2, T2=2, T3=0
- Registry items extracted: 171 (react-shadcn only; 88 baseui + 19 carbon excluded per brief)
- Registry content hash: `a51b64916a74283b364f5fe1b59aacd36a33134d6431565b3e2df732bff9f540` — **matches brief exactly, identity verified**
- Source commit: `a5ffb45be05335d2c547436664cfbfb8c22d04df` — **matches brief's `target_commit` exactly**
- Version reconciliation: `@uitripled/react-shadcn@0.1.0` matches brief `version: 0.1.0`. `uitripled` CLI is a separate package at `1.1.0` — noted in Overview but not conflated with skill version.

## Source Resolution
- Strategy: Workspace clone (`~/.skf/workspace/repos/github.com/moumen-soliman/uitripled/`)
- First-time clone (workspace root was created for this skill)
- HEAD verified against brief `target_commit` — identical
- CCC indexing deliberately skipped: highly targeted include patterns (~20 paths) made pre-ranking unnecessary. Same rationale as oms-cognee.

## Brief Deltas — Extraction Findings

1. **`registry:ui` type not mentioned in brief.** 20 entries globally (19 react-shadcn, 1 react-carbon) use `type: "registry:ui"` — leaf primitives. Promoted to the reference tier alongside `registry:component` in SKILL.md Component Catalog. Brief only named `registry:page`, `registry:block`, `registry:component` as tier classifiers.

2. **`apps/docs/components/demos/**` directory does not exist.** The brief's `notes` claimed this path held "validated compositions that teach the agent how real pages assemble registry items" and included it via `demo_patterns`. Only `apps/docs/app/**/page.tsx|mdx` (8 files) exist, and most are thin Next.js shells importing from `@/components/home/...` — they do NOT directly reference uitripled registry items. The brief's claim is speculative; treated as aspirational rather than factual.

3. **Authoritative CLI install path differs from brief.** Brief stated `uitripled add <name>` CLI is the primary API surface. In reality the project's own AI-optimized docs (`apps/docs/public/llms.txt`, 389 lines; `apps/docs/public/llms-full.txt`, 36908 lines, written by the maintainer specifically for AI assistants per issue #7 / PR #8) standardize on `npx shadcn@latest add @uitripled/<name>`. This is used across every one of the 171 entries documented in llms-full.txt. The standalone `uitripled` CLI still works but is not the documented-for-AI path. SKILL.md leads with the shadcn path and documents both.

4. **Subpath imports are first-class, not a fallback.** Brief stated subpath imports are "preview/fallback." In the workspace `apps/docs/` site, 28+ files actively use `@uitripled/react-shadcn/ui/button`, `.../ui/card`, etc. These are the primary reference pattern for direct workspace consumers. Brief's warning about barrel imports (via empty `src/index.ts`) stands and was verified — `src/index.ts:L2` is `export {};`.

5. **Upstream shadcn/ui resolution.** `registryDependencies` references `button` (95×) and `card` (5×) which are NOT uitripled registry items. They resolve against the upstream shadcn/ui registry when installed via `npx shadcn@latest add`. This is a composition mechanic the brief did not call out.

6. **Universal npm dependencies.** All 171 react-shadcn items declare `framer-motion` + `react` as dependencies in `registry.json`. Peer deps in `packages/components/react-shadcn/package.json`: React 19, React-DOM 19, Next.js 16. This is the stack requirement floor.

## Decision: Promoting `apps/docs/public/llms.txt` back into scope

The brief excluded `apps/docs/public/**` to filter noise. However, `llms.txt` and `llms-full.txt` in that directory are **project-authored AI documentation** — created by the maintainer (PR #8 on 2026-03-20) specifically in response to a user request (issue #7: "Add /llms.txt for AI coding assistants"). These files are the most authoritative install/usage reference for AI agents like this skill's consumers.

**Decision:** Promoted back into scope as T1 in-source evidence and indexed into QMD collection `oms-uitripled-docs` (2 files, 423 embeddings) for audit/update workflows. Cited in SKILL.md with `[SRC:apps/docs/public/llms.txt:...]` and `[SRC:apps/docs/public/llms-full.txt:...]` citations. Evidence: issue #7 + PR #8 establish intent and provenance.

## Enrichment Findings (Deep tier QMD)

Collections consulted: `oms-uitripled-temporal` (3 docs, 3 chunks), `oms-uitripled-docs` (2 docs, 423 chunks).

- **T2-past for CLI install path:** QMD search surfaced issue #7 + PR #8 establishing `npx shadcn@latest add @uitripled/<name>` as the authoritative AI install path. Cited as `[QMD:oms-uitripled-temporal:prs.md]` in SKILL.md Section 4b.
- **T2-past for copy-paste distribution model:** llms.txt explicitly states "Copy-paste components — not an installable npm package." Used to reinforce the brief's `src/index.ts` empty-by-design warning.
- **T2-past for stack requirements:** llms.txt lines 9-10 authoritatively name React 19, Next.js 16, TypeScript, Tailwind CSS 4, Framer Motion.

Targeted function searches: provider functions had no temporal signal (young project — 1 issue, 5 PRs, 0 releases). Enrichment annotations are deliberate rather than comprehensive.

## Validation Results
- Schema: PASS (quality score: 100/100, skill-check 2-pass)
- Frontmatter: PASS
- Body: PASS — Tier 2 sections kept inline as short pointers after tessl [A] structural trims. Final SKILL.md: 198 lines (under 300-line Tier 1 target and 500-line max).
- Security: SKIPPED — SNYK_TOKEN not configured (optional).
- Content Quality (tessl): PASS (Review Score 89%, Description 100%, Content 73%)
- Metadata: PASS (22 provenance entries cross-checked against extraction inventory)

## Quality Score Breakdown
- Frontmatter (30%): 30 | Description (30%): 30 | Body (20%): 20 | Links (10%): 10 | File (10%): 10

## tessl Judge Breakdown
- **Description** — specificity 3/3, trigger_term_quality 3/3, completeness 3/3, distinctiveness_conflict_risk 3/3
- **Content** — conciseness 2/3, actionability 3/3, workflow_clarity 2/3, progressive_disclosure 3/3

## Auto-Fixed Issues
- `skill-check --fix` renamed `name: oms-uitripled` → `oms-uitripled-skill` to match the staging directory name. Restored to `oms-uitripled` after the staging directory was renamed to match the final skill name.
- tessl initial run rejected angle-bracket placeholders (`<name>`) in the description as XML tags. Rewrote to use `COMPONENT_ID` plaintext instead — semantic meaning preserved.
- tessl [A] Apply fixes: trimmed Key Types section (removed the long legacy `Component` table and the full `NativeHoverCardProps` table — both preserved in `references/types.md`/`references/setup.md`). Trimmed `## Full API Reference`, `## Full Type Definitions`, `## Full Integration Patterns` to short pointer paragraphs since full detail lives in reference files. SKILL.md dropped from 341 → 198 lines. Content Score rose 50% → 73%, Review Score 80% → 89%.

## tessl Suggestions — Dismissed (per step-06 expected behavior)
- **"Add validation checkpoints to workflows"** (both runs): Dismissed — semantic suggestion that would introduce content not verified from source. No `verify installation` logic exists in uitripled source to cite.
- **"Remove inline source citations `[SRC:...]`/`[AST:...]`/`[QMD:...]`"** (both runs): Dismissed — conflicts with SKF zero-hallucination policy. Citations are mandatory provenance.
- **"Remove Architecture at a Glance"** (first run): Dismissed — required Tier 1 section per `assets/skill-sections.md`.
- **"Move Full API Reference to references"** (first run): Partially honored — SKILL.md now points to references/ for API details while the Tier 2 `## Full` headings remain inline as stubs for split-body compatibility.

## Remaining Warnings
- `registry:ui` type (20 entries) was not in the brief's tiering rule — documented as reference-tier alongside `registry:component`. Brief update recommended so future re-forges treat it consistently.
- Brief's `apps/docs/components/demos/**` glob matches zero files at commit `a5ffb45`. Can be removed on next brief update.
- Brief version `0.1.0` aligns only with `@uitripled/react-shadcn`. The standalone `uitripled` CLI package is at `1.1.0` — consumers should understand these are independent packages. Documented in SKILL.md Overview.
- `packages/components/react-shadcn/CHANGELOG.md` and root `CHANGELOG.md` do not exist (no `.changeset/` directory either). Release trail is thin — update-skill should diff against `source_commit`, not against a changelog.
- **Staging-directory name check friction:** `skill-check` enforces `frontmatter.name_matches_directory`, so the create-skill staging suffix convention (`_bmad-output/{name}-skill/`) is incompatible with strict validation. Worked around by renaming the staging dir to `_bmad-output/oms-uitripled/`. Consider updating create-skill step-05/step-07 to use the unsuffixed staging path, or passing a directory override to skill-check.

## Update Operation — 2026-04-11T11:33:03Z

**Trigger:** manual (`/skf-update-skill @forge-data/oms-uitripled/0.1.0/test-report-oms-uitripled.md`)
**Forge Tier:** Deep
**Mode:** incremental-gap-driven (source at `a5ffb45` unchanged; test report findings drove the change manifest)

### Gaps Addressed

| Gap | Severity | Symbol / Target | Fix |
|-----|----------|-----------------|-----|
| GAP-001 | High | `initializeCells` | Params `(rows, cols)` → `(cols, rows)` in `references/utils.md:63` + provenance-map |
| GAP-002 | High | `getCellKey` | Params `(cell: GridCell)` → `(row: number, col: number)` |
| GAP-003 | High | `isCellInSelection` | Params `(cell, sel)` → `(row, col, selectedCells)` |
| GAP-004 | Medium | Section 4b | Removed `## Migration & Deprecation Warnings` (no T2-future annotations); relocated CLI path rationale into `## CLI` as "Preferred path rationale" note |
| GAP-005 | Medium | Landing Builder helpers | Added `createPage`, `extractSavedPages`, `countSavedProjectComponents` to `references/utils.md` + provenance-map |
| GAP-006 | Low | `UILibrary` Key Types | Widened to full 4-member union `"shadcnui"\|"baseui"\|"carbon"\|"react"` with runtime-subset note |

**Not addressed (advisory, out of scope):**
- GAP-007 (Low) — Component Catalog category counts AST re-aggregation deferred to future update-skill run
- GAP-008 (Info) — Discovery testing is a pre-export task, not a doc repair

### Changes Detected (gap-derived manifest)

- Files modified: 2 (`SKILL.md`, `references/utils.md`)
- Files added: 0
- Files deleted: 0
- Exports affected: 6 (3 signature fixes + 3 new)
- Structural sections removed: 1 (`## Migration & Deprecation Warnings`)

### Merge Results

- Exports updated (signature): 3
- Exports added (docs + provenance): 3
- Exports removed: 0
- [MANUAL] sections preserved: 4 (`additional-notes-quickstart`, `additional-notes-catalog`, `additional-notes-api`, `additional-notes-reference`)
- Conflicts resolved: 0 (clean merge — none of the fixes intersected a [MANUAL] block)

### Validation Summary

- Spec compliance: PENDING (deferred to step-06 §7 post-write)
- [MANUAL] integrity: PASS (4/4 markers byte-identical post-merge)
- Confidence tiers: PASS (all changes T1, source-read verified against live tree)
- Provenance: PASS (citations spot-checked against `packages/utils/src/grid-utils.ts` and `packages/utils/src/builder-utils.ts`)

### Per-export Verification Record

| Export | Provenance citation | Verification | Signature source |
|--------|---------------------|--------------|------------------|
| `initializeCells` | `packages/utils/src/grid-utils.ts:76` | verified | T1 (source-read) |
| `getCellKey` | `packages/utils/src/grid-utils.ts:101` | verified | T1 (source-read) |
| `isCellInSelection` | `packages/utils/src/grid-utils.ts:106` | verified | T1 (source-read) |
| `createPage` | `packages/utils/src/builder-utils.ts:33` | new (was unknown) | T1 (source-read) |
| `extractSavedPages` | `packages/utils/src/builder-utils.ts:52` | new (was unknown) | T1 (source-read) |
| `countSavedProjectComponents` | `packages/utils/src/builder-utils.ts:70` | new (was unknown) | T1 (source-read) |

### Root Cause

All 6 findings trace to extraction bugs during the original `skf-create-skill` run, not to source drift. The `source-read` extraction of `grid-utils.ts` captured `(rows, cols)` order and single-cell argument forms that do not exist in source. The `builder-utils.ts` extraction ran only on `sanitizeSlug` and `generateUniqueSlug` and stopped before reaching the page-management helpers below line 14. Both are systemic gaps in the create-skill extraction pattern, not post-compile drift.

**Recommendation for create-skill improvement:** the `builder-utils.ts` extraction pattern should iterate every top-level `export function`/`export const` in the file rather than matching by known names from the brief. The `grid-utils.ts` parameter-order bug suggests the extraction read the JSDoc preamble ("Convert cells into grid") and inferred types rather than reading the actual `(cols: number, rows: number)` arrow-function signature; future runs should AST-extract the parameter list, not the prose.

### Description Guard

- Restored: false
- Triggering tool: —
- Original description preserved: true (no SKILL.md frontmatter touch in this run)
- Notes: —

## Update Operation — 2026-11-02T19:35:59Z

**Trigger:** manual (gap-driven, `--from-test-report --headless`), test report `test-report-oms-uitripled-20261102T190559Z-00c1915d.md` (FAIL, hard gate on 1 Critical)
**Forge Tier:** Deep
**Mode:** gap-driven (SKF 4.0.0)
**Source commit:** a5ffb45b (read as it stands; workspace HEAD verified at the pinned commit)

### Changes Detected
- Files modified: 0 (gap-driven: no source drift detection)
- Files added: 0
- Files deleted: 0
- Exports affected: 291 (293 gaps translated, 10 not routed)

### Merge Results
- Exports updated: 2 (`getGapSliderIndex` param `value` → `gapValue`, GAP-001; `RegistryItemType` reworded as the registry.json `type` field values, GAP-287)
- Exports added: 285 (GAP-002 to GAP-286: 255 component, primitive and data exports, 30 props types)
- Exports removed: 0
- Exports moved: 4 (`Component` L25→L24, `ThemeProvider` L17→L18, `UILibraryProvider` L32→L31, `useTheme` L37→L35; GAP-295 to GAP-298)
- Structural fix: `fetchComponent` usage example and the `add` / `fetchComponent` signatures at references/catalog.md (GAP-299)
- Metadata patch: GAP-293 counts reconciled by the automatic recount (311 documented = 311 provenance entries = 311 confidence total)
- New reference files: references/ui-primitives.md, references/native-components.md, references/motion-components.md, references/blocks-and-sections.md
- [MANUAL] sections preserved: 4
- Conflicts resolved: 0

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Validation Summary
- Spec compliance: PASS (skill-check quality score 100/100, 0 errors, 0 warnings, nothing to fix)
- [MANUAL] integrity: PASS
- Confidence tiers: WARN (relabeled to their `source-read` labels: `createPage`, `extractSavedPages`, `countSavedProjectComponents`, `initializeCells`, `getCellKey`, `isCellInSelection` T1 → T1-low; `useTheme` ast_node_type cleared)
- Provenance: WARN (fixed 20 citation prefixes and 18 node kinds, all `export_statement` via kind-at; re-run: 0 missing, 0 stale, 0 citation and 0 node-kind findings. WARN: 14 orphaned entries, in the map and not in `exports[]`, the same 14 before this run: Component, ComponentCategory, THEME_STORAGE_KEY, ThemeMode, UILibrary, countSavedProjectComponents, createPage, extractSavedPages, fetchComponent, getCellKey, getGapSliderIndex, getGapValueFromIndex, initializeCells, isCellInSelection. WARN: `RegistryItemType` holds an entry with no source line, the GAP-287 stale-documentation export the source does not define. WARN: the `getGapSliderIndex` entry keeps `params: [value: number]`, as a verified entry is not rewritten)
- Diff: SKIP
- Security: SKIP (SNYK_TOKEN not configured)

### Description Guard
- Restored: false
- Triggering tool: —
- Original description preserved: —
- Notes: —

### Context Snippet
- Regenerated: false
- Triggers fired: —
- Notes: Gap-driven repair — the headline API (providers and utils), the version and the gotchas did not change.

### Active Link
- active_symlink_update: ok (0.1.0)
- Workspace clone: not moved (gap-driven repair at the pinned commit)

## Update Operation: 2026-12-16

**Trigger:** test report 20261216T115004Z-159143e1
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** a5ffb45b (read as it stands)

### Changes Detected
- Files modified: 0
- Files added: 0
- Files deleted: 0
- Exports affected: 8

### Merge Results
- Exports updated: 0
- Exports added: 8
- Exports removed: 0
- [MANUAL] sections preserved: 4
- Conflicts resolved: 0
- Gotchas restated: 0

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: {"resolved_count": 0, "files_scanned": 0, "signature_files_scanned": 5, "exports_matched": 0, "tier": "Deep"}

### Repairs Applied
- Structural fixes: none
- Metadata patches: none
- Metadata patch outcomes: none
- Reclassified exports: none

### Validation Summary
- Spec compliance: PASS (quality score 100/100, 0 errors, 0 warnings; `--fix` changed nothing)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: WARN (fix applied nothing and relabeled no node kind; re-run: 0 missing, 0 stale, 0 citation and 0 node-kind findings, 321 citations and 10 node kinds checked against the pinned tree. WARN: 18 orphaned entries, in the map and not in `exports[]`: Component, ComponentCategory, GridCell, HeroSection, NativeHoverCard, NativeHoverCardProps, THEME_STORAGE_KEY, ThemeMode, UILibrary, countSavedProjectComponents, createPage, extractSavedPages, fetchComponent, getCellKey, getGapSliderIndex, getGapValueFromIndex, initializeCells, isCellInSelection)
- Diff: SKIP
- Security: PASS (the built-in checks found nothing in 12 files)

### Description Guard
- Restored: false
- Triggering tool: —
- Original description preserved: —
- Notes: —

### Context Snippet
- Regenerated: false
- Triggers fired: —
- Notes: Gap-driven repair: the prior api names all remain exported, the version is unchanged, gotchas resolve returned the prior line with nothing dropped, and the quick-start and key-types anchors still resolve in SKILL.md.

### Active Link
- active_symlink_update: ok (0.1.0)
- Workspace clone: not moved (gap-driven repair at the pinned commit)

## Update Operation: 2026-12-16T15:15:42Z

**Trigger:** manual
**Forge Tier:** Deep
**Mode:** normal
**Source commit:** a5ffb45b → 05d18376 (108 added, 237 modified, 0 deleted files)

### Changes Detected
- Files modified: 41
- Files added: 5
- Files deleted: 0
- Exports affected: 51

### Merge Results
- Exports updated: 7
- Exports added: 6
- Exports removed: 0
- [MANUAL] sections preserved: 4
- Conflicts resolved: 0
- Gotchas restated: 0

### Scope and Targeted Re-Extraction
- Authoritative files: {"candidates": 2, "promoted": 0, "skipped": 2, "deferred": 0, "pre_decided": 0, "already_tracked": 0, "decisions": [{"path": "apps/docs/public/llms.txt", "action": "skipped", "heuristic": "llms.txt", "reason": "not public API (the lane takes in only public API the package exports); the brief also excludes apps/docs/public/**, so a promotion would not take effect."}, {"path": "apps/docs/public/llms-full.txt", "action": "skipped", "heuristic": "llms-full.txt", "reason": "not public API (the lane takes in only public API the package exports); the brief also excludes apps/docs/public/**, so a promotion would not take effect."}]}
- Scope reconciliation before detection: {"drift_report": "/home/armel/Projects/OSS/oms-wt-w6/forge-data/oms-uitripled/0.1.0/drift-report-20261216-182621.md", "candidates": 26, "promoted": 2, "skipped": 24, "deferred": 0, "pre_decided": 0, "decisions": [{"path": "packages/components/react-shadcn/src/components/native/demo/native-action-dropdown-demo.tsx", "action": "skipped", "evidence": "exports `NativeActionDropdownDemo` through `packages/components/react-shadcn/src/components/native/demo/native-action-dropdown-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-avatar-expand-demo.tsx", "action": "skipped", "evidence": "exports `NativeAvatarExpandDefault`, `NativeAvatarExpandDemo`, `NativeAvatarExpandExtraLarge`, `NativeAvatarExpandLarge`, `NativeAvatarExpandNoImage`, `NativeAvatarExpandSmall` through `packages/components/react-shadcn/src/components/native/demo/native-avatar-expand-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-avatar-with-name-demo.tsx", "action": "skipped", "evidence": "exports `NativeAvatarWithNameDefault`, `NativeAvatarWithNameDemo`, `NativeAvatarWithNameLarge`, `NativeAvatarWithNameLeft`, `NativeAvatarWithNameNoImage`, `NativeAvatarWithNameRight`, `NativeAvatarWithNameSmall`, `NativeAvatarWithNameTop` through `packages/components/react-shadcn/src/components/native/demo/native-avatar-with-name-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-button-demo.tsx", "action": "skipped", "evidence": "exports `NativeButtonDefault`, `NativeButtonDisabled`, `NativeButtonGlow`, `NativeButtonLoading`, `NativeButtonOutline` through `packages/components/react-shadcn/src/components/native/demo/native-button-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-delete-demo.tsx", "action": "skipped", "evidence": "exports `NativeDeleteCustomText`, `NativeDeleteDefault`, `NativeDeleteDemo`, `NativeDeleteDisabled`, `NativeDeleteLarge`, `NativeDeleteNoIcon`, `NativeDeleteSmall` through `packages/components/react-shadcn/src/components/native/demo/native-delete-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-dialog-demo.tsx", "action": "skipped", "evidence": "exports `NativeDialogDemo` through `packages/components/react-shadcn/src/components/native/demo/native-dialog-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-hover-card-demo.tsx", "action": "skipped", "evidence": "exports `NativeHoverCardBordered`, `NativeHoverCardCustomButton`, `NativeHoverCardCustomButtonText`, `NativeHoverCardDefault`, `NativeHoverCardDemo`, `NativeHoverCardExtraLarge`, `NativeHoverCardGlass`, `NativeHoverCardLarge`, `NativeHoverCardMinimal`, `NativeHoverCardNoDescription`, `NativeHoverCardNoUsername`, `NativeHoverCardSmall`, `NativeHoverCardWithFallback` through `packages/components/react-shadcn/src/components/native/demo/native-hover-card-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-image-checkbox-demo.tsx", "action": "skipped", "evidence": "exports `NativeImageCheckboxDefault`, `NativeImageCheckboxDemo`, `NativeImageCheckboxExtraLarge`, `NativeImageCheckboxGrid`, `NativeImageCheckboxLarge`, `NativeImageCheckboxSelected`, `NativeImageCheckboxSmall` through `packages/components/react-shadcn/src/components/native/demo/native-image-checkbox-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-likes-counter-demo.tsx", "action": "skipped", "evidence": "exports `NativeLikesCounterDefault`, `NativeLikesCounterDemo`, `NativeLikesCounterGhost`, `NativeLikesCounterInteractive`, `NativeLikesCounterOutline`, `NativeLikesCounterSizes`, `NativeLikesCounterSubtle` through `packages/components/react-shadcn/src/components/native/demo/native-likes-counter-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-liquid-button-demo.tsx", "action": "skipped", "evidence": "exports `NativeLiquidButtonCustomColor`, `NativeLiquidButtonDefault`, `NativeLiquidButtonDemo`, `NativeLiquidButtonError`, `NativeLiquidButtonGlow`, `NativeLiquidButtonGradient`, `NativeLiquidButtonLoading`, `NativeLiquidButtonSizes`, `NativeLiquidButtonSuccess`, `NativeLiquidButtonVariants`, `NativeLiquidButtonWave`, `NativeLiquidButtonWithProgress` through `packages/components/react-shadcn/src/components/native/demo/native-liquid-button-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-magnetic-demo.tsx", "action": "skipped", "evidence": "exports `NativeMagneticDefault`, `NativeMagneticDemo`, `NativeMagneticLink`, `NativeMagneticStrong` through `packages/components/react-shadcn/src/components/native/demo/native-magnetic-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-marquee-demo.tsx", "action": "skipped", "evidence": "exports `NativeMarqueeDemo`, `NativeMarqueeVertical` through `packages/components/react-shadcn/src/components/native/demo/native-marquee-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-morphing-button-demo.tsx", "action": "skipped", "evidence": "exports `NativeMorphingButtonCustomIcon`, `NativeMorphingButtonDefault`, `NativeMorphingButtonDemo` through `packages/components/react-shadcn/src/components/native/demo/native-morphing-button-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-nested-list-demo.tsx", "action": "skipped", "evidence": "exports `NativeNestedListDemo` through `packages/components/react-shadcn/src/components/native/demo/native-nested-list-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-notch-demo.tsx", "action": "skipped", "evidence": "exports `NativeNotchDefault`, `NativeNotchLeftAlign`, `NativeNotchRelative` through `packages/components/react-shadcn/src/components/native/demo/native-notch-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-notification-bell-demo.tsx", "action": "skipped", "evidence": "exports `NativeNotificationBellCustomIcon`, `NativeNotificationBellDefault`, `NativeNotificationBellDemo`, `NativeNotificationBellEmpty` through `packages/components/react-shadcn/src/components/native/demo/native-notification-bell-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-profile-notch-demo.tsx", "action": "skipped", "evidence": "exports `NativeProfileNotchDefault`, `NativeProfileNotchOverlay` through `packages/components/react-shadcn/src/components/native/demo/native-profile-notch-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-start-now-demo.tsx", "action": "skipped", "evidence": "exports `NativeStartNowCustomLabels`, `NativeStartNowDefault`, `NativeStartNowDemo`, `NativeStartNowDisabled`, `NativeStartNowGradient`, `NativeStartNowHeartIcon`, `NativeStartNowLarge`, `NativeStartNowNoSparkles`, `NativeStartNowOutline`, `NativeStartNowRocketIcon`, `NativeStartNowSmall`, `NativeStartNowSolid`, `NativeStartNowStarIcon`, `NativeStartNowZapIcon` through `packages/components/react-shadcn/src/components/native/demo/native-start-now-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-tabs-demo.tsx", "action": "skipped", "evidence": "exports `NativeTabsDemo` through `packages/components/react-shadcn/src/components/native/demo/native-tabs-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-tooltip-demo.tsx", "action": "skipped", "evidence": "exports `NativeTooltipBlur`, `NativeTooltipDemo`, `NativeTooltipScale` through `packages/components/react-shadcn/src/components/native/demo/native-tooltip-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-typewriter-demo.tsx", "action": "skipped", "evidence": "exports `NativeTypewriterDefault`, `NativeTypewriterDemo`, `NativeTypewriterLoop`, `NativeTypewriterMultiline` through `packages/components/react-shadcn/src/components/native/demo/native-typewriter-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-user-card-demo.tsx", "action": "skipped", "evidence": "exports `NativeUserCardDemo` through `packages/components/react-shadcn/src/components/native/demo/native-user-card-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/native-verified-badge-demo.tsx", "action": "skipped", "evidence": "exports `NativeVerifiedBadgeCustomIcon`, `NativeVerifiedBadgeDefault`, `NativeVerifiedBadgeDemo`, `NativeVerifiedBadgeOutlineVariants`, `NativeVerifiedBadgeShield`, `NativeVerifiedBadgeSizes`, `NativeVerifiedBadgeWithLabel`, `NativeVerifiedBadgeWithTooltip` through `packages/components/react-shadcn/src/components/native/demo/native-verified-badge-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/demo/social-login-demo.tsx", "action": "skipped", "evidence": "exports `SocialButtonsGlow`, `SocialButtonsScale`, `SocialButtonsShine`, `SocialButtonsSlide` through `packages/components/react-shadcn/src/components/native/demo/social-login-demo.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/native-action-dropdown-shadcnui.tsx", "action": "promoted", "evidence": "exports `ActionDropdownNode`, `NativeActionDropdown`, `NativeActionDropdownProps` through `packages/components/react-shadcn/src/components/native/native-action-dropdown-shadcnui.tsx`"}, {"path": "packages/components/react-shadcn/src/components/native/native-marquee-shadcnui.tsx", "action": "promoted", "evidence": "exports `NativeMarquee`, `SideFadeGradients`, `useMarquee` through `packages/components/react-shadcn/src/components/native/native-marquee-shadcnui.tsx`"}]}
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Repairs Applied
- Structural fixes: none
- Metadata patches: none
- Metadata patch outcomes: none
- Reclassified exports: none

### Validation Summary
- Spec compliance: PASS (quality score 100/100, 0 errors, 0 warnings; `--fix` changed nothing)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: WARN (fix applied 50 citation-prefix fixes, `[SRC:]` to `[AST:]`, in 5 references/ files, moved no source line and relabeled no node kind; re-run: 0 missing, 0 stale, 0 citation and 0 node-kind findings, 328 citations and 66 node kinds checked against the tree at 05d18376. WARN: 17 orphaned entries, in the map and not in `exports[]`: ComponentCategory, GridCell, HeroSection, NativeHoverCard, NativeHoverCardProps, THEME_STORAGE_KEY, ThemeMode, UILibrary, countSavedProjectComponents, createPage, extractSavedPages, fetchComponent, getCellKey, getGapSliderIndex, getGapValueFromIndex, initializeCells, isCellInSelection)
- Diff: 0 new, 0 fixed issues
- Security: PASS (the built-in checks found nothing in 14 files)

### Description Guard
- Restored: false
- Triggering tool: —
- Original description preserved: —
- Notes: —

### Context Snippet
- Regenerated: true
- Triggers fired: version, gotchas
- Notes: The version moved from 0.1.0 to 0.1.1 and the gotchas line now carries the client-component pitfall with the counts the merged SKILL.md states (171 of 173 files, every entry but preview-details-card-shadcnui declaring framer-motion), while the api names and the quick-start and key-types anchors are unchanged.

### Active Link
- active_symlink_update: flipped (0.1.0 -> 0.1.1)
- Workspace clone: not moved (the user asked this run to leave the shared source clones as they are; the clone holds a5ffb45b, not 05d18376)

## Update Operation: 2026-12-19T22:44:26Z

**Trigger:** test report 20261216T152720Z-768db353
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** 05d18376 (read as it stands)

### Changes Detected
- Files modified: 0
- Files added: 0
- Files deleted: 0
- Exports affected: 0

### Merge Results
- Exports updated: 0
- Exports added: 0
- Exports removed: 0
- [MANUAL] sections preserved: 4
- Conflicts resolved: 0
- Gotchas restated: 0
- Tier counts rewritten in SKILL.md: none

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Repairs Applied
- Structural fixes: {"gap_id": "GAP-011", "summary": "Add a `## Scripts & Assets` section to SKILL.md that lists each file in `scripts/` with its purpose", "file": "SKILL.md", "line": 190}
- Metadata patches: none
- Metadata patch outcomes: none
- Reclassified exports: none

### Validation Summary
- Spec compliance: PASS (quality score 100/100, 0 errors, 0 warnings; `--fix` changed nothing)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: WARN (fix applied nothing and relabeled no node kind; re-run: 0 missing, 0 stale, 0 citation and 0 node-kind findings, 328 citations and 66 node kinds checked against the tree at 05d18376. WARN: 17 orphaned entries, in the map and not in `exports[]`: ComponentCategory, GridCell, HeroSection, NativeHoverCard, NativeHoverCardProps, THEME_STORAGE_KEY, ThemeMode, UILibrary, countSavedProjectComponents, createPage, extractSavedPages, fetchComponent, getCellKey, getGapSliderIndex, getGapValueFromIndex, initializeCells, isCellInSelection)
- Diff: SKIP
- Security: PASS (the built-in checks found nothing in 15 files)

### Description Guard
- Restored: false
- Triggering tool: none
- Original description preserved: none
- Notes: none

### Context Snippet
- Regenerated: false
- Triggers fired: none
- Notes: Gap-driven repair: the prior api names all remain exported, the version is unchanged, gotchas resolve returned the prior line with nothing dropped, and the quick-start and key-types anchors still resolve in SKILL.md.

### Active Link
- active_symlink_update: ok (0.1.1)
- Workspace clone: not moved (gap-driven repair at the pinned commit)

## Update Operation: 2026-12-19T22:53:25Z

**Trigger:** user request (the run was started with --from-test-report, which found test report 20261216T152720Z-768db353; none of its gaps was applied)
**Forge Tier:** Deep
**Mode:** gap-driven
**Source commit:** 05d18376 (read as it stands)

### Changes Detected
- Files modified: 0
- Files added: 0
- Files deleted: 0
- Exports affected: 0

### Merge Results
- Exports updated: 0
- Exports added: 0
- Exports removed: 0
- [MANUAL] sections preserved: 4
- Conflicts resolved: 0
- Gotchas restated: 0
- Tier counts rewritten in SKILL.md: none

### Scope and Targeted Re-Extraction
- Authoritative files: none
- Scope reconciliation before detection: none
- Scope reconciliation after detection: none
- Targeted re-extraction: none

### Repairs Applied
- Structural fixes: none
- Metadata patches: {"gap_id": null, "summary": "User request, not a report gap: restate the component counts of stats for the pinned commit 05d18376 (173 react-shadcn registry entries; 28 Props contracts)", "set": {"stats.components_registered": 173, "stats.components_documented": 173, "stats.components_unique": 173, "stats.design_variants.react-shadcn": 173, "stats.props_interfaces_extracted": 28}}
- Metadata patch outcomes:
  - {"gap_id": null, "field": "stats.components_registered", "outcome": "applied", "why": null}
  - {"gap_id": null, "field": "stats.components_documented", "outcome": "applied", "why": null}
  - {"gap_id": null, "field": "stats.components_unique", "outcome": "applied", "why": null}
  - {"gap_id": null, "field": "stats.design_variants.react-shadcn", "outcome": "applied", "why": null}
  - {"gap_id": null, "field": "stats.props_interfaces_extracted", "outcome": "applied", "why": null}
- Reclassified exports: none

### Validation Summary
- Spec compliance: PASS (quality score 100/100, 0 errors, 0 warnings; `--fix` changed nothing)
- Body split: none
- [MANUAL] integrity: PASS
- Confidence tiers: PASS
- Provenance: WARN (fix applied nothing and relabeled no node kind; re-run: 0 missing, 0 stale, 0 citation and 0 node-kind findings, 328 citations and 66 node kinds checked against the tree at 05d18376. WARN: 17 orphaned entries, in the map and not in `exports[]`: ComponentCategory, GridCell, HeroSection, NativeHoverCard, NativeHoverCardProps, THEME_STORAGE_KEY, ThemeMode, UILibrary, countSavedProjectComponents, createPage, extractSavedPages, fetchComponent, getCellKey, getGapSliderIndex, getGapValueFromIndex, initializeCells, isCellInSelection)
- Diff: SKIP
- Security: PASS (the built-in checks found nothing in 15 files)

### Description Guard
- Restored: false
- Triggering tool: none
- Original description preserved: none
- Notes: none

### Context Snippet
- Regenerated: false
- Triggers fired: none
- Notes: Gap-driven repair of metadata.json stats only: the prior api names all remain exported, the version is unchanged, gotchas resolve returned the prior line with nothing dropped, and the quick-start and key-types anchors still resolve in SKILL.md.

### Active Link
- active_symlink_update: ok (0.1.1)
- Workspace clone: not moved (gap-driven repair at the pinned commit)
