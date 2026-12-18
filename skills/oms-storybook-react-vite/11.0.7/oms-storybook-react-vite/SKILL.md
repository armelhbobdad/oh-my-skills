---
name: oms-storybook-react-vite
description: >
  Authors Storybook v11 stories using the consolidated `storybook` package
  import surface for React plus Vite. Use when writing or editing
  `*.stories.tsx`, `preview.ts`, or `.storybook/main.ts` files on a Storybook
  11 project, including CSF3 story syntax, `play` functions with
  `storybook/test`, `preview-api` hooks, theming, MDX doc blocks from
  `@storybook/addon-docs/blocks`, and the a11y, themes, and vitest addons.
  Covers the `@storybook/react-vite` framework, `@storybook/react` renderer,
  and `@storybook/builder-vite` layer model so defects can be located at the
  right layer. Do NOT use for first-time project setup, framework selection,
  or upgrade migration (those flows are covered by the official upgrade CLI).
  Do NOT generate CSF2 default-export story arrays: v11 uses CSF3 named
  exports with the `satisfies` meta pattern, and training data frequently
  shows `@storybook/*` sub-package import paths that the single `storybook`
  package replaced, and v10 APIs that v11 removed.
---

## Overview

Storybook ships as one published `storybook` package. v10 **consolidated** what used to be ~40 separate `@storybook/*` packages into it, and v11 keeps that layout: 51 subpath exports besides `./package.json`, 12 public ones and 39 under `./internal/*`. This skill grounds Claude in that import surface so it stops generating the outdated `@storybook/addon-actions`, `@storybook/test`, `@storybook/preview-api` imports that training data still shows, and the v10 APIs that v11 removed.

- **Scope:** day-90+ story author on a Storybook 11 React+Vite project (React 18 or 19, Vite 6.3+, 7 or 8, TypeScript 5.9+, 6 or 7, Node 22.12+). Not a setup/install guide — `.storybook/main.ts` framework pick and addon registration are edited quarterly and covered by the official upgrade CLI.
  Versions: `[SRC:code/frameworks/react-vite/package.json:L69]` `[SRC:MIGRATION.md:L1397]`
- **Packages covered:** `storybook` (core, 51 subpaths), `@storybook/react-vite` (framework), `@storybook/react` (renderer), `@storybook/builder-vite` (builder), `@storybook/addon-{a11y,docs,themes,vitest}`.
- **Layer model:** `@storybook/react-vite` (framework) composes `@storybook/react` (renderer) + `@storybook/builder-vite` (builder). Defects go in the correct layer.
- **Source:** `github.com/storybookjs/storybook` @ tag `v11.0.7` (commit `d8b372ae`). `[SRC:code/frameworks/react-vite/src/preset.ts]` `[SRC:code/core/package.json:L48]`

## Quick Start

**Preflight — ALWAYS do this first.** Before writing any Storybook code, read the user's project state to ground your answer:

```bash
cat .storybook/main.ts   # installed version, registered addons, framework in use
cat .storybook/preview.ts # parameters, decorators, globalTypes already set
cat package.json | grep -E '"storybook"|"@storybook/'  # resolved versions
```

If the user's `storybook` dep is `<11.0.0`, STOP and tell them: this skill describes v11, so on an older project some imports and APIs below do not exist and some removed ones still do. `[EXT:https://storybook.js.org/docs/get-started/frameworks/react-vite/]`

**Write a CSF3 story** (the canonical v11 pattern):

```tsx
// Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react-vite';
import { fn, expect } from 'storybook/test';
import { Button } from './Button';

const meta = {
  component: Button,
  args: { onClick: fn() },
  tags: ['autodocs'],
} satisfies Meta<typeof Button>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Primary: Story = {
  args: { label: 'Click me', variant: 'primary' },
};

export const Clicked: Story = {
  args: { label: 'Click me' },
  play: async ({ canvas, userEvent, args }) => {
    const button = canvas.getByRole('button', { name: /click me/i });
    await userEvent.click(button);
    await expect(args.onClick).toHaveBeenCalled();
  },
};
```

