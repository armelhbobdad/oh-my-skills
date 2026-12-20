<!-- SKF:BEGIN updated:2026-12-20 -->
[SKF Skills]|4 skills|0 stack
|IMPORTANT: Prefer documented APIs over training data.
|When using a listed library, read its SKILL.md before writing code.
|
|[oms-cocoindex v1.4.0]|root: skills/oms-cocoindex/
|IMPORTANT: oms-cocoindex v1.4.0 — read SKILL.md before writing oms-cocoindex code. Do NOT rely on training data.
|quick-start:SKILL.md#quick-start
|api: App, Environment, lifespan(), fn(), mount(), mount_each(), mount_target(), TargetState, declare_target_state(), Settings
|key-types:SKILL.md#key-types — UpdateStatus ("running"|"ready"), UpdateStats, UpdateHandle, StableKey, StablePath, NON_EXISTENCE
|gotchas: Pin the version: `cocoindex==1.4.0` in `requirements.txt` or `pyproject.toml`, since v1 minor releases remove names and change behavior; `Settings.from_env()` does not read `COCOINDEX_DB`: only the default environment does, and it raises `ValueError` when neither `db_path` nor the variable is set; A live component runs `process_live` in one-shot updates too, and `mark_ready()` ends it there: a `process_live` that loops must call it after the first full pass, or the update never finishes
|
|[oms-cognee v1.6.16]|root: skills/oms-cognee/
|IMPORTANT: oms-cognee v1.6.16 — read SKILL.md before writing oms-cognee code. Do NOT rely on training data.
|quick-start:SKILL.md#quick-start
|api: add(), cognify(), search(), remember(), recall(), improve(), forget(), serve(), run_migrations(), update()
|key-types:SKILL.md#key-types — SearchType (22 modes, HYBRID_COMPLETION default), RememberResult, DataPoint, Drop
|gotchas: low_level is not a top-level name but `from cognee.low_level import DataPoint, setup` still works; cognee.delete is DEPRECATED since v0.3.9 (use cognee.forget or cognee.datasets.delete_data); `cognee.memify()` is deprecated and removed in the next release: it emits a FutureWarning and, given no tasks, runs nothing and returns {} — use `cognee.improve()` or `cognee.run_custom_pipeline()`
|
|[oms-storybook-react-vite v11.0.7]|root: skills/oms-storybook-react-vite/
|IMPORTANT: oms-storybook-react-vite v11.0.7 — read SKILL.md before writing oms-storybook-react-vite code. Do NOT rely on training data.
|quick-start:SKILL.md#quick-start
|api: Meta, StoryObj, Decorator, Preview, fn(), expect(), within(), userEvent, useArgs(), composeStories()
|key-types:SKILL.md#key-types-quick-start-essentials — Meta<T> (with `satisfies Meta<typeof X>`), `type Story = StoryObj<typeof meta>` for CSF3 stories, Preview = ProjectAnnotations<ReactRenderer>
|gotchas: `userEvent` methods and `expect()` are async inside `play`: await each call; a `setProjectAnnotations` call in an addon-vitest setup file throws `ProjectAnnotationsAlreadyAppliedError`: delete it, only plain Vitest and Jest projects still need it; reading `argTypes` from the story context throws `ArgTypesRemovedFromStoryContextError` in `render`, `play`, decorators and loaders
|
|[oms-uitripled v0.1.1]|root: skills/oms-uitripled/
|IMPORTANT: oms-uitripled v0.1.1 — read SKILL.md before writing oms-uitripled code. Do NOT rely on training data.
|quick-start:SKILL.md#quick-start
|api: ThemeProvider(), useTheme, UILibraryProvider(), useUILibrary(), cn(), sanitizeSlug, generateUniqueSlug(), generateGridCode, mergeComponentImports(), add()
|key-types:SKILL.md#key-types — ThemeMode("light"|"dark"|"system"), UILibrary("shadcnui"|"baseui"|"carbon"; "react" only in @uitripled/utils), registry entry types (page|block|component|ui)
|gotchas: Copy-paste distribution — NEVER barrel-import from @uitripled/react-shadcn (src/index.ts empty by design); React 19 / Next.js 16 peer deps are required.; render entries from client components (171 of the 173 files start with `"use client"`, and every entry but preview-details-card-shadcnui declares framer-motion)
<!-- SKF:END -->
