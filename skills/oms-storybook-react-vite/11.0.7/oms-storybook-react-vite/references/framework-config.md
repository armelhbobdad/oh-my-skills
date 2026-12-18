# `@storybook/react-vite` Framework, Renderer, and Builder Layers

The v11 React+Vite stack has **three distinct layers**. Defects and configuration belong in the correct layer — knowing which one prevents tail-chasing when a story fails to render or a `main.ts` option is not picked up. All T1 from `code/frameworks/react-vite/`, `code/renderers/react/`, `code/builders/builder-vite/`.

## Contents

- [Layer model](#layer-model)
- [`@storybook/react-vite` — framework](#storybookreact-vite--framework)
- [`@storybook/react` — renderer](#storybookreact--renderer)
- [`@storybook/builder-vite` — builder](#storybookbuilder-vite--builder)
- [`main.ts` configuration contract](#maints-configuration-contract)
- [`preview.ts` authoring surface](#previewts-authoring-surface)
- [Testing stories with Vitest/Jest](#testing-stories-with-vitestjest)

## Layer model

```
┌──────────────────────────────────────────────────────────┐
│ @storybook/react-vite  (framework — the thing you pick)  │
│  ├── Composes @storybook/react  (renderer)               │
│  └── Drives @storybook/builder-vite  (builder)           │
└──────────────────────────────────────────────────────────┘
```

- **Framework** = the `framework` field in `main.ts`. Picks a renderer + builder pair and wires them together. Re-exports all CSF types from the renderer.
- **Renderer** = the React-specific rendering code. Defines `Meta`, `StoryObj`, `Decorator`, etc. Hosts `composeStories`/`composeStory` for portable stories.
- **Builder** = the Vite dev server + production build. Runs `viteFinal`, handles HMR, bundles `preview.js`.

**Defect localization:**
- Story renders blank or errors mid-render → **renderer** (`@storybook/react`)
- HMR doesn't update, build fails, Vite plugins conflict → **builder** (`@storybook/builder-vite`)
- `main.ts` framework field wrong, addon auto-detection fails, docgen not applied → **framework** (`@storybook/react-vite`)
- `play` function assertion fails → **`storybook/test`** (not a layer — it's a core subpath)
- Addon panel missing → the specific **addon** package

## `@storybook/react-vite` — framework

Source: `code/frameworks/react-vite/`

**Entries:**
- `.` → `src/index.ts`
- `./node` → `src/node/index.ts`
- `./preset` → `src/preset.ts`

### Main entry (`@storybook/react-vite`)

Re-exports **everything** from `@storybook/react`, plus framework-specific additions:

```ts
// code/frameworks/react-vite/src/index.ts
export * from '@storybook/react';
export { __definePreview as definePreview } from '@storybook/react';

export * from './types.ts';
```

`definePreview` is the framework's name for the renderer's `__definePreview`; `@storybook/react` itself exports only `__definePreview`. `./types.ts` supplies `StorybookConfig`, `FrameworkOptions` and `ReactDocgenTypescriptOptions`. `[SRC:code/frameworks/react-vite/src/index.ts:L1]`

Types verified as re-exported from `@storybook/react`: `Meta`, `StoryObj`, `StoryFn`, `Decorator`, `Loader`, `StoryContext`, `Args`, `ArgTypes`, `Parameters`, `StrictArgs`, `ReactRenderer`, `Preview`. Plus portable-stories utilities (`composeStory`, `composeStories`, `setProjectAnnotations`) and CSF4 factory API.

### `./node` entry

For `main.ts` type safety:
```ts
import { defineMain } from '@storybook/react-vite/node';
// or
import type { StorybookConfig } from '@storybook/react-vite';
```

#### `defineMain`

```ts
// code/frameworks/react-vite/src/node/index.ts:3
export function defineMain(config: StorybookConfig): StorybookConfig
```

Identity helper — returns `config` as-is. Exists purely to anchor TypeScript inference at `.storybook/main.ts` so autocomplete and type-checking work on the `framework`, `addons`, and `viteFinal` fields without the user having to annotate the export explicitly.

**Usage:**

```ts
// .storybook/main.ts
import { defineMain } from '@storybook/react-vite/node';

export default defineMain({
  framework: '@storybook/react-vite',
  stories: ['../src/**/*.stories.@(ts|tsx|mdx)'],
  addons: ['@storybook/addon-docs', '@storybook/addon-a11y'],
  viteFinal: async (config) => {
    // config is now typed as InlineConfig — autocomplete works
    return config;
  },
});
```

Equivalent annotation without `defineMain` (also valid, slightly noisier):

```ts
import type { StorybookConfig } from '@storybook/react-vite';
const config: StorybookConfig = { /* ... */ };
export default config;
```

`[AST:code/frameworks/react-vite/src/node/index.ts:L3]`

#### `StorybookConfig`

The `main.ts` config interface (framework-augmented — `framework`, `addons`, `stories`, `viteFinal`, `docs`, `typescript`, `staticDirs`, …). `[AST:code/frameworks/react-vite/src/types.ts:L82]`

### `./preset` entry (internal)

```ts
// code/frameworks/react-vite/src/preset.ts
export const core: PresetProperty<'core'> = {
  builder: import.meta.resolve('@storybook/builder-vite'),
  renderer: import.meta.resolve('@storybook/react/preset'),
};
export const viteFinal: NonNullable<StorybookConfig['viteFinal']> = async (config, options) => {
  const { presets } = options;
  const features = await presets.apply('features', {});
  if (features?.docgenServer) {
    return config; // the docgen service reads component metadata on the server
  }
  // Builder docgen (deprecated): reads `typescript.reactDocgen` through presets.apply('typescript')
  // and adds the react-docgen-typescript or react-docgen plugin, when its optional package is installed
  // ...
};
```

`core` gives the builder and renderer as resolved module URLs (`import.meta.resolve(...)`), not as bare package names. `viteFinal` is typed by the framework's own `StorybookConfig` (`./types.ts`). With `features.docgenServer` on, the React default when a usable `typescript` is installed, it returns the Vite config unchanged. Storybook itself calls this preset during setup — rarely imported by users. `[SRC:code/frameworks/react-vite/src/preset.ts:L10]` `[SRC:code/frameworks/react-vite/src/preset.ts:L18]` `[SRC:code/frameworks/react-vite/src/preset.ts:L22]` `[SRC:code/renderers/react/src/preset.ts:L47]`

## `@storybook/react` — renderer

Source: `code/renderers/react/`

**Entries:**
- `.` → `src/index.ts`
- `./preview` → `src/preview.tsx`

### Main entry (`@storybook/react`)

Definitive source for CSF story types — `Meta`, `StoryObj`, `StoryFn`, `Decorator`, `Loader`, `StoryContext`, `Preview` (see `story-types.md` for full signatures). Also exports:

- `composeStory`, `composeStories`, `setProjectAnnotations`, `INTERNAL_DEFAULT_PROJECT_ANNOTATIONS` (portable stories)
- `__definePreview`, `ReactPreview`, `ReactMeta`, `ReactStory` (CSF4 factory API)
- `ReactTypes`, `ReactDocgenTypescriptParserOptions`, `ReactDocgenTypescriptPropItem` (types; the two docgen ones are described under [Docgen options](#docgen-options))

`[SRC:code/renderers/react/src/index.ts]` `[SRC:code/renderers/react/src/public-types.ts]`

v11 removed the `./experimental-playwright` entry, and with it `createTest` (core's `createPlaywrightTest`): run stories as tests with `@storybook/addon-vitest` instead. `[SRC:code/renderers/react/package.json:L42]`

## `@storybook/builder-vite` — builder

Source: `code/builders/builder-vite/`. Users rarely import from here — the framework drives the builder via `main.ts` `viteFinal`.

### Main entry exports

```ts
// code/builders/builder-vite/src/index.ts
export async function bail(): Promise<void>;
export const changeDetectionAdapter: NonNullable<Builder<Options>['changeDetectionAdapter']>;
export const start: ViteBuilder['start'] = async ({ startTime, options, router, server: devServer }) => …;
export const build: ViteBuilder['build'] = async ({ options }) => …;
export const corePresets = [import.meta.resolve('./preset.js')];
export { withoutVitePlugins } from './utils/without-vite-plugins.ts';
export { hasVitePlugins } from './utils/has-vite-plugins.ts';

// code/builders/builder-vite/src/utils/without-vite-plugins.ts
export const withoutVitePlugins = async <TPlugin>(plugins: TPlugin[] = [], namesToRemove: string[]): Promise<TPlugin[]> => …;
// code/builders/builder-vite/src/utils/has-vite-plugins.ts
export async function hasVitePlugins(plugins: PluginOption[], names: string[]): Promise<boolean>;

export type ViteBuilder = Builder<UserConfig, ViteStats>;
export type ViteFinal = (config: InlineConfig, options: Options) => InlineConfig | Promise<InlineConfig>;
export type StorybookConfigVite = { viteFinal?: ViteFinal };
export type BuilderOptions = {
  viteConfigPath?: string | null;                  // null: load no Vite config file
  configLoader?: 'bundle' | 'runner' | 'native';   // Vite's --configLoader, needs Vite 6.1+
};
```

`start` and `build` each take one object and destructure it: `ViteBuilder` is core's `Builder` interface over Vite's `UserConfig`. `changeDetectionAdapter(options?)` returns the adapter of the dev server `start()` created, or a headless one when you pass `options` without a running server, and throws when it has neither. `[AST:code/builders/builder-vite/src/index.ts:L39]` `[AST:code/builders/builder-vite/src/index.ts:L51]` `[AST:code/builders/builder-vite/src/index.ts:L65]` `[AST:code/builders/builder-vite/src/index.ts:L87]` `[AST:code/builders/builder-vite/src/index.ts:L91]` `[AST:code/builders/builder-vite/src/index.ts:L16]` `[AST:code/builders/builder-vite/src/index.ts:L17]` `[AST:code/builders/builder-vite/src/types.ts:L10]` `[AST:code/builders/builder-vite/src/types.ts:L12]` `[AST:code/builders/builder-vite/src/types.ts:L17]` `[AST:code/builders/builder-vite/src/types.ts:L21]` `[SRC:code/core/src/types/modules/core-common.ts:L335]`

Both plugin helpers work on a plugin array (they resolve async plugins and recurse into nested arrays), not on an `InlineConfig`. `[AST:code/builders/builder-vite/src/utils/without-vite-plugins.ts:L2]` `[AST:code/builders/builder-vite/src/utils/has-vite-plugins.ts:L13]`

## `main.ts` configuration contract

```ts
// .storybook/main.ts
import type { StorybookConfig } from '@storybook/react-vite';

const config: StorybookConfig = {
  framework: '@storybook/react-vite',
  stories: [
    '../src/**/*.mdx',
    '../src/**/*.stories.@(js|jsx|ts|tsx)',
  ],
  addons: [
    '@storybook/addon-docs',
    '@storybook/addon-a11y',
    '@storybook/addon-themes',
    '@storybook/addon-vitest',
  ],
  // Sidebar order: replaces `parameters.options.storySort` of preview.ts
  storySorts: [{ order: ['Introduction', 'Components'] }],
  viteFinal: async (config) => {
    // Customize Vite config
    return config;
  },
};

export default config;
```

### Framework field variants

```ts
// String form — simplest
framework: '@storybook/react-vite';

// Object form — framework options
framework: {
  name: '@storybook/react-vite',
  options: {
    builder: {
      // Vite builder options
    },
  },
};
```

The object form's `options` is `FrameworkOptions = { builder?: BuilderOptions; strictMode?: boolean }`, with the `BuilderOptions` above. v10's `legacyRootApi` is gone. `[AST:code/frameworks/react-vite/src/types.ts:L35]` `[AST:code/frameworks/react-vite/src/types.ts:L82]` `[EXT:https://storybook.js.org/docs/get-started/frameworks/react-vite/]`

### Docgen options

In v11 a server-side docgen service fills the Controls and ArgTypes tables and the source snippets. `features.docgenServer` is on by default for React when a usable `typescript` is installed, so `main.ts` needs no docgen setting. `[SRC:code/renderers/react/src/preset.ts:L47]` `[SRC:MIGRATION.md:L1328]`

`typescript.reactDocgen` (`'react-docgen-typescript' | 'react-docgen' | false`) and `typescript.reactDocgenTypescriptOptions` configure the older builder docgen. Both are `@deprecated` (removed in Storybook 12) and have no effect while `docgenServer` is on. To use them, set `features: { docgenServer: false }` and install the optional peers yourself: `react-docgen`, or `react-docgen-typescript` with `@joshwooding/vite-plugin-react-docgen-typescript`. `[SRC:code/frameworks/react-vite/src/types.ts:L70]` `[SRC:code/frameworks/react-vite/src/preset.ts:L22]` `[SRC:code/frameworks/react-vite/package.json:L69]`

| Export | Kind | Type | Source |
|---|---|---|---|
| `ReactDocgenTypescriptOptions` | type | `ReactDocgenTypescriptParserOptions & { docgenMode?; setDisplayName?: boolean; typePropName?: string; tsconfigPath?: string; compilerOptions?: Record<string, any>; exclude?: string[]; include?: string[]; fileSystemCache?; EXPERIMENTAL_useWatchProgram?: boolean; EXPERIMENTAL_useProjectService?: boolean }`: the type of `reactDocgenTypescriptOptions` (`@storybook/react-vite` only) | `[AST:code/frameworks/react-vite/src/types.ts:L14]` |
| `ReactDocgenTypescriptParserOptions` | interface | The `react-docgen-typescript` parser options, all optional: `propFilter`, `componentNameResolver`, `shouldExtractLiteralValuesFromEnum`, `shouldRemoveUndefinedFromOptional`, `shouldExtractValuesFromUnion`, `shouldSortUnions`, `skipChildrenPropWithoutDoc`, `savePropValueAsString`, `shouldIncludePropTagMap`, `shouldIncludeExpression`, `customComponentTypes`. Deprecated with builder docgen | `[AST:code/renderers/react/src/index.ts:L10]` `[AST:code/renderers/react/src/types.ts:L67]` |
| `ReactDocgenTypescriptPropItem` | interface | `{ name: string; required: boolean; type: { name: string; value?: any; raw?: string }; description: string; defaultValue: any; parent?; declarations?; tags?: object }`: a prop as a `propFilter` function receives it. Deprecated with builder docgen | `[AST:code/renderers/react/src/index.ts:L11]` `[AST:code/renderers/react/src/types.ts:L44]` |

### Available `main.ts` keys (partial)

From the API reference (T3): `framework`, `stories`, `storySorts`, `addons`, `babel`, `babelDefault`, `build`, `core`, `docs`, `env`, `features`, `indexers`, `logLevel`, `managerHead`, `previewAnnotations`, `previewBody`, `previewHead`, `refs`, `staticDirs`, `swc`, `tags`, `typescript`, `viteFinal`, `webpackFinal`. `[EXT:https://storybook.js.org/docs/api]`

## `preview.ts` authoring surface

The brief treats `preview.ts` as **authoring surface**, not config — it is edited weekly during story authoring (not quarterly like `main.ts`).

```ts
// .storybook/preview.ts
import type { Preview, Decorator } from '@storybook/react-vite';
import { withThemeByClassName } from '@storybook/addon-themes';

const withPadding: Decorator = (Story) => (
  <div style={{ padding: 16 }}>
    <Story />
  </div>
);

const preview: Preview = {
  // parameters apply to every story unless overridden
  parameters: {
    controls: { matchers: { color: /(background|color)$/i, date: /Date$/ } },
    a11y: { test: 'todo' },
    docs: { toc: true },
  },

  // decorators wrap every story
  decorators: [
    withPadding,
    withThemeByClassName({ themes: { light: '', dark: 'dark' }, defaultTheme: 'light' }),
  ],

  // globalTypes create toolbar selectors for cross-story globals
  globalTypes: {
    locale: {
      description: 'Locale',
      toolbar: { icon: 'globe', items: ['en', 'fr', 'ja'] },
    },
  },

  // initialGlobals seeds the globals; a globalTypes entry has no `defaultValue` in v11
  initialGlobals: { locale: 'en', backgrounds: { value: 'light' } },

  // loaders run before every story (data fetching, mocks)
  loaders: [
    async () => ({ currentUser: { name: 'Alice' } }),
  ],

  // tags propagate to every story
  tags: ['autodocs'],

  // beforeEach runs before each story's play function
  beforeEach: async () => {
    // setup
  },

  // beforeAll runs once when preview initializes
  beforeAll: async () => {
    // setup
  },
};

export default preview;
```

`[AST:code/renderers/react/src/public-types.ts:L80]` `[SRC:code/core/src/types/index.ts]`

A `globalTypes` entry for the toolbar is `{ name?, description?, toolbar? }`, so its start value goes in `initialGlobals`. `[SRC:code/core/src/toolbar/types.ts:L46]` `[SRC:MIGRATION.md:L1120]` `[AST:code/core/src/backgrounds/types.ts:L47]`

**Preview vs meta vs story:** parameters, decorators, loaders, and tags cascade preview → meta → story, with later levels overriding. Use `preview.ts` for global concerns (theming, a11y, top-level mocks); use meta for per-component concerns; use story for per-variant concerns.

## Testing stories with Vitest/Jest

**With `@storybook/addon-vitest` (the default for React+Vite):** its Vitest plugin runs every story as a test and applies the project annotations itself. The config is in `addons.md`, "Vitest setup wiring". Write no setup file that calls `setProjectAnnotations`: it throws `ProjectAnnotationsAlreadyAppliedError`. `[SRC:code/core/src/preview-api/modules/store/csf/portable-stories.ts:L69]` `[SRC:MIGRATION.md:L1665]`

**Portable stories** reuse stories inside your own plain Vitest or Jest tests, without the addon.

### Setup for plain Vitest or Jest (2 files)

```ts
// vitest.setup.ts — runs ONCE before all tests; only without @storybook/addon-vitest
import { setProjectAnnotations } from '@storybook/react-vite';
import * as projectAnnotations from './.storybook/preview';

setProjectAnnotations([projectAnnotations]);
```

```ts
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    setupFiles: ['./vitest.setup.ts'],
    // ...
  },
});
```

### Per-test-file usage

```ts
// Button.test.tsx
import { test, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import { composeStories } from '@storybook/react-vite';
import * as stories from './Button.stories';

const { Primary, Clicked } = composeStories(stories);

test('Primary renders', () => {
  render(<Primary />);
  expect(screen.getByRole('button')).toBeInTheDocument();
});

test('Clicked runs play function', async () => {
  await Clicked.run();  // executes the story's play function
});
```

`composeStories` applies:
1. The project annotations from `setProjectAnnotations` (globalTypes, top-level decorators, loaders)
2. The meta's annotations (component, args, argTypes, decorators)
3. The story's own annotations

Result: each story export becomes a React component that renders exactly as it would in Storybook. `[AST:code/renderers/react/src/portable-stories.tsx:L46]`

## Theming types (`storybook/theming/emotion`)

Needed when you're authoring a **custom Storybook theme** — either for the manager UI (`.storybook/manager.ts`) or for a custom docs theme. Most story authors never import these — `import { create } from 'storybook/theming/create'` and pass a partial is enough.

Import these types from `storybook/theming/emotion`. Only `ThemeVars` and `ThemeVarsPartial` can also be imported from `storybook/theming` and `storybook/theming/create`. `[SRC:code/core/src/theming/emotion.ts:L30]` `[AST:code/core/src/theming/create.ts:L7]` `[SRC:MIGRATION.md:L815]`

| Export | Kind | Signature | Source |
|---|---|---|---|
| `StorybookTheme` | interface | `{ color: Color; background: Background; typography: Typography; … }` — complete theme object that `convert` and `ensure` build from a `ThemeVars` | `[AST:code/core/src/theming/types.ts:L71]` |
| `ThemeVars` | interface | `extends ThemeVarsBase, ThemeVarsColors {}` — the full theme input object (base + colors) | `[AST:code/core/src/theming/types.ts:L4]` |
| `ThemeVarsPartial` | interface | `extends ThemeVarsBase, Partial<ThemeVarsColors> {}` — partial override accepted by `create()` | `[AST:code/core/src/theming/types.ts:L6]` |
| `ThemeVarsColors` | interface | `{ colorPrimary: string; colorSecondary: string; … }` — complete color palette | `[AST:code/core/src/theming/types.ts:L12]` |
| `Typography` | type | `typeof typography` — fonts, weights, sizes namespace | `[AST:code/core/src/theming/types.ts:L59]` |
| `TextSize` | type | `number \| string` — pixel count or CSS unit | `[AST:code/core/src/theming/types.ts:L63]` |
| `Brand` | interface | `{ title: string \| undefined; url: string \| null \| undefined; image: string \| null \| undefined; target: string \| null \| undefined }` — sidebar brand block; all four keys are required, each accepting `undefined` | `[AST:code/core/src/theming/types.ts:L64]` |
| `Color` | type | `typeof color` — named color tokens (primary, secondary, gold, green, etc.) | `[AST:code/core/src/theming/types.ts:L57]` |
| `Background` | type | `typeof background` — background color tokens (app, bar, content, critical, warning, hoverable) | `[AST:code/core/src/theming/types.ts:L58]` |
| `Animation` | type | `typeof animation` — keyframes and motion tokens | `[AST:code/core/src/theming/types.ts:L60]` |
| `Easing` | type | `typeof easing` — the easing tokens of `theming/animation.ts`, `{ rubber: 'cubic-bezier(0.175, 0.885, 0.335, 1.05)' }`, the type of the theme's `easing` field (`storybook/theming/emotion` exports the type, not the `easing` value) | `[AST:code/core/src/theming/types.ts:L61]` |

**Building a custom theme:**

```ts
// .storybook/custom-theme.ts
import { create } from 'storybook/theming/create';
import type { ThemeVarsPartial } from 'storybook/theming/create';

const overrides: ThemeVarsPartial = {
  base: 'light',
  colorPrimary: '#ff4785',
  colorSecondary: '#1ea7fd',
  brandTitle: 'My Design System',
  brandUrl: 'https://example.com',
  fontBase: '"Helvetica Neue", sans-serif',
};

export default create(overrides);
```

```ts
// .storybook/manager.ts
import { addons } from 'storybook/manager-api';
import customTheme from './custom-theme';

addons.setConfig({ theme: customTheme });
```

`[AST:code/core/src/theming/create.ts:L31]`