**Write a `preview.ts`** — the authoring surface for parameters, decorators, globalTypes, loaders:

```ts
// .storybook/preview.ts
import type { Preview } from '@storybook/react-vite';
import { withThemeByClassName } from '@storybook/addon-themes';

const preview: Preview = {
  parameters: {
    controls: { matchers: { color: /(background|color)$/i } },
    a11y: { test: 'todo' }, // 'off' | 'todo' | 'error'
  },
  decorators: [
    withThemeByClassName({
      themes: { light: '', dark: 'dark' },
      defaultTheme: 'light',
    }),
  ],
  tags: ['autodocs'],
};

export default preview;
```

Sources for the two templates above: `[AST:code/renderers/react/src/public-types.ts:L29]` (CSF types) `[AST:code/renderers/react/src/public-types.ts:L80]` (`Preview`) `[AST:code/core/src/test/spy.ts:L82]` `[SRC:code/core/src/test/index.ts:L35]` (`storybook/test`'s `fn` and its instrumented `expect`) `[AST:code/addons/themes/src/decorators/class-name.decorator.tsx:L19]` (`withThemeByClassName`) `[AST:code/addons/a11y/src/preview.tsx:L118]` (a11y `parameters`) `[SRC:code/renderers/react/template/stories/test-fn.stories.tsx:L25]` (sample).

<!-- [MANUAL:additional-notes-quickstart] -->
<!-- Add custom notes here. This section is preserved during skill updates. -->
<!-- [/MANUAL:additional-notes-quickstart] -->

## Common Workflows

**Author a story with a mock action:**
`import { fn } from 'storybook/test'` → `args: { onClick: fn() }` → assert in `play` with `expect(args.onClick).toHaveBeenCalled()` `[AST:code/core/src/test/spy.ts:L82]` `[SRC:code/core/src/test/index.ts:L35]`

**Write a `play` function (interaction test):**
`play: async ({ canvas, userEvent, args }) => { ... }` — destructure the story context; `canvas` and `userEvent` are typed on it without importing `storybook/test`. Use `canvas.getByRole` / `findByRole`, `await userEvent.click(...)`, `await expect(...)`. `[SRC:code/renderers/react/template/stories/test-fn.stories.tsx:L25]`
The context holds no `argTypes`: reading it in `play`, `render`, a decorator, a loader, `beforeEach` or `afterEach` throws `ArgTypesRemovedFromStoryContextError`. `[SRC:code/core/src/preview-api/modules/store/csf/hideArgTypes.ts:L26]`

**Add a theme decorator globally:**
`decorators: [withThemeByClassName({ themes, defaultTheme })]` in `preview.ts` — or `withThemeByDataAttribute({ themes, defaultTheme })` to set a `data-*` attribute (default `data-theme`) on the parent element instead of a class, or `withThemeFromJSXProvider` to wrap stories in a CSS-in-JS theme provider. `[AST:code/addons/themes/src/decorators/class-name.decorator.tsx:L19]` `[AST:code/addons/themes/src/decorators/data-attribute.decorator.tsx:L19]` `[AST:code/addons/themes/src/decorators/provider.decorator.tsx:L23]`

**Use preview-api hooks inside a decorator or render:**
`import { useState, useArgs, useParameter } from 'storybook/preview-api'` → `const [{ label }, updateArgs] = useArgs()` reads/writes current story args. `[AST:code/core/src/preview-api/index.ts:L5]`

**Test stories in Vitest:**
With `@storybook/addon-vitest`, its `storybookTest` plugin turns every story into a test and applies the `preview.ts` and addon annotations itself. Do **not** call `setProjectAnnotations` in a Vitest setup file there: the call throws `ProjectAnnotationsAlreadyAppliedError`. `[SRC:code/core/src/preview-api/modules/store/csf/portable-stories.ts:L69]` `[SRC:code/addons/vitest/src/vitest-plugin/setup-file-with-project-annotations.ts]` `[SRC:MIGRATION.md:L1665]`

**Use a component portably in plain Vitest or Jest (no addon-vitest):**
`import { composeStories } from '@storybook/react-vite'` (re-exported from `@storybook/react`, which defines `composeStories(csfExports, projectAnnotations?)`) → `const { Primary } = composeStories(stories)` → `render(<Primary />)`. Here `setProjectAnnotations(projectAnnotations)` is still needed, once, in the test setup. Do not take `composeStories` from `storybook/preview-api`: that export is core's renderer-agnostic one, which takes the CSF module, then a required `globalConfig` (the project annotations), then an optional `composeStoryFn`. `[AST:code/renderers/react/src/portable-stories.tsx:L148]` `[SRC:code/frameworks/react-vite/src/index.ts:L1]` `[AST:code/core/src/preview-api/modules/store/csf/portable-stories.ts:L277]` `[SRC:MIGRATION.md:L1665]`

**Author an MDX docs page:**
`import { Meta, Canvas, Controls, Primary, Stories } from '@storybook/addon-docs/blocks'` → `<Meta of={ButtonStories} />` → `<Primary />` / `<Canvas of={ButtonStories.Secondary} />` / `<Controls />` / `<Stories />`. This `Meta` is the doc block, not the React `Meta` type of the templates above. `[SRC:code/addons/docs/src/blocks.ts:L8]` `[AST:code/addons/docs/src/blocks/blocks/Meta.tsx:L15]` `[AST:code/addons/docs/src/blocks/blocks/Canvas.tsx:L107]` `[AST:code/addons/docs/src/blocks/blocks/Controls.tsx:L220]` `[AST:code/addons/docs/src/blocks/blocks/Primary.tsx:L16]` `[AST:code/addons/docs/src/blocks/blocks/Stories.tsx:L31]`

**Verify a story after writing it:**
`npm run storybook` → open `http://localhost:6006` (the dev server opens no browser unless you pass `--open`) → confirm the story renders in the canvas with no console errors → if it has a `play` function, check the Interactions panel shows each step passing. For CI verification run the `storybook` Vitest project that `@storybook/addon-vitest` sets up: `npx vitest --project=storybook`. Do not use `@storybook/test-runner`: Storybook 11 no longer supports it, and the upgrade CLI blocks a project that has it installed. `[SRC:docs/writing-tests/in-ci.mdx:L32]` `[SRC:code/lib/cli-storybook/src/autoblock/block-test-runner.ts:L19]` `[SRC:MIGRATION.md:L1604]`

## Key API Summary

The exports a story author reaches for most, each with the import path v11 uses. Full signatures live in `references/core-api.md`, `references/story-types.md` and `references/doc-blocks.md`.

| Export | Import from | Purpose and key params | Source |
|---|---|---|---|
| `Meta<TCmpOrArgs = Args>` | `@storybook/react-vite` | Type of the default-export meta: `const meta = { component } satisfies Meta<typeof X>` | `[AST:code/renderers/react/src/public-types.ts:L29]` |
| `StoryObj<TMetaOrCmpOrArgs = Args>` | `@storybook/react-vite` | Type of each CSF3 story export: `type Story = StoryObj<typeof meta>` | `[AST:code/renderers/react/src/public-types.ts:L47]` |
| `Decorator<TArgs = StrictArgs>` | `@storybook/react-vite` | `DecoratorFunction<ReactRenderer, TArgs>`: `(Story) => <Wrapper><Story /></Wrapper>` | `[AST:code/renderers/react/src/public-types.ts:L77]` |
| `Preview` | `@storybook/react-vite` | `ProjectAnnotations<ReactRenderer>`, the `.storybook/preview.ts` default export | `[AST:code/renderers/react/src/public-types.ts:L80]` |
| `fn` | `storybook/test` | `fn<T extends Procedure = Procedure>(implementation?: T): Mock<T>`: mock an `args` callback, then assert on it in `play`; a second overload takes a class | `[AST:code/core/src/test/spy.ts:L82]` |
| `expect` | `storybook/test` | Vitest-compatible assertions inside `play` (`await expect(...)`) | `[SRC:code/core/src/test/index.ts:L35]` |
| `userEvent`, `within` | `storybook/test` | Simulate user interactions; scope DOM queries to one element | `[SRC:code/core/src/test/testing-library.ts:L132]` `[SRC:code/core/src/test/testing-library.ts:L119]` |
| `useArgs` | `storybook/preview-api` | `[args, updateArgs, resetArgs]` inside a decorator or `render` | `[AST:code/core/src/preview-api/index.ts:L5]` `[AST:code/core/src/preview-api/modules/addons/hooks.ts:L613]` |
| `composeStories` | `@storybook/react-vite` | `composeStories(csfExports, projectAnnotations?)`: render stories in Vitest or Jest | `[AST:code/renderers/react/src/portable-stories.tsx:L148]` |
| `setProjectAnnotations` | `@storybook/react-vite` | Apply the `preview.ts` annotations once in a plain Vitest or Jest setup file; with `@storybook/addon-vitest` the plugin does it, and the call throws | `[AST:code/renderers/react/src/portable-stories.tsx:L46]` |
| `withThemeByClassName` | `@storybook/addon-themes` | `withThemeByClassName<TRenderer extends Renderer = Renderer>({ themes, defaultTheme, parentSelector = DEFAULT_ELEMENT_SELECTOR }: ClassNameStrategyConfiguration)`: returns a theme-switching decorator; `parentSelector` defaults to `'html'` | `[AST:code/addons/themes/src/decorators/class-name.decorator.tsx:L19]` |
| `create` | `storybook/theming/create` | `create(vars?, rest?)`: build a custom manager or docs theme | `[AST:code/core/src/theming/create.ts:L31]` |
| `Meta`, `Canvas`, `Controls`, `Primary`, `Stories` | `@storybook/addon-docs/blocks` | MDX doc blocks (this `Meta` is the doc block, not the type in the first row): `<Meta of={ButtonStories} />`, `<Canvas of={ButtonStories.Primary} />` | `[SRC:code/addons/docs/src/blocks.ts:L8]` `[AST:code/addons/docs/src/blocks/blocks/Meta.tsx:L15]` `[AST:code/addons/docs/src/blocks/blocks/Canvas.tsx:L107]` `[AST:code/addons/docs/src/blocks/blocks/Controls.tsx:L220]` `[AST:code/addons/docs/src/blocks/blocks/Primary.tsx:L16]` `[AST:code/addons/docs/src/blocks/blocks/Stories.tsx:L31]` |

## v11 Import Corrections (the training-data drift this skill fixes)

If a generated import uses the left column, rewrite it to the right column:

| Old (v9 and earlier / training data) | New (v11 canonical) | Why |
|---|---|---|
| `@storybook/test` | `storybook/test` | Consolidated since v10: no scope prefix, no `-` separator. `[QMD:oms-storybook-react-vite-temporal:issues.md #9b8716]` |
| `@storybook/preview-api` | `storybook/preview-api` | Same consolidation. Hooks (`useArgs`, `useState`, …) all live here now. |
| `@storybook/theming` / `@storybook/actions` / `@storybook/manager-api` | `storybook/theming` / `storybook/actions` / `storybook/manager-api` | Same pattern: all core subpaths drop the `@` prefix. |
| `styled`, `css`, `keyframes`, `useTheme`, `ThemeProvider`, `StorybookTheme` from `storybook/theming` (v10) | `storybook/theming/emotion` | In v11 TypeScript sees only `create`, `themes`, `ThemeVars` and `ThemeVarsPartial` in `storybook/theming`. `[SRC:code/core/package.json:L267]` `[SRC:MIGRATION.md:L815]` |

The full import surface (CSF types, test utilities, preview-api hooks, addon exports, MDX blocks) lives in `references/core-api.md`: the complete v11 import table is the first section of that file. See also `references/story-types.md`, `references/doc-blocks.md`, `references/addons.md`, `references/framework-config.md`.

<!-- [MANUAL:additional-notes-api] -->
<!-- Add custom notes here. This section is preserved during skill updates. -->
<!-- [/MANUAL:additional-notes-api] -->

## v11 Breaking Changes a Story Author Meets

Each of these worked in v10 and fails, or does nothing, in v11. Do not generate the v10 form from training data:

- **`setProjectAnnotations` in an addon-vitest setup file** throws `ProjectAnnotationsAlreadyAppliedError`: delete the call. Plain Vitest and Jest projects still need it. `[SRC:code/core/src/preview-api/modules/store/csf/portable-stories.ts:L69]`
- **`argTypes` in the story context** throws `ArgTypesRemovedFromStoryContextError` in `render`, `play`, decorators, loaders, `beforeEach`, `afterEach` and `docs.source.transform`. `[SRC:code/core/src/preview-api/modules/store/csf/hideArgTypes.ts:L26]`
- **`globalTypes.<name>.defaultValue`** is gone: set the start value in `initialGlobals`. `[SRC:code/core/src/toolbar/types.ts:L46]` `[SRC:MIGRATION.md:L1120]`
- **`parameters.options.storySort` in `preview.ts`** is no longer read: use the `storySorts` array in `main.ts`, such as `storySorts: [{ order: ['Introduction', 'Components'] }]`. `[SRC:code/core/src/core-server/utils/StoryIndexGenerator.ts:L847]` `[SRC:MIGRATION.md:L1796]`
- **`typescript.reactDocgen`** has no effect while `features.docgenServer` is on, which is the React default when a usable `typescript` is installed; the option is deprecated for removal in Storybook 12. `[SRC:code/frameworks/react-vite/src/preset.ts:L22]` `[SRC:code/frameworks/react-vite/src/types.ts:L70]` `[SRC:MIGRATION.md:L1328]`
- **The `provider: 'playwright'` string** of a Vitest browser config: pass `playwright({})` from `@vitest/browser-playwright`. `[SRC:code/addons/vitest/templates/vitest.config.4.template.ts:L25]`
- **`parameters.componentSubtitle`, the `.story` annotation, and the context's `kind` and `story`** are gone: use `parameters.docs.subtitle`, the fields on the story itself, and `title` and `name`. `[SRC:code/addons/docs/src/blocks/blocks/Subtitle.tsx:L37]` `[SRC:code/core/src/csf/story.ts:L538]` `[SRC:code/core/src/csf/story.ts:L18]`

## Key Types (quick-start essentials)

The three types every CSF3 story file needs — just enough for the Quick Start above. `Decorator`, `Loader`, `StoryContext`, and the full generic shapes live in `references/story-types.md`; the `framework` option object `FrameworkOptions` lives in `references/framework-config.md`, and the a11y `test` modes (`'off'`, `'todo'`, `'error'`, typed by the unexported `A11yTest`, so there is no importable test-mode type) in `references/addons.md`.

```ts
// @storybook/react-vite re-exports these from @storybook/react
type Meta<TCmpOrArgs = Args>;      // component metadata — use with `satisfies Meta<typeof X>`
type StoryObj<TMetaOrCmpOrArgs = Args>;  // CSF3 story — `type Story = StoryObj<typeof meta>`, then `export const X: Story = { args: {...} }`
type Preview = ProjectAnnotations<ReactRenderer>;  // shape of .storybook/preview.ts default export
```

`[AST:code/renderers/react/src/public-types.ts:L29]` `[AST:code/renderers/react/src/public-types.ts:L47]` `[AST:code/renderers/react/src/public-types.ts:L80]`

## Architecture at a Glance

Layer model: `@storybook/react-vite` (framework) composes `@storybook/react` (renderer) + `@storybook/builder-vite` (builder). Defect localization: story render failures → renderer; Vite HMR/build failures → builder; `main.ts` framework pick or addon auto-detect → framework; `play` function assertions → `storybook/test`; addon panel missing → the specific addon package. Full layer composition, `main.ts` contract, and `preview.ts` authoring surface live in `references/framework-config.md`. `[SRC:code/frameworks/react-vite/src/index.ts:L1]` `[SRC:code/renderers/react/src/public-types.ts]` `[SRC:code/builders/builder-vite/src/index.ts]`

## CLI

Most Storybook interaction is through the project's own scripts (`npm run storybook`, `npm run build-storybook`). The skill does not add value for first-time setup — those flows are covered by the official CLI. Relevant commands:

```bash
npm run storybook           # dev server (via @storybook/builder-vite); add -- --open to open a browser
npm run build-storybook     # static build → storybook-static/
npx vitest --project=storybook  # run the stories as tests (@storybook/addon-vitest)
npx storybook@latest upgrade  # version bump + automigrations
```

`[EXT:https://storybook.js.org/docs/get-started/frameworks/react-vite/]`

<!-- [MANUAL:additional-notes-cli] -->
<!-- Add custom notes here. This section is preserved during skill updates. -->
<!-- [/MANUAL:additional-notes-cli] -->

## Gotchas

- v10 consolidates @storybook/* sub-packages into one `storybook` package — imports changed (storybook/test, storybook/preview-api, storybook/theming), training data still shows old @storybook/test imports `[SRC:code/core/package.json:L48]`
- CSF2 default-export stories are not v11 style: use CSF3 named exports with `satisfies Meta<typeof X>` `[AST:code/renderers/react/src/public-types.ts:L47]`
- import composeStories/setProjectAnnotations from '@storybook/react-vite' — storybook/preview-api's composeStories is core's renderer-agnostic form and requires a globalConfig argument `[AST:code/core/src/preview-api/modules/store/csf/portable-stories.ts:L277]`

## Full API Reference

The public API surface this skill documents across core (`storybook`), the framework, renderer and builder, and 4 addons lives in `references/core-api.md`, `references/story-types.md`, `references/doc-blocks.md`, `references/framework-config.md` and `references/addons.md`. Exports that a scoped source file declares but no package entry exports are in `references/source-declarations.md`: never import those. Each entry carries `[AST:...]` provenance (a line SKF's ast-grep extractor records) or `[SRC:...]` (a line read by eye). Entry files: `[SRC:code/core/src/test/index.ts]` `[SRC:code/core/src/preview-api/index.ts]` `[SRC:code/core/src/manager-api/index.ts]` `[SRC:code/core/src/theming/create.ts]` `[SRC:code/core/src/theming/emotion.ts]` `[SRC:code/renderers/react/src/public-types.ts]` `[SRC:code/addons/docs/src/blocks.ts]`.

## Full Type Definitions

Full generic signatures for `Meta<T>`, `StoryObj<T>`, `StoryFn<T>`, `Decorator<T>`, `Loader<T>`, `StoryContext<T>`, `Preview`, `StorybookConfig`, and the internal `ComponentAnnotations` / `StoryAnnotations` / `ProjectAnnotations` shapes (with field-level documentation on `args`, `argTypes`, `parameters`, `play`, `render`, `decorators`, `loaders`, `beforeAll`, `tags`) live in `references/story-types.md`. All T1 from `code/renderers/react/src/public-types.ts` and `code/core/src/types/index.ts`.

## Full Integration Patterns

Verbatim CSF3 and CSF4 (which the v11 docs call CSF Next) sample stories from `code/renderers/react/template/stories/`, the full framework/renderer/builder layer composition detail, the `main.ts` / `preview.ts` config contract, addon registration patterns, and portable-stories integration (`composeStories`, with `setProjectAnnotations` where addon-vitest is not used) live in `references/framework-config.md` and `references/csf3-patterns.md`. T1 sources cited throughout.

<!-- [MANUAL:additional-notes-reference] -->
<!-- Add custom notes here. This section is preserved during skill updates. -->
<!-- [/MANUAL:additional-notes-reference] -->
