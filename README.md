<div align="center">

<img src="assets/oms-logo.svg" alt="Oh-My-Skills" width="120" />

# Oh-My-Skills

**The verified instruction files [Skill Forge](https://github.com/armelhbobdad/bmad-module-skill-forge) produces when you point it at real libraries. Almost every documented export cites its source file and line at a pinned commit, so you can check it yourself.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-4-f59e0b)](#the-four-skills-pinned)
[![Tier](https://img.shields.io/badge/tier-Deep-10b981)](#dont-trust-us-audit-us)
[![Format](https://img.shields.io/badge/format-agentskills.io-0f172a)](https://agentskills.io)
[![Built with Skill Forge](https://img.shields.io/badge/built%20with-Skill%20Forge-7c3aed)](https://github.com/armelhbobdad/bmad-module-skill-forge)
[![Discord](https://img.shields.io/badge/Discord-Join-7289da?logo=discord&logoColor=white)](https://discord.gg/gk8jAdXWmj)
[![GitHub stars](https://img.shields.io/github/stars/armelhbobdad/oh-my-skills?style=social)](https://github.com/armelhbobdad/oh-my-skills/stargazers)

**If these skills saved you from hallucinations, [grab me a coffee ☕](https://buymeacoffee.com/armelhbobdad) — it helps me keep forging.**

</div>

---

Your AI coding assistant doesn't read documentation. It pattern-matches against a snapshot of the internet from months ago, and then confidently writes code against functions that were deprecated two releases back. You find out after three stack traces and a trip to GitHub to read the source — which is where the assistant should have been looking all along.

This repository is the antidote. Not more curation. **Compilation.** Each skill is built from a specific upstream commit, almost every documented export cites its source file and line with a tag that says how it was read (`[AST:]` when an ast-grep rule matched the definition, `[SRC:]` when the source was read by eye), and three steps take you from that citation to the upstream line. When a test finds us wrong, its report says so. When a later check does, [Corrected versions](#corrected-versions) says so.

This repo is what [Skill Forge](https://github.com/armelhbobdad/bmad-module-skill-forge) produces. Four libraries today, all Deep-tier. **All four pass Skill Forge's test gate** on a strict test of the version that ships, run as Skill Forge designs it, with its subagents, cocoindex under 14.1.5, cognee under 14.1.6 and the other two under 14.1.4: Storybook and uitripled at **100%**, cocoindex at **99.15%** and cognee at **99%**, its one point lost to SKF Skill Check's token budget for its `SKILL.md` body. cognee was blocked under 7.0.0 and 8.0.0 by two false positives in Skill Forge's own comparison, which checked one documented function against another function of the same name; 9.0.0 compares each form with the declaration its own citation names ([bmad-module-skill-forge#918](https://github.com/armelhbobdad/bmad-module-skill-forge/issues/918)). Getting here took two rounds of fixes under Skill Forge 7.0.0 (a third for Storybook), one change under 8.0.0, under 9.0.0 fixes to all four skills and to cocoindex's brief, under 10.0.0 a fix round for three skills and, for uitripled, a fix for [#21](https://github.com/armelhbobdad/oh-my-skills/issues/21) and nine more errors a sweep found, and under 14.0.2 one repair to uitripled 0.1.0 and two to cognee 1.6.14 (below), each made by Skill Forge's own Update Skill from a test report: 14.0.2 no longer counts a name a skill writes only in an import line or as a bare mention as documented, and its first test found eight such names in uitripled (98.9%). Since then uitripled has moved to upstream's `05d18376` as skill version 0.1.1, through Update Skill, and its strict test passed at 100% as well. cognee has moved the same way to upstream's v1.6.14 (`4fb106d3`) as skill version 1.6.14: its first two strict tests were blocked, first by two reference files the update left giving `run_tasks_parallel` different return types, then by one table cell whose `search` and `recall` calls the judges and the split-body check read as leaving out the required `query_text`, and after two repairs Update Skill made from those reports, its third passed at 99%. Under Skill Forge 14.1.0, cognee moved on to v1.6.16 (`29f88df7`), which passed at 99% on its first strict test, and Storybook to v11.0.7 (`d8b372ae`), which took four strict tests: the first was blocked by three Critical and one High gap in four lines, the second passed, the third was blocked by one Critical gap in a line that fifteen earlier reports had passed, and the fourth, after Update Skill repaired that line, passed at 100%. Under Skill Forge 14.1.2, cocoindex moved to v1.4.0 (`e64f3d6b`): its first strict test was blocked by four Critical and two High gaps, two of the Critical ones false, and its second, after two Update Skill runs, passed at 99.15%. Under Skill Forge 14.1.4 we corrected the other three in place, at the same versions and upstream commits, and each passed a new strict test at the score it already had. Under Skill Forge 14.1.5 we corrected cocoindex the same way, with the same result. Under Skill Forge 14.1.6 we corrected cognee a second time, after a check against the source found 51 wrong or misleading statements that its passing test had not, and it passed again at 99%. The 7.0.0 tests, with the reviews and source sweeps of each round, found real errors in all four skills, from a decorator form that raises at runtime to defaults written on props their type requires, and we fixed each one against the pinned source. Each pass also rests on calls the reader or the judge makes where Skill Forge's rules leave the case open, which its report lists, and the judges still read some cases differently from one run to the next. Under 10.0.0 and 9.0.0 we published 100% for cocoindex, Storybook and uitripled and 99% for cognee; under 8.0.0, 100% for cocoindex, Storybook and uitripled, with cognee blocked; under 7.0.0, 100% for cocoindex and uitripled and 98.23% for Storybook; under 4.0.0, 100% for cocoindex and 99% for cognee, with the other two blocked. The receipts are below: so is the demo, the dare, and the points we lost.

> **Who this is for:** devs tired of debugging hallucinated imports · library maintainers who want their users' agents to stop getting the API wrong · skeptical staff engineers who want evidence, not vibes.

---

## See it work in 30 seconds

Storybook shipped v10 in early 2026. It consolidated ~40 separate `@storybook/*` packages into a single `storybook` package. Your AI assistant's training data hasn't caught up.

**Without the skill**, your assistant confidently writes:

```tsx
// Imports that haven't existed since v9.
import { fn } from '@storybook/test';
import { useArgs } from '@storybook/preview-api';
```

**With [`oms-storybook-react-vite`](skills/oms-storybook-react-vite/11.0.7/oms-storybook-react-vite/SKILL.md) installed**, it reads the skill first and writes:

```tsx
// Consolidated imports since v10, the same in v11: no @ prefix, no dash, just `storybook/X`.
// Verified against skills/oms-storybook-react-vite/11.0.7/.../SKILL.md (import corrections table)
// Pinned at storybookjs/storybook @ d8b372ae · 2026-12-16.
import { fn } from 'storybook/test';
import { useArgs } from 'storybook/preview-api';
```

No guesswork: the skill cites the file and line behind both names.

---

## The four skills, pinned

| If you're writing... | Version | Test score | Upstream source | Pinned at |
|---|---|---|---|---|
| [**cocoindex**](skills/oms-cocoindex/1.4.0/oms-cocoindex/SKILL.md) (Python) | 1.4.0 | [**99.15%**](forge-data/oms-cocoindex/1.4.0/test-report-oms-cocoindex-20261220T042302Z-f601e134.md) | [`cocoindex-io/cocoindex`](https://github.com/cocoindex-io/cocoindex) | [`e64f3d6b`](https://github.com/cocoindex-io/cocoindex/commit/e64f3d6b362e0acc7facefb256f2ef19af9e3372) · 2026-12-07 |
| [**cognee**](skills/oms-cognee/1.6.16/oms-cognee/SKILL.md) (Python) | 1.6.16 | [**99%**](forge-data/oms-cognee/1.6.16/test-report-oms-cognee-20261220T193022Z-bb7ffe10.md) | [`topoteretes/cognee`](https://github.com/topoteretes/cognee) | [`29f88df7`](https://github.com/topoteretes/cognee/commit/29f88df74bc13b1bae891480db965d6ee9cbdb5e) · 2026-12-18 |
| [**Storybook**](skills/oms-storybook-react-vite/11.0.7/oms-storybook-react-vite/SKILL.md) (React + Vite, TS) | 11.0.7 | [**100%**](forge-data/oms-storybook-react-vite/11.0.7/test-report-oms-storybook-react-vite-20261219T233901Z-218cb8cf.md) | [`storybookjs/storybook`](https://github.com/storybookjs/storybook) | [`d8b372ae`](https://github.com/storybookjs/storybook/commit/d8b372ae20f34043f4aebb174244af3333f38243) · 2026-12-16 |
| [**uitripled**](skills/oms-uitripled/0.1.1/oms-uitripled/SKILL.md) (TS) | 0.1.1 | [**100%**](forge-data/oms-uitripled/0.1.1/test-report-oms-uitripled-20261219T225757Z-b2faa72b.md) | [`moumen-soliman/uitripled`](https://github.com/moumen-soliman/uitripled) | [`05d18376`](https://github.com/moumen-soliman/uitripled/commit/05d18376db775072ed61d0cab8ea184f8f527429) · 2026-08-28 |

**Staleness has a date.** Every row above carries the upstream's own commit date. Your `.cursorrules` file doesn't. When upstream ships, we recompile and publish a new skill version next to the old one, never in place. Only a correction at the same upstream commit edits the version that ships. [Corrected versions](#corrected-versions) lists those, and git history holds each change.

**What the Storybook skill leaves out.** It serves people who write stories. Storybook 11 adds an API for addon and toolset authors, `storybook/open-service` (70 names), with `getService` and `registerService` in `storybook/preview-api` and `storybook/manager-api`. The skill does not document them, on purpose: note 11 of its [brief](forge-data/oms-storybook-react-vite/skill-brief.yaml) says so for `storybook/open-service` and `storybook/preview-api`. If you write addons or toolsets against that API, start from [the README in Storybook's source](https://github.com/storybookjs/storybook/blob/v11.0.7/code/core/src/shared/open-service/README.md); the docs folder at v11.0.7 does not cover it.

**Not listed?** [Open an issue](https://github.com/armelhbobdad/oh-my-skills/issues) — we'd rather compile it than let your assistant improvise it. If you maintain the library and want an official skill, see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Install

The [`skills`](https://www.npmjs.com/package/skills) CLI from [Vercel Labs](https://github.com/vercel-labs/skills) installs any skill from a GitHub URL — and it's the same CLI that powers [skills.sh](https://skills.sh), the open agent-skills directory where SKF-compatible skills are listed and ranked. One command, one placeholder:

```bash
npx skills@~1.12.2 add https://github.com/armelhbobdad/oh-my-skills/tree/main/skills/<SKILL>
```

Run it yourself, in your own terminal, not through your agent. It asks where and how to install. When it could fetch findings from third-party scanners, it then shows a "Security Risk Assessments" table. If a scanner flagged the skill, it also links to the skill's skills.sh page and asks "Security findings flagged above. Proceed with installation anyway?", with No as the default. Read the table and that page before you answer; with no table, read the skill's page on [skills.sh](https://skills.sh/armelhbobdad/oh-my-skills) yourself. Run by an agent, the command asks nothing. When it could fetch the ratings and a scanner rates the skill critical, the agent's install stops: run the command in your own terminal to see the review. With lower ratings, or with none, it installs without asking anyone.

The CLI fetches no ratings when the environment variable `DO_NOT_TRACK` or `DISABLE_TELEMETRY` is set to a value other than empty, `0` or `false`. It can also go without them when skills.sh does not answer, is too slow or answers with an error, or when GitHub does not confirm that this repository is public.

Keep the `@~1.12.2`: it is the version we tested, or a later fix of 1.12. Version 1.11.0 of the CLI stops with `No valid skills found` on these paths, because this repo has symbolic links under `skills/`; version 1.12.1 fixed it ([vercel-labs/skills#3130](https://github.com/vercel-labs/skills/issues/3130)). Don't install by name with `--skill` instead: for cocoindex that gave us 0.3.37, the oldest version here.

Replace `<SKILL>` with the path for the skill you want:

| Skill                    | `<SKILL>` path                                           |
| ------------------------ | -------------------------------------------------------- |
| oms-cocoindex            | `oms-cocoindex/1.4.0/oms-cocoindex`                      |
| oms-cognee               | `oms-cognee/1.6.16/oms-cognee`                           |
| oms-storybook-react-vite | `oms-storybook-react-vite/11.0.7/oms-storybook-react-vite` |
| oms-uitripled            | `oms-uitripled/0.1.1/oms-uitripled`                      |

The CLI drops the package under your project's skills directory (`.claude/skills/` for Claude Code, `.cursor/rules/` for Cursor, etc.). After install, paste the skill's `context-snippet.md` into the SKF-managed block of your `CLAUDE.md` / `AGENTS.md` / `.cursorrules` — see this repo's own [`CLAUDE.md`](CLAUDE.md) for the expected block format.

### Corrected versions

A correction at the same upstream commit keeps the version number, so nothing in your project tells you about it. If you installed one of these versions before the time shown, your copy still has the mistakes:

| Skill | Published | Corrected (UTC) | What was wrong |
| --- | --- | --- | --- |
| oms-cocoindex 1.4.0 | 2026-12-19 | 2026-12-20 05:29, [#30](https://github.com/armelhbobdad/oh-my-skills/pull/30) | More than 20 statements that the source contradicts or that left something out, such as which failures an exception handler sees, what a `*.md` pattern matches and what `cocoindex[azure_blob]` installs |
| oms-cognee 1.6.16 | 2026-12-18 | 2026-12-20 20:31, [#33](https://github.com/armelhbobdad/oh-my-skills/pull/33) | More than 50 statements were wrong or misleading, among them two examples that did not work and what `forget` deletes; before that, [#29](https://github.com/armelhbobdad/oh-my-skills/pull/29) had corrected one word on `HYBRID_COMPLETION` and the dependency list in `metadata.json` |
| oms-storybook-react-vite 11.0.7 | 2026-12-18 | 2026-12-20 00:49, [#29](https://github.com/armelhbobdad/oh-my-skills/pull/29) | 16 signatures were cut short, two left out part of a type with no mark, and one description broke off |
| oms-uitripled 0.1.1 | 2026-12-17 | 2026-12-20 00:49, [#29](https://github.com/armelhbobdad/oh-my-skills/pull/29) | The skill did not mention the two upstream scripts it ships, and five counts in `metadata.json` were wrong |

To get the corrected copy, run this in your project, or with `-g` in place of `-p` if you installed it for all your projects:

```bash
npx skills@~1.12.2 update -p
```

Run this in your own terminal too. For each skill with findings, it asks "Install the update for <skill> anyway?", with No as the default: read the findings before you answer. Run by an agent, it asks nothing: it stops at a skill rated critical when it could fetch that rating, and otherwise updates without asking anyone.

This also updates a copy you installed with 1.10.1, the version this page named before. With 1.11.0, `update -g` fails with `No matching skills found`, for the same reason `add` does.

If you copied the folder by hand, copy it again. [The scores, including the points we lost](#the-scores-including-the-points-we-lost) says how each correction was found and checked.

### Why two files? (SKILL.md + context-snippet.md)

Every skill ships **two** files on purpose. `SKILL.md` is the full instruction set — loaded only when a trigger fires. `context-snippet.md` is an 80–120 token compressed index injected into your agent's baseline context so it *knows the skill exists in the first place* and reaches for it at the right moment. Without the snippet, the agent never knows to open `SKILL.md`; without `SKILL.md`, the snippet has nothing to point at.

This dual-output strategy isn't a style choice — it closes a measured performance gap. Per [Skill Forge → Dual-Output Strategy](https://armelhbobdad.github.io/bmad-module-skill-forge/how-it-works/#dual-output-strategy), Vercel research shows passive context (`CLAUDE.md` / `AGENTS.md`) achieves a **100% pass rate vs. 79% for active skills loaded alone**. Passive knowledge of what exists is what turns "skill available" into "skill used." Both halves ship in every package in this repo.

**Manual install** (for monorepo vendoring):

```bash
cp -r skills/oms-cocoindex/1.4.0/oms-cocoindex .claude/skills/oms-cocoindex
```

> **Upstream shipped a new version?** Your existing install never changes itself — see [What happens when the library ships a new version?](#what-happens-when-the-library-ships-a-new-version) below.

---

## How this compares to what you already use

A skeptical reader is already comparing this repo to four things in their head. Here's the grid:

|                            | **Oh-My-Skills**                | MCP doc servers    | Hand-edited `.cursorrules` | awesome-\* lists |
| -------------------------- | ------------------------------- | ------------------ | -------------------------- | ---------------- |
| Reproducible from source   | commit SHA + cited source lines | varies; opaque     | whatever you wrote         | none             |
| Version-pinned             | yes, per-version directories    | runtime-dependent  | rots silently              | no               |
| Audit trail                | `provenance-map.json` + report  | depends on server  | none                       | none             |
| Runtime cost               | zero (markdown + JSON)          | a running process  | zero                       | zero             |
| Staleness visible          | upstream commit date in README  | no                 | no                         | no               |
| Checkable by a reader      | yes, in three steps             | rarely             | no                         | no               |

The others aren't bad. They solve different problems. This repo solves exactly one: **where a documented export comes from. The citation names a file and a line at one commit, and you can open it and check.**

---

## Don't trust us. Audit us.

Pick any export a skill documents. Three steps take you to its line in the upstream source. On 2026-12-24 the four provenance maps give a file and a line for 1,798 of the 1,800 exports they list; `Chunk` in oms-cocoindex and `RegistryItemType` in oms-uitripled have none yet. A citation shows where an export is defined, not that each sentence about it is right: [the scores](#the-scores-including-the-points-we-lost) say what our tests missed. **We are not asking for your trust. We are handing you the tools to withdraw it.**

1. **Open `skills/<name>/<version>/<name>/metadata.json`** — note `source_commit` and `source_repo`. This is the anchor.
2. **Open `forge-data/<name>/<version>/provenance-map.json`** — find your symbol. This is a real entry from `oms-cocoindex` v1.4.0; the line number is not rounded, the commit SHA is not illustrative:
   ```json
   {
     "export_name": "timeout",
     "export_type": "function",
     "params": ["duration: timedelta"],
     "return_type": "Iterator[None]",
     "source_file": "python/cocoindex/_internal/deadline.py",
     "source_line": 36,
     "confidence": "T1",
     "extraction_method": "ast-grep"
   }
   ```
3. **Visit the upstream repo at the pinned commit.** Jump to that file and line. If the signature in `SKILL.md` doesn't match, **that's a bug.** Open an issue. We fix it, publicly, with a new commit SHA and a new provenance map. That is the entire deal.

For the deeper trails — extraction rules, evidence reports, per-skill denominator disclosures — see [TRUST.md](TRUST.md).

---

## The scores, including the points we lost

**A promise of perfection is suspicious. A promise of visible fallibility is trustworthy.**

All four skills pass on a strict test of the version that ships, run with Skill Forge's subagents: Storybook and uitripled score **100%**, cocoindex **99.15%** and cognee **99%** (see below). The cocoindex report comes from Skill Forge 14.1.5, cognee's from 14.1.6, the other two from 14.1.4. These releases' [provenance checks](https://armelhbobdad.github.io/bmad-module-skill-forge/verifying-a-skill/#workflow-time-enforcement) also require every label in a skill's provenance map to match the tool that produced it. When a run gets past the gate, its score is a weighted average of four measurements (Coherence is redistributed because each skill runs in naive mode):

| Weight  | Dimension             | What it measures                                                                                                    |
| ------- | --------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **45%** | Export Coverage       | `(documented exports / source exports) × 100` — what fraction of the library's public API is in `SKILL.md`?         |
| **25%** | Signature Accuracy    | Do documented function signatures match the real ones at the pinned commit — parameter names, types, order, return? |
| **20%** | Type Coverage         | Are the types and interfaces referenced in exports fully documented?                                                |
| **10%** | External Validation   | SKF Skill Check's quality score (Skill Forge's built-in Python port of [`skill-check`](https://github.com/thedaviddias/skill-check) 1.2.0, since Skill Forge 14.0.0), averaged with the [Tessl Review](https://tessl.io) score when Tessl Review is configured (it was off for these four reports) |

Pass threshold is 80% — anything below fails the gate and triggers `update-skill`, not `export-skill`. A Critical or High gap blocks a run before it is scored. The full arithmetic, per-skill denominators, and reproducibility steps live in [TRUST.md](TRUST.md#how-the-score-is-computed).

**The points we lost.** Under Skill Forge 4.0.0 we published 100% for `oms-cocoindex` and 99% for `oms-cognee`, and the other two were blocked. Skill Forge 5.0.0 to 7.0.0 put every signature rule in one file that every judge reads, compared forms the older tests never compared, and pinned the names each skill writes in a fixed form. On the unchanged skills, the first 7.0.0 tests passed `oms-cocoindex` and `oms-uitripled` and blocked the other two. Two more rounds of fixes, reviews and strict tests (three for `oms-storybook-react-vite`) then found real errors in all four:
- `oms-cocoindex`: `@coco.fn(batching=True)` and `@coco.fn(runner=GPU)` were shown as working decorators, but at the pinned commit both raise `ValueError` for any function, whatever the source's own docstring says. The skill now documents `@coco.fn.as_async`, as cocoindex's own `ops` package does. Also wrong parameter names, a CLI flag that does not do what we said, and methods that do not exist.
- `oms-cognee`: six migration record types documented as requiring a `kind` field that has a default, prose calls to `search` and `recall` without their required `query_text`, and two reference files giving `run_tasks_parallel` different return types.
- `oms-storybook-react-vite`: `afterEach`'s return type, the react-vite `viteFinal` type, `useParameter`'s parameters, and names documented under entry points that do not export them. It also left 134 names of its own brief's tier A list undocumented: Export Coverage was 63.78%.
- `oms-uitripled`: three components documented with defaults on props their type requires, and import paths that do not exist.

Skill Forge 8.0.0 then changed one score on unchanged text. Storybook's 98.23% became 100%: 8.0.0 stops counting the names an `export type *` from another package brings in ([bmad-module-skill-forge#926](https://github.com/armelhbobdad/bmad-module-skill-forge/issues/926)), so 13 undocumented `@vitest/spy` types left its type count. Separately, the first 8.0.0 test counted cocoindex's `ExceptionContext`, which the skill named only inside the exception handler's type, as undocumented (99.37%), where a 7.0.0 run had counted it as documented: the inventory contract, unchanged in 8.0.0, does not say which reading is right ([bmad-module-skill-forge#967](https://github.com/armelhbobdad/bmad-module-skill-forge/issues/967)). We documented it from the source.

Skill Forge 9.0.0 compares each documented form with the declaration its own citation names ([bmad-module-skill-forge#918](https://github.com/armelhbobdad/bmad-module-skill-forge/issues/918)), and cognee passed at 99% once its lightweight `run_pipeline` form carried the citation it lacked. 9.0.0 also counts a name the skill writes only inside another export's type as undocumented ([bmad-module-skill-forge#967](https://github.com/armelhbobdad/bmad-module-skill-forge/issues/967)), so its first test of cocoindex found `ExceptionHandler` undocumented (98.89%); we documented it. The runs' own notes and an independent judge, which re-read every call each 9.0.0 run left open, then pointed us to lines in three skills:
- `oms-uitripled`: `generateUniqueSlug` was documented without the `page` fallback it uses when a name sanitizes to nothing, and prose calls named parameters the source names differently.
- `oms-cocoindex`: the skill said `cocoindex` re-exports "~74 symbols", where the source lists 72, and a user's example function named `lifespan`, like the export that decorates it, could be read as a wrong form of that export.
- `oms-cognee`: its parameter tables wrote types such as `str / list[str] / None` and `Union (many)`, which Skill Forge's rules do not read as types, and one row left `| None` off a type both fenced forms of the same function write.

We also fixed cocoindex's brief: 60 of its 72 root exports counted only because two of its doc globs matched no file, which makes Skill Forge put back root exports defined outside the brief's scope ([bmad-module-skill-forge#1009](https://github.com/armelhbobdad/bmad-module-skill-forge/issues/1009)). The brief now includes the files that define them; the count did not change.

We fixed every one by hand against the pinned source, and re-tested after every fix.

Those 9.0.0 runs had no subagents: they ran from agents that cannot start them, so Skill Forge's test fell back to one agent that both listed what each skill documents and judged every signature. We re-ran all four as designed, with a separate reader, one judge per source file and isolated routers for the discovery test. cocoindex passed again, on files where we had since written two `Settings(db_path=...)` examples as calls through `coco.` (`92c8bad`). On the same files as before, uitripled passed again, and cognee and Storybook were blocked, each by a reading of text that was correct:
- `oms-cognee`: four rows that list methods by name said each takes "an optional `user`", and the reader took that as a partial form of each method, which leaves out the required parameters ([bmad-module-skill-forge#1034](https://github.com/armelhbobdad/bmad-module-skill-forge/issues/1034)). We removed the phrase; the reference file gives every signature.
- `oms-storybook-react-vite`: one cell wrote two `actions` overloads, the reader recorded them as one entry, and Skill Forge's scorer joined them into one parameter list that matches neither ([bmad-module-skill-forge#1043](https://github.com/armelhbobdad/bmad-module-skill-forge/issues/1043)). Each overload now has its own row.

We also rewrote two lines a pass rested on, cocoindex's removed v0.3.37 `Settings(database=...)` call and cognee's `remember` return, in forms that say the same thing. Then we stopped: each skill's published 9.0.0 report was its last run, and covered exactly what shipped.

Skill Forge 10.0.0 settles four of the calls those passes rested on: cocoindex's `default_env` return written without its module prefix ([bmad-module-skill-forge#999](https://github.com/armelhbobdad/bmad-module-skill-forge/issues/999)), cognee's `Task.execute` written with `self` in one file only ([#1045](https://github.com/armelhbobdad/bmad-module-skill-forge/issues/1045)), Storybook's `ThemesParameters`, a name its source file reuses for a local alias ([#1050](https://github.com/armelhbobdad/bmad-module-skill-forge/issues/1050)), and uitripled's `ThemeMode` cell written with its expansion ([#1003](https://github.com/armelhbobdad/bmad-module-skill-forge/issues/1003)). Its reader and judges also record each reading they find the rules leave open, with what the other reading would give, and the report lists them. Its first tests passed all four at the same scores. What we fixed under 10.0.0:
- `oms-uitripled`, before its first test: [#21](https://github.com/armelhbobdad/oh-my-skills/issues/21), which its 9.0.0 report raised, `SKILL.md` grouping the grid helpers with the Landing Builder helpers (fixed in `22aada8`). A sweep for the same kind of error found nine more, among them a reference file saying the Background Builder uses the grid helpers (it imports none of them, though #21 and our 9.0.0 pages called that line right), catalog subcategories the registry does not have, and a claim that all 232 source files import `framer-motion` (175 do). After its first 10.0.0 test we also fixed `SKILL.md`'s claim that every entry requires `"use client"` because each depends on `framer-motion`: 9 of the 171 files never import it. We first fixed the snippet's copy of that claim by hand and set the export record's date by hand with no export run; we restored the date, removed a `; ` inside one pitfall that the export splits on, added a `## Gotchas` section so Skill Forge's export keeps the snippet's pitfalls, and ran the real export.
- `oms-storybook-react-vite`: the `StorybookTheme` row said `create()` returns it; `create` returns `ThemeVars`.
- `oms-cocoindex`, `oms-cognee` and `oms-storybook-react-vite`: lines that were right, but that a reader could take another way, with a gap that blocks, such as cognee's pydantic models written as calls with positional members (their constructors are keyword-only) and cocoindex's `use_mount` written as one union stub over its four overloads without `subpath`, which a judge could take over all eight, of two shapes. We rewrote each to read one way, except three that we checked no reading turns into a gap here: cocoindex's fenced dataclass bodies, which list every field the source declares, cognee's `start_ui` line, and a Storybook sample's `Button`, whose only comparable declaration the brief scopes out.

We re-tested each skill after its last fix, with no change in score, and stopped. Those 10.0.0 re-tests of oms-cocoindex, oms-cognee and oms-storybook-react-vite still listed a few readings that would block if a reader took them the other way, on text that matches the source, such as cocoindex's `SKILL.md:94`, which writes the type of the function `@coco.lifespan` decorates; oms-uitripled's listed none.

Skill Forge 14.0.2, the next release we tested with, brings the changes of 11.0.0 to 14.0.0: its test compares far more of the forms each skill writes, method forms and the documented names no entry point exports among them, and its inventory contract counts a name a skill writes only as a mention, bare in running text or a bullet list, or in an import line, an export list or a comment, as undocumented. We moved to it, and to BMAD v7, without changing a skill, and tested all four strictly, with Test Skill's subagents. Three kept their scores. uitripled dropped, and we fixed it with Skill Forge's own repair for a test report's gaps, Update Skill's gap-driven mode, then re-tested it once. The bullets below describe the reports of the versions shipping at the time, each the last run of its skill: oms-cocoindex 1.0.0, oms-cognee 1.6.2, oms-storybook-react-vite 10.3.5 and oms-uitripled 0.1.0, which the upstream updates after them replaced. The paragraphs after the bullets give the reports of the versions that replaced them; the 14.1.4 reports of uitripled, cognee and Storybook and the 14.1.5 report of cocoindex, further down, have since replaced those too. As before, a few readings would block if a reader took them the other way, on text that matches the source, and another run could list others:
- `oms-cocoindex`: **100%**. 72 of 72 exports, 136 of 136 signatures (42 under 10.0.0), 42 of 42 types. Two of the 9 readings its report lists would block: `TargetActionSink.from_fn` and `from_async_fn` return `TargetActionSink[...]` (`references/target-state.md:36` and `:38`), which the judge read as standing for type arguments it does not show; read as a written type argument, each is a Critical gap. The `SKILL.md:94` reading is not listed this time. Its five Medium gaps on the CLI commands `cocoindex ls`, `show`, `update`, `drop` and `init` are a Skill Forge false positive: the commands exist at the pinned commit, and 14.0.2's stale-name check has no rule for a documented command.
- `oms-cognee`: **99%**. 92 of 92 exports, 170 of 170 signatures by the run's own scorer (the report prints 100%; 70 under 10.0.0), 37 of 37 types; SKF Skill Check rates its `SKILL.md` body at about 5,700 tokens against a 5,000-token budget, the point it loses. Two of the 17 readings its report lists would block. The first `run_tasks_parallel` form writes the bare parameter `tasks`, which the judge read as the source's `tasks: list[Task]`; read otherwise, that form is a Critical gap. And the reader kept the skill's two `run_pipeline` declarations apart, the lightweight runner and the dataset orchestrator, which it writes under two import paths with two citations; compared as one export, `SKILL.md:116`'s orchestrator call against the runner's form would be a High split-body gap, as a 10.0.0 reading already said.
- `oms-storybook-react-vite`: **100%**. 370 of 370 tier A exports, 190 of 190 signatures (170 under 10.0.0), 128 of 128 types. Three of the 41 readings its report lists would block. Two are on the `Meta` doc block (`SKILL.md:120` and `references/doc-blocks.md:75`): compared with the React `Meta` type alias instead of the doc block, each form is a Critical gap. The third keeps core's `composeStories`, which the skill describes in words, apart from React's; paired as one export, they would give a High split-body gap, as a reading of the first 10.0.0 run already said. Its discovery test, which runs after the gate, gave one High gap: of three prompts that name no library, one reached the skill, one reached no skill and one reached oms-uitripled. We left the skill's description as it is.
- `oms-uitripled`: **100%**, after one repair. Its first 14.0.2 test passed at 98.9%, with 319 of 327 exports: the skill named seven UI primitives, `Button`, `Card`, `CardContent`, `CardHeader`, `Dialog`, `DialogContent` and `Input`, only in import lines, and `THEME_STORAGE_KEY` only in a bullet, which the 10.0.0 test counted as documented. Update Skill, run on that report (`--from-test-report`), documented the eight from the pinned source with their declarations and citations, and we checked each against the source. The re-test: 327 of 327 exports, 278 of 278 signatures (the 278 rows its export table marks with a signature), 42 of 42 types. None of the 19 readings its report lists would block. Its two Medium gaps on the `uitripled` CLI commands are the same false positive as cocoindex's.

Then we moved uitripled to upstream's `05d18376` (2026-08-28), 18 commits past the `a5ffb45b` we had pinned, as [GitHub's compare view](https://github.com/moumen-soliman/uitripled/compare/a5ffb45be05335d2c547436664cfbfb8c22d04df...05d18376db775072ed61d0cab8ea184f8f527429) counts them, with Update Skill. The new skill is version 0.1.1, next to 0.1.0: Skill Forge found no higher source version, so it took the next patch (`@uitripled/react-shadcn` still says 0.1.0 at that commit). Update Skill asked about 28 files the skill did not cover: 24 demo files (which the brief excludes), two new native components, `native-action-dropdown-shadcnui.tsx` and `native-marquee-shadcnui.tsx`, and the docs site's `llms.txt` and `llms-full.txt`. We answered by one rule, take in public API and leave out demos and internals: we took in the two components and left out the rest. It updated 7 documented exports, added the six those two files export, and left the skill's four `[MANUAL]` sections as they were. The strict test of 0.1.1, with Test Skill's subagents, passed at **100%** with no Critical or High gap: 333 of 333 exports, 282 of 282 signatures, 44 of 44 types. Three of the 9 readings its report lists would block read the other way: the skill's two `GridCell` exports, a component and an interface it says are different, compared as one; `UILibraryProvider (default shadcnui)` (`SKILL.md:105`), a note on the provider's default, read as a call; and `npx uitripled add <component-id>` (`SKILL.md:179`) read as a required argument against `references/catalog.md`'s optional `[component]`. Its discovery test did not run, because the test's session found no agent type without file and shell tools to route the prompts; 0.1.0's 14.0.2 test passed it 3 of 3. Its Medium gaps on `shadcn add`, `uitripled` and `uitripled add` are the same CLI-command false positive as cocoindex's.

We moved cognee the same way, from v1.6.2 (`ba3631f2`) to upstream's v1.6.14 (`4fb106d3`, 2026-12-16), as skill version 1.6.14 next to 1.6.2. Update Skill asked about 9 files that 1.6.2's provenance map did not track. By the same rule we took in the new conflicts API, `cognee/modules/conflicts/methods.py` and `models.py` (`list_conflicts`, `resolve_conflict`, `ConflictDetail` and `ConflictFact`, which `cognee/__init__.py` re-exports), and promoted none of the other seven: five the brief's include globs already cover, which the update extracted all the same, and two under its excludes. Two top-level re-exports, `wait_for_background_tasks` and `SessionNodeSetConflictError`, sit under the brief's `cognee/infrastructure/**` exclude; documenting them takes a brief change, which we leave to the maintainer. The run updated 18 documented exports, added 24 and kept both `[MANUAL]` sections byte for byte. Its first strict test was blocked by one High split-body gap: the update wrote `run_tasks_parallel`'s declared return in `references/full-api-reference.md` and left `-> Task`, what the body returns, in `references/pipelines-and-datapoints.md`. Update Skill's gap-driven mode, run on that report, wrote the declared return in `references/pipelines-and-datapoints.md` too, so both files agree. The re-test was blocked by two Critical and two High gaps from one table cell, `references/core-workflow.md:64`, the `node_set` row the update rewrote, which wrote `search(node_name=...)` and `recall(node_name=...)`: the judges and the split-body check read the `...` as `node_name`'s value, so both calls leave out the required `query_text`, though the first test had read the same cell and flagged nothing. A second gap-driven repair wrote both calls with `query_text`. The third strict test passed at **99%** with no Critical or High gap: 99 of 99 exports, and 186 of 186 signatures and 43 of 43 types by the run's own scorer (the report prints those two as percentages), with SKF Skill Check's token budget again the point lost, the body now about 7,400 tokens. Two of the 12 readings its report lists would block read the other way: the COGX 0.2 header members of six record types (`SKILL.md:203`), read as optional, as the row states; and the typed attribute bullets of `ConflictDetail` and eleven other models (`references/full-api-reference.md:473`), read as fields rather than parameters. Its discovery test did not run, for the same reason as uitripled's; 1.6.2's 14.0.2 test passed it 3 of 3.

With Skill Forge 14.1.0 we moved cognee from v1.6.14 to upstream's v1.6.16 (`29f88df7`, 2026-12-18), as skill version 1.6.16 next to 1.6.14. No public name changed between the two: Skill Forge's audit found no export added, removed or moved, `cognee/__init__.py` is identical in both tags, and we found no changed signature in the diff. Two behaviors did change, which the skill did not cover until its corrections under 14.1.6 (below): a failure to delete a document's edge evidence now fails `forget` and `datasets.delete_data`, and `start_ui`'s MCP server is published on 127.0.0.1 only and, when it runs without the API, needs an account that can sign in. The update moved 30 source citations with their code and corrected two `pyproject.toml` ones, gave the provenance map all 14 methods of `datasets`, where 1.6.14's map held 9, and corrected the counts in the `SKILL.md` Overview, which now names each of the 32 entries read by eye. Its strict test, with Test Skill's subagents, passed at **99%** on its first run with no Critical or High gap: 99 of 99 exports, and 187 of 187 signatures and 43 of 43 types by the run's own scorer (the report prints those two as percentages), with SKF Skill Check's token budget again the point lost. Two of the 13 readings its report lists would block read the other way, both on text that matches the source: the COGX 0.2 header members of six record types (`SKILL.md:203`), read as optional, as the row states; and `run_tasks_parallel`'s "(it returns a `Task`)" (`SKILL.md:311`), read as a description, not as a return type. Its discovery test passed 3 of 3. It shipped with 7 of the 17 entries in `metadata.json`'s `dependencies` out of date, the same as in 1.6.14, because Update Skill does not refresh that field; the corrections under 14.1.4, below, fix them.

We moved Storybook from v10.3.5 (`e486d382`) to upstream's v11.0.7 (`d8b372ae`, 2026-12-16) under 14.1.0 too, as skill version 11.0.7 next to 10.3.5. This is a major release, and Skill Forge's audit of 10.3.5 against it was Critical, for exports that were removed or changed. It also listed 38 statements that were out of date. Before the update we narrowed the brief to the entry points a story author uses and most of the files behind them. The update took the provenance map from 378 to 818 entries and rewrote the 38 statements. We compared them with the source, and an independent check of some of them then found two rows we had missed, `spyOn` and `MockInstance`, both still describing `@vitest/spy` 3.2.4 and not 5.0.5. It took four strict tests. The first was blocked by three Critical and one High gap. Two signatures copied from the source used a type name that the package also exports for another type (`PureArgsTable`, `storyBlockIdFromId`); one copied defaults that make two required props look optional (`SectionRow`); and `storybookTest` was described as async beside an example that does not await it, which is right, since Vite awaits it. Update Skill repaired the four lines from the report, and the second test passed at 100%. That test covered less, 209 signatures against 278, because its reader left out the 153 rows of `references/source-declarations.md`. After it we found more lines that were wrong or incomplete, six in all with the ones we knew, `spyOn` and `MockInstance` among them, and Update Skill corrected those at our request. The third test was then blocked by one Critical gap, in a line no repair had touched: `onMockCall` (`references/core-api.md:165`) gave its callback as `Listener`, a private type of its source file, while the skill documents another type under that name. **Fifteen earlier reports list that line, with the same text, and all fifteen marked it as passing**: thirteen of 10.3.5, where the skill itself documented no other `Listener`, and the first two of 11.0.7, where it did. We compared the type names in every signature the skill writes with the files it cites and found one more line that could mislead a reader the same way, `ActionOptions` (`:336`), which Skill Forge's rules accept. Update Skill repaired both. The fourth strict test passed at **100%** with no Critical or High gap: 378 exports documented against a stored count of 377, and 280 of 280 signatures and 137 of 137 types by the run's own scorer. It did read `references/source-declarations.md`: of the 153 rows it compared the signatures of 68 and was given the members of 40 more to compare. We compared what all 153 show with the source ourselves, and it matches, except that `TableWrapper` (`:127`) left out its type argument without a mark (corrected since, below). A 100% covers less than it sounds. It means that the names the brief counts, those defined in the files behind the entry points a story author imports (its tier A), are documented, that the test found no wrong signature among those it compared, and that the package is well formed. About a quarter of the 280 signatures, most of them testing-library functions, take their types from other packages, and Skill Forge's rules count those as matching without comparing them. It does not cover what the prose says a call does, or whether the examples run. Eight of the 36 readings its report lists, on six exports, would block read the other way; [TRUST.md](TRUST.md#per-skill-denominator-disclosures) gives each. The report also has 67 Medium gaps on names that a package entry exports, many only under `storybook/internal/*`, and whose files the brief leaves out. Its discovery test passed 3 of 3, one with medium confidence. 10.3.5's reached the skill once in three, on different prompts, so the two do not show an improvement.

With Skill Forge 14.1.2 we moved cocoindex from v1.0.0 (`5fe4f37a`) to upstream's v1.4.0 (`e64f3d6b`, 2026-12-07), as skill version 1.4.0 next to 1.0.0. The root package went from 72 public names to 98 and the connectors from 10 to 22, and the skill covers all of them. First we changed how the brief sets its scope, from the root package's API to the modules themselves. Users import `RecursiveSplitter`, `LiteLLMEmbedder` or `FilePathMatcher` by module path, not from the root package, and under the old setting these names would have left the skill. The test now counts 229 exports, the names the root package and the connector packages export, where 1.0.0's counted the root package's 72, so the two scores do not measure the same thing. The 229 leave out `ops/` and `resources/`: the report lists 44 of their names that the skill documents, and the test compared the signatures of 24, but a missing one would not lower the score.

The update took the provenance map from 154 to 543 entries. Of the 154, eight are gone because v1.4.0 deleted the two files that defined them (`ServerSettings`, `QueryInfo` and the like); the other 146 are still there, 17 of them now under their plain name. The first strict test was blocked by four Critical and two High gaps. Four of the six came from two rows of `SKILL.md`'s API table, and they were right: `timeout(timedelta)` gave the type where the parameter's name belongs, and `@coco.fn(memo, memo_key, ...)` showed keyword-only options as positional arguments. The other two were false. The skill documents two classes named `FilePath`, and the test compared each one's `resolve` with the other class. We kept both signatures and only put each one's citation on the line after its block, where Skill Forge reads it. Update Skill repaired the two rows from the report, and then, at our request, five more places the report did not list as gaps, among them a citation that pointed at another class's method and four `metadata.json` fields that still described 1.0.0. The second test passed at **99.15%** with no Critical or High gap: 228 of 229 exports, 418 of 418 signatures and 133 of 134 types. It lost points for `KeyFn`, a type of the Iggy connector that the skill describes only in a sentence, which the first test had counted as documented, and for a code span that SKF Skill Check takes for a broken link. Three of the 27 readings its report lists would block read the other way, and a fourth might; [TRUST.md](TRUST.md#per-skill-denominator-disclosures) gives each. Its discovery test passed 3 of 3.

Four things are left out of the cocoindex skill on purpose: upstream's `examples/`; `cocoindex.inspect` and `cocoindex.connectorkits`, apart from `ManagedBy`, which are public but serve tools and connector authors; ten private modules that a pipeline author does not import; and the Rust engine and Rust SDK. If you need one of them, read the source.

On 2026-12-19, with Skill Forge 14.1.4, we corrected the other three skills in place: same versions, same upstream commits. What prompted it was a path. Their `metadata.json` gave `source_root` as a folder in the maintainer's home directory, and it now starts with `~/`. cocoindex 1.4.0 followed a day later (below); the archived versions still carry the old form. Update Skill writes nothing when the source has not changed, so the field only changes along with a real correction, and each skill had one to make:
- `oms-uitripled` 0.1.1: `SKILL.md` did not mention the two upstream scripts the skill ships, a gap its last report listed. It now has a Scripts & Assets section that says what they are and not to run them, and the skill ships upstream's license beside them. Five counts in `metadata.json` were still 0.1.0's: 171 components where `registry.json` has 173, and 21 props interfaces where we count 28.
- `oms-storybook-react-vite` 11.0.7: 16 rows of `references/source-declarations.md` were cut short with `…`, and two signatures left out a type argument or a bound with no mark. All 18 are now written in full. One description that broke off mid-sentence is whole again, and the page says what its rows leave out.
- `oms-cognee` 1.6.16: six version ranges in `metadata.json`'s `dependencies` now match v1.6.16's `pyproject.toml`, and `instructor`, now an optional extra, is gone. The list had not changed since 1.6.2. And `SKILL.md` no longer says that `HYBRID_COMPLETION` falls back to `GRAPH_COMPLETION` "silently": cognee logs a warning.

Only the uitripled scripts were a gap a report listed. For the rest, Update Skill took our request as its input, which its repair mode has no route for, and each run recorded the rules it departed from. An independent check compared the Storybook and cognee corrections with the pinned source. Each skill then passed a strict test of what ships, with Test Skill's subagents and no Critical or High gap:

| Skill | Score | Exports | Signatures | Types | Gaps, before and now | Discovery | Readings that would block |
|---|---|---|---|---|---|---|---|
| uitripled 0.1.1 | 100% | 333/333 | 282/282 | 44/44 | 12, now 8 | 2 of 3 | 4 of 15 |
| Storybook 11.0.7 | 100% | 378 against a stored 377 | 277/277 | 137/137 | 224, now 217 | 3 of 3 | 9 of 49 |
| cognee 1.6.16 | 99% | 99/99 | 187/187 | 43/43 | 50, now 48 | 3 of 3 | 3 of 33 |

Two things are worse. uitripled's discovery test, which did not run on its last test, missed one prompt of three: a request for a dark mode switch reached no skill, because the description does not mention dark mode. And each report lists more open readings than the skill's last one, 15 after 9 for uitripled, 49 after 36 for Storybook and 33 after 13 for cognee, with one more in each that would block. The tests' readers recorded more of them this time. [TRUST.md](TRUST.md#per-skill-denominator-disclosures) gives each skill's blocking readings and the gaps left open.

On 2026-12-20, with Skill Forge 14.1.5, we did the same for cocoindex 1.4.0. We tested it unchanged first, and it passed at the 99.15% it had. Its report listed no gap to repair: the points it loses are a definition Skill Forge does not count and a code span it reads as a broken link, both described below. A note in it did name one false statement, that no `__all__` lists certain names. So we looked for more errors of the kind the test does not score. Two read-only agents compared the prose with the pinned source, about 1,300 statements by their own count, and we ran many of the doubtful cases on cocoindex 1.4.0. Their work and the independent check described below found statements the source contradicts and facts the skill left out, among them:
- A `coco.exception_handler` block does not see a failure in what a mounted component mounts itself with `mount` or `mount_each`. `update_full()` raises, and `auto_refresh` ends, when handlers are set, every one of them raises and the pass itself failed. The skill said otherwise, or did not say.
- `*.md` matches at any depth, not in the root only, and the order of `!` patterns does not matter.
- `cocoindex[azure_blob]` does not install `aiohttp`, which the async Azure client needs.
- Postgres, SQLite, BigQuery, Snowflake, Doris, LanceDB and Zvec store a nested dataclass or Pydantic value as the text `str()` gives, not as an object. The skill did not say so.
- In `metadata.json`, `dependencies` was empty and three counts were still 1.0.0's.

Update Skill took the corrections in three runs. An independent check of the first run found seven more lines to fix: five it had just written, two of them wrong, and two older ones our first list did not have, so others may remain. The second run fixed them and three more, and the third fixed two errors in lines the second had just written. The strict test of the result passed at **99.15%** with no Critical or High gap: 228 of 229 exports, 401 of 401 signatures and 133 of 134 types. It lists 140 gaps where the test of the unchanged skill had 189, but the corrections did not bring that: the four gaps above Info are the same, and the reader listed fewer of the extra names the skill writes. It compared 401 signatures, as the 14.1.5 test of the unchanged skill did, where the 14.1.2 test compared 418. Its discovery test passed 3 of 3. It lists 124 open readings, where the test of the unchanged skill listed 17, and one of them would block read the other way. The 0.85 points it loses are the ones it lost before: the code span, and `KeyFn`, which the skill defines in a sentence. By Skill Forge's rules only a heading, a table's first cell or a code block documents such a type. The sentence is right, so we did not rewrite it for the score.

On 2026-12-20, with Skill Forge 14.1.6, we corrected cognee 1.6.16 a second time. A check against the source found the errors, after a strict test had passed. Four read-only agents compared the skill with the pinned source, about 1,090 statements by their own count, and four others tried to prove each finding wrong, by running cognee 1.6.16 where a run could decide. 51 findings stood, and all are corrected, one of them in part ([TRUST.md](TRUST.md#per-skill-denominator-disclosures) says why). **The test had passed the skill at 99% with all 51 in it.** It compares names, signatures and types, and whether a call is async, not what else a sentence says a call does or whether an example works. Among them:
- In `run_custom_pipeline` the first task gets its item in a one-element list. One example took it for plain text and dropped every item while the run reported success, and another sent the model the list in place of the text.
- By default `cognify`, `remember` and `update` raise the error of a document whose graph build fails. The skill said that `update` reports it in its result, and that `raise_on_error=False` gives a status in its place.
- `forget(memory_only=True)` deletes the dataset's sessions too. The skill said that it drops graph and vector memory and keeps the raw files, and nothing of sessions.
- `set_vector_db_provider` and `set_graph_database_provider` are not enough to change the database: with access control on, the default, the next `add` or `search` raises unless the provider is the default one.
- The skill told readers to write `metadata = {...}` in a data model. Without a type annotation the class definition fails.

The skill now also covers the two behaviors v1.6.16 changed. This time an independent check went over the first run's 79 edits before Update Skill took them. The strict test of the result passed, and one of its open readings showed a sentence that contradicted a correction. So we compared each correction with every other place of the skill on the same subject, corrected six more places, which no second reader checked, and tested again. After each of the two runs a script showed that the list was the only change in the skill's text. The strict test of the version that ships passed at **99%** with no Critical or High gap: 99 of 99 exports, 187 of 187 signatures and 43 of 43 types, the score it had. It lists 49 gaps where the last one had 48, its discovery test passed 2 of 3, where the description is the one that passed 3 of 3 before (it writes new prompts each run), and of the 20 open readings its report lists, those on two questions would block read the other way: whether "(optional)" after the COGX header members of six record types marks them optional, and whether a parameter list split over several code spans is one list. The point it loses is the one it lost before: the `SKILL.md` body, with the corrections now about 7,765 tokens, is over its 5,000-token budget. Other errors may remain, since no test checks the prose.

[#17](https://github.com/armelhbobdad/oh-my-skills/issues/17), the errors the 4.0.0 reports recorded without blocking and Storybook's two blocking ones, is closed: every one is fixed. Signature judging still varies between runs: three uitripled lines were matches in one run and Critical gaps in the next, with no change to the lines; under 9.0.0 two cognee runs on text that differed in two table rows listed different sets of documented names, with the same scores, and on identical files a run without subagents passed cognee and Storybook where the first run with them blocked; under 10.0.0, two cocoindex readers read the same fenced dataclass and NamedTuple bodies as constructors' parameters and as fields, which took one signature check out of the count; under 14.0.2, uitripled's first reader counted `shadcn@latest add` and `npm install` as documented commands, each a Medium gap, and its re-test's reader gave neither an entry, on lines the repair did not touch; and cognee 1.6.14's first test read `search(node_name=...)` and `recall(node_name=...)` at `references/core-workflow.md:64` with no gap, and its re-test read the same unchanged cell as two Critical and two High gaps. Every report, failing ones included, is in `forge-data/` or, for the reverted Storybook repair, in git history (`35d506b`), and all of it is laid out in [TRUST.md](TRUST.md#the-points-we-lost). We didn't hide the rough edges. We wrote them down.

---

## What happens when the library ships a new version?

Skills are pinned to a **source commit**, not a floating tag. When upstream ships, we recompile and publish a new skill version alongside the old one. Your install is a copy, and it stays as it is until you update it. The address in [Install](#install) follows `main`, so `npx skills update` brings in a correction we made to the same version. To rule that out too, put a commit's full 40-character SHA in place of `main` in that address: the CLI reads a shorter one as a branch name and stops. **Pinned to a commit, your install will never change its mind while you sleep**, not even when you run `update`.

This is not a hypothetical: it is what already happened to `oms-cognee`, four times. Upstream `topoteretes/cognee` shipped v1.0.0 on top of the v0.5.8 surface this repo was originally compiled against, then v1.6.2, then v1.6.14, then v1.6.16. Each time we recompiled from the new commit and wrote the new skill version next to the old ones:

```
skills/oms-cognee/
  0.5.8/oms-cognee/   ← still pinned to b51dcce1 (v0.5.8)
  1.0.0/oms-cognee/   ← still pinned to 3c048aa4 (v1.0.0, 2026-04-11)
  1.6.2/oms-cognee/   ← still pinned to ba3631f2 (v1.6.2, 2026-09-29)
  1.6.14/oms-cognee/  ← still pinned to 4fb106d3 (v1.6.14, 2026-12-16)
  1.6.16/oms-cognee/  ← pinned to 29f88df7 (v1.6.16, 2026-12-18), current
  active              → symlink to the current version
```

The older trees were never re-pinned. The v1.0.0 [`metadata.json`](skills/oms-cognee/1.0.0/oms-cognee/metadata.json) still anchors `source_commit: 3c048aa4`, and a project that pinned `CLAUDE.md` to `skills/oms-cognee/1.0.0/oms-cognee` continues to resolve against that tree today, with zero upstream drift. When the team is ready to adopt v1.6.16's surface, they bump the path in `CLAUDE.md`, one line, reviewable in a PR, the same way they would bump a `package.json` dependency. The new surface shows why the pin matters: v1.0.0 replaced `cognee.run_migrations` with `cognee.run_startup_migrations`, and v1.6.2 removed `run_startup_migrations` again and brought back `run_migrations`, alongside new APIs such as `export`, `push` and `validate`; by v1.6.14, `memify` is deprecated and a conflicts API, `list_conflicts` and `resolve_conflict`, has been added. Each skill version documents the API of its own commit.

The [export manifest](skills/.export-manifest.json) records the full version history, marking `0.5.8`, `1.0.0`, `1.6.2` and `1.6.14` as `archived` and `1.6.16` as `active`. Upgrades are install-a-new-version, never mutate-in-place. uitripled went the same way: 0.1.1, pinned to `05d18376`, sits next to 0.1.0, still pinned to `a5ffb45b`, and the manifest marks 0.1.0 `archived`. So did Storybook: 11.0.7, pinned to `d8b372ae`, sits next to 10.3.5, still pinned to `e486d382` and now `archived`. And so did cocoindex: 1.4.0, pinned to `e64f3d6b`, sits next to 1.0.0, still pinned to `5fe4f37a` and now `archived`. Corrections are the exception: when the upstream pin does not move, we fix the version that ships in place, as we did with uitripled 0.1.1, cognee 1.6.16 and Storybook 11.0.7 under Skill Forge 14.1.4 and with cocoindex 1.4.0 under 14.1.5, and the git history holds each step.

---

## What we said no to, and why

Skill Forge can do a lot of things. This repo deliberately ships the narrowest useful slice.

- **No "official" authority claim.** All four skills follow the [agentskills.io](https://agentskills.io) open format ([spec repo](https://github.com/agentskills/agentskills), Anthropic-maintained) and are tagged `source_authority: community` in `metadata.json`. `official` is for the skills a library's own maintainers make, and we are not them. **Authority is a costume; audit is a garment.** These are community builds: audited, not blessed.
- **No MCP server, no runtime.** Skills are plain markdown and JSON. No process to run, no port to open, no dependency to manage. Your assistant reads them like any other file in the repo. If you want runtime doc-fetch, use an MCP server — this repo solves a different problem: reproducible, version-controlled, **grep-able** context.
- **No "curated" anything.** Every awesome-list on GitHub is curated. Curation is trust-by-vibes. What this repo ships is **compilation** — extracted from the source at a pinned commit, tested against it, shipped with a receipt. *The skills are the demo; the pipeline is the moat.*
- **No silent updates.** A skill version never moves to another upstream commit. We may correct the version that ships in place, and git history holds each change; the copy you installed stays as it is until you update it. [Corrected versions](#corrected-versions) says which copies need that.

## How the skills are built

Every step below exists because one failure mode of training-data docs had to die.

Skills are compiled by [**Skill Forge**](https://github.com/armelhbobdad/bmad-module-skill-forge), a [BMAD](https://github.com/bmad-code-org/BMAD-METHOD) module that runs a six-step pipeline against the upstream source:

1. **Brief** (`skf-brief-skill`) — scope, goals, non-goals. *Kills:* unbounded scope, doc-dumps that bury the public API.
2. **Extract** — AST enumeration via [ast-grep](https://github.com/ast-grep/ast-grep) against an ephemeral sparse-checkout clone at the pinned tag; an export no rule matches is read from the source by eye and labeled `T1-low` with an `[SRC:]` citation, so the provenance map always says which tool read what. *Kills:* LLM-paraphrased signatures that drift from source.
3. **Enrich** — fetch temporal context (issues, PRs, releases, docs) and index into a local [QMD](https://github.com/tobi/qmd) collection. *Kills:* skills that know the API but miss the deprecation drama around it.
4. **Compile** — author `SKILL.md`, references, and `context-snippet.md` with inline provenance citations. *Kills:* the gap between "documented" and "cited."
5. **Test** (`skf-test-skill` · [Skill Forge → Workflows](https://armelhbobdad.github.io/bmad-module-skill-forge/workflows/)) — coverage, coherence, external validators, single numeric score against an 80% threshold. *Kills:* unbacked confidence — see the points we lost above.
6. **Export** (`skf-export-skill`) — write `context-snippet.md` into target context files as a managed block. *Kills:* the last-mile step where a reader wires a skill into their agent and forgets.

Full reference: [Skill Forge → Docs](https://armelhbobdad.github.io/bmad-module-skill-forge/).

---

## Repository layout

```
skills/
  <name>/<version>/<name>/
    SKILL.md            Main skill document
    context-snippet.md  Compressed passive-injection block
    metadata.json       Source commit, exports, coverage stats, deps
    references/         Deep-dive reference files
    scripts/            Upstream scripts bundled with the skill (oms-uitripled 0.1.1)
    LICENSE-upstream    Upstream's license for those scripts (oms-uitripled 0.1.1)

forge-data/
  <name>/
    skill-brief.yaml        Scope, goals, non-goals
    <version>/
      evidence-report.md    Full AST extraction output with citations
      provenance-map.json   Symbol → source file/line mapping
      extraction-rules.yaml ast-grep patterns used during compilation
      test-report-*.md      Coverage + coherence + score
```

The split is intentional: `skills/` ships to consumers, `forge-data/` is the audit trail.

## Who maintains this

I'm [Armel](https://github.com/armelhbobdad). I built [Skill Forge](https://github.com/armelhbobdad/bmad-module-skill-forge) because my own agents kept lying to me about libraries I use every day, and I keep **oh-my-skills** as the reference output — the proof the pipeline does what it says.

Issues are the fastest way to flag a drift, request a new library, or open a conversation: [github.com/armelhbobdad/oh-my-skills/issues](https://github.com/armelhbobdad/oh-my-skills/issues). Longer-form discussion happens on the [BMAD-METHOD Discord](https://discord.gg/gk8jAdXWmj).

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). New skills are welcome — the recommended path is to run Skill Forge against the upstream source and submit both the `skills/` and `forge-data/` trees together. The second one is what lets reviewers verify the first one.

## License

Apache-2.0 — see [LICENSE](LICENSE).

---

> Four libraries. Exports cited by file and line. Every test report showing its own scars. Fork the repo, pick a symbol, break the claim, or send this to the teammate still debugging yesterday's hallucination.

[![Contributors](https://contrib.rocks/image?repo=armelhbobdad/oh-my-skills)](https://github.com/armelhbobdad/oh-my-skills/graphs/contributors)

See [CONTRIBUTORS.md](CONTRIBUTORS.md) for contributor information.
