# CSF Story Types — Full Type Definitions

This reference captures the full generic signatures for CSF types defined in `@storybook/react` (renderer) and re-exported by `@storybook/react-vite` (framework). All T1 from `code/renderers/react/src/public-types.ts` and `code/core/src/types/index.ts`.

## Contents

- [Import source resolution](#import-source-resolution) — where to import from
- [`Preview`](#preview) — `.storybook/preview.ts` default export type
- [`Meta<T>`](#metat) — component metadata type
- [`StoryObj<T>`](#storyobjt) — CSF3 story object type
- [`StoryFn<T>`](#storyfnt) — CSF2 story function type
- [`Decorator<T>`](#decoratort) — story decorator function
- [`Loader<T>`](#loadert) — async data loader
- [`StoryContext<T>`](#storycontextt) — context passed to play/render
- [`ReactRenderer`](#reactrenderer) — renderer type param
- [`Args`, `ArgTypes`, `Parameters`, `StrictArgs`](#args-argtypes-parameters-strictargs) — re-exported base types
- [Portable stories utilities](#portable-stories-utilities) — `composeStory`, `composeStories`, `setProjectAnnotations`
- [CSF4 factory API](#csf4-factory-api) — `__definePreview`, `ReactPreview`, `ReactMeta`, `ReactStory`

## Import source resolution

**For story files, prefer `@storybook/react-vite`:**

```ts
import type { Meta, StoryObj, Decorator, Parameters } from '@storybook/react-vite';
```

This package re-exports every CSF type from `@storybook/react` and adds framework-specific types (`StorybookConfig`, `FrameworkOptions`). Framework-aligned imports make intent explicit and let you swap frameworks (e.g., `@storybook/nextjs-vite`) without changing story code structure. `[SRC:code/frameworks/react-vite/src/index.ts:L1]`

**Importing from `@storybook/react` is also valid** — the types are physically defined there, and this form is common in the Storybook repo's own template stories. `[SRC:code/renderers/react/template/stories/decorators.stories.tsx:L4]`

**Do NOT import CSF types from `storybook/internal/types`** — that path exists but is an internal re-export aimed at non-React renderers. For React authoring, use `@storybook/react-vite` or `@storybook/react`.

## `Preview`

Type for `.storybook/preview.ts` default export.

```ts
// code/renderers/react/src/public-types.ts:80
export type Preview = ProjectAnnotations<ReactRenderer>;
```

`ProjectAnnotations<R>` here is the `storybook/internal/types` interface (`types/modules/story.ts`), which extends CSF's `ProjectAnnotations` (re-exported from `storybook/internal/types` as `BaseProjectAnnotations`) with two renderer hooks. Every field is optional: the `BaseAnnotations` ones (`decorators`, `parameters`, `args`, `argTypes`, `loaders`, `beforeEach`, `afterEach`, `render`, `tags`, `mount`), CSF's project-level ones (`argsEnhancers`, `argTypesEnhancers`, `beforeAll`, `initialGlobals`, `globalTypes`, `applyDecorators`, `runStep`) and the interface's own `testingLibraryRender` and `renderToCanvas`. `[AST:code/renderers/react/src/public-types.ts:L80]` `[AST:code/core/src/types/modules/story.ts:L43]` `[AST:code/core/src/csf/story.ts:L414]` `[AST:code/core/src/csf/story.ts:L340]`

**Usage:**
```ts
import type { Preview } from '@storybook/react-vite';
const preview: Preview = { parameters: {}, decorators: [], tags: ['autodocs'] };
export default preview;
```

## `Meta<T>`

```ts
// code/renderers/react/src/public-types.ts:29
export type Meta<TCmpOrArgs = Args> = [TCmpOrArgs] extends [ComponentType<any>]
  ? ComponentAnnotations<ReactRenderer, ComponentProps<TCmpOrArgs>>
  : ComponentAnnotations<ReactRenderer, TCmpOrArgs>;
```

Metadata to configure stories for a component. When passed a component, infers `args` from `ComponentProps<T>`; otherwise uses the provided args type directly. This is the React `Meta` type; the `Meta` doc block of `@storybook/addon-docs/blocks` is in `doc-blocks.md`. `[AST:code/renderers/react/src/public-types.ts:L29]`

**The `satisfies` vs `as` choice:**

```ts
// PREFERRED — use `satisfies` so `meta.args` retains literal types for StoryObj<typeof meta>
const meta = { component: Button, args: { label: 'x' } } satisfies Meta<typeof Button>;

// Older pattern — still valid but loses narrow arg types
const meta: Meta<typeof Button> = { component: Button, args: { label: 'x' } };
const meta2 = { component: Button } as Meta<typeof Button>;
```

`ComponentAnnotations<R, Args>` — the underlying interface — has these fields, all optional: its own `title`, `id`, `includeStories`, `excludeStories`, `component`, `subcomponents`, `play`, `globals`, and the `BaseAnnotations` ones, `decorators`, `parameters`, `args`, `argTypes`, `loaders`, `beforeEach`, `afterEach`, `render`, `tags`, `mount`. `beforeAll` is not one of them: it is a `ProjectAnnotations` field, set in `preview.ts`. Field-level docs live in `code/core/src/csf/story.ts`, which declares the interface (`code/core/src/types/modules/csf.ts` only re-exports it). `[AST:code/core/src/csf/story.ts:L445]` `[AST:code/core/src/csf/story.ts:L340]` `[SRC:code/core/src/csf/story.ts:L435]`

## `StoryObj<T>`

```ts
// code/renderers/react/src/public-types.ts:47
export type StoryObj<TMetaOrCmpOrArgs = Args> = [TMetaOrCmpOrArgs] extends [
  { render?: ArgsStoryFn<ReactRenderer, any>; component?: infer Component; args?: infer DefaultArgs }
]
  ? Simplify<
      (Component extends ComponentType<any> ? ComponentProps<Component> : unknown) &
      ArgsFromMeta<ReactRenderer, TMetaOrCmpOrArgs>
    > extends infer TArgs
    ? StoryAnnotations<ReactRenderer, AddMocks<TArgs, DefaultArgs>, SetOptional<TArgs, keyof TArgs & keyof DefaultArgs>>
    : never
  : TMetaOrCmpOrArgs extends ComponentType<any>
    ? StoryAnnotations<ReactRenderer, ComponentProps<TMetaOrCmpOrArgs>>
    : StoryAnnotations<ReactRenderer, TMetaOrCmpOrArgs>;
```

The CSF3 story object type. Three overload paths:
1. **Meta-aware:** pass `typeof meta` — args are inferred from the meta's `component` and narrowed by its `args` (via `AddMocks` + `SetOptional`). This is the **preferred v11 pattern**.
2. **Component-aware:** pass `typeof Component` — args are `ComponentProps<Component>`.
3. **Raw args:** pass an args type directly.

`AddMocks<TArgs, DefaultArgs>`, the meta-aware path's args type, is exported too (`@storybook/react`, so `@storybook/react-vite`). Per its comment it "performs a downcast to function types that are mocks, when a mock fn is given to meta args": each arg the meta also sets keeps the meta's type when that is a function, else the component's. `[AST:code/renderers/react/src/public-types.ts:L69]`

```ts
// code/renderers/react/src/public-types.ts:69
export type AddMocks<TArgs, DefaultArgs> = Simplify<{
  [T in keyof TArgs]: T extends keyof DefaultArgs
    ? DefaultArgs[T] extends (...args: any) => any & { mock: {} } // allow any function with a mock object
      ? DefaultArgs[T]
      : TArgs[T]
    : TArgs[T];
}>;
```

`StoryAnnotations<R, Args, RequiredArgs>` has these fields: the `BaseAnnotations` ones (`decorators`, `parameters`, `args`, `argTypes`, `loaders`, `beforeEach`, `afterEach`, `render`, `tags`, `mount`) and its own `name`, `storyName`, `play`, `globals`. v10's deprecated `.story` annotation is gone. All are optional except `args`, which is required when `RequiredArgs` has a required member (the component args the meta does not supply). Same shape as meta minus `title`/`id`/`component`/`subcomponents`/`includeStories`/`excludeStories`, plus `name` and `storyName`. `[AST:code/core/src/csf/story.ts:L538]`

**Canonical v11 story file:**
```ts
import type { Meta, StoryObj } from '@storybook/react-vite';
import { Button } from './Button';

const meta = { component: Button, args: { label: 'x' } } satisfies Meta<typeof Button>;
export default meta;
type Story = StoryObj<typeof meta>;

export const Primary: Story = { args: { label: 'Click me' } };
```

`[AST:code/renderers/react/src/public-types.ts:L47]`

## `StoryFn<T>`

```ts
// code/renderers/react/src/public-types.ts:38
export type StoryFn<TCmpOrArgs = Args> = [TCmpOrArgs] extends [ComponentType<any>]
  ? AnnotatedStoryFn<ReactRenderer, ComponentProps<TCmpOrArgs>>
  : AnnotatedStoryFn<ReactRenderer, TCmpOrArgs>;
```

The **CSF2** story function type. Still exported for backwards compat and for stories that need a function form (e.g., `useState` directly in the story body, without going through `render`). Prefer `StoryObj` + `render` unless you specifically need CSF2 semantics. This is the React `StoryFn`; the CSF `StoryFn` that `storybook/internal/types` exports is another type (`core-api.md`). `[AST:code/renderers/react/src/public-types.ts:L38]`

## `Decorator<T>`

```ts
// code/renderers/react/src/public-types.ts:77
export type Decorator<TArgs = StrictArgs> = DecoratorFunction<ReactRenderer, TArgs>;
```

`[AST:code/renderers/react/src/public-types.ts:L77]`

Its function type is CSF's `DecoratorFunction`, which `storybook/internal/types` exports, with `ReactRenderer` as `TRenderer`:
```ts
// code/core/src/csf/story.ts:324
export type DecoratorFunction<TRenderer extends Renderer = Renderer, TArgs = Args> = (
  fn: PartialStoryFn<TRenderer, TArgs>,
  c: StoryContext<TRenderer, TArgs>
) => TRenderer['storyResult'];
```

`[AST:code/core/src/csf/story.ts:L324]`

For React: returns `JSX.Element`. A decorator wraps the story — it receives `fn`, a function that renders the next decorator (or the story), and `c`, the story context, without `argTypes`.

**Usage:**
```ts
import type { Decorator } from '@storybook/react-vite';

const withPadding: Decorator = (Story) => <div style={{ padding: 16 }}><Story /></div>;
```

## `Loader<T>`

```ts
export type Loader<TArgs = StrictArgs> = LoaderFunction<ReactRenderer, TArgs>;
```

Async function called before a story renders. Returns an object merged into the story context's `loaded` field. Used for fetching data, mocking API state, seeding fixtures. `[AST:code/renderers/react/src/public-types.ts]`

## `StoryContext<T>`

```ts
export type StoryContext<TArgs = StrictArgs> = GenericStoryContext<ReactRenderer, TArgs>;
```

The context object passed to `play`, `render`, `loaders`, `beforeEach`, `afterEach` and decorators. `GenericStoryContext` is CSF's `StoryContext` interface, whose fields are: from `StoryIdentifier`, `componentId`, `title`, `id`, `name`, `tags`; from `StoryContextForEnhancers` without its `argTypes`, `component?`, `subcomponents?`, `parameters`, `initialArgs`; from `Required<StoryContextUpdate>`, `args`, `globals` (plus its `[key: string]: any` index signature); and its own `loaded`, `abortSignal`, `canvasElement`, `hooks`, `originalStoryFn`, `viewMode`, `step`, `context`, `canvas` (Testing Library queries bound to the story), `userEvent` (a `userEvent.setup()` instance), `mount` (for component testing), `reporting`. CSF types `canvas` and `userEvent` itself, so no import of `storybook/test` is needed. `[AST:code/renderers/react/src/public-types.ts:L79]` `[SRC:code/core/src/csf/story.ts:L18]` `[SRC:code/core/src/csf/story.ts:L270]` `[SRC:code/core/src/csf/story.ts:L283]`

**Removed in v11:** reading `context.argTypes` throws `ArgTypesRemovedFromStoryContextError` (the index signature hides it from TypeScript), and the deprecated `kind` and `story` fields are gone: use `title` and `name`. There is no `playUntil` field: that is instrumenter state for the interaction debugger, not story context. `[SRC:code/core/src/preview-api/modules/store/csf/hideArgTypes.ts:L26]`

## `ReactRenderer`

The renderer type parameter for React. It binds `storyResult` to `JSX.Element`, `canvasElement` to `HTMLElement`, etc. Exported for users who need to type generic helpers but rarely referenced in story files. `[AST:code/renderers/react/src/types.ts]`

## `Args`, `ArgTypes`, `Parameters`, `StrictArgs`

```ts
// Re-exported from storybook/internal/types (declared in code/core/src/csf/story.ts)
interface Args { [name: string]: any }
interface StrictArgs { [name: string]: unknown }
type ArgTypes<TArgs = Args> = { [name in keyof TArgs]: InputType };
interface Parameters { [name: string]: any }
```

`Args` is the loose form used for backward compatibility. `StrictArgs` is used inside generic decorators where arg types are not known. `ArgTypes` describes the control schema (input type, options, description, default) per arg; its mapped keys are not optional, so the `argTypes` annotation of a meta or story takes `Partial<ArgTypes<TArgs>>`. `Parameters` is a free-form config bag keyed by addon name (e.g., `parameters.a11y`, `parameters.docs`, `parameters.viewport`). `[AST:code/renderers/react/src/public-types.ts:L21]` `[AST:code/core/src/csf/story.ts:L149]` `[AST:code/core/src/csf/story.ts:L153]` `[AST:code/core/src/csf/story.ts:L158]` `[AST:code/core/src/csf/story.ts:L28]`

## Portable stories utilities

**Canonical import path:** these symbols are **defined** in `code/renderers/react/src/portable-stories.tsx` (the renderer package) and re-exported from `@storybook/react` (`code/renderers/react/src/index.ts`) and `@storybook/react-vite` (`code/frameworks/react-vite/src/index.ts`). For story-authoring code on a React+Vite project, prefer `import { composeStories, setProjectAnnotations } from '@storybook/react-vite'` — framework-aligned and stable across renderer upgrades. `storybook/preview-api` does not re-export these: its `composeStory`, `composeStories` and `setProjectAnnotations` are core's renderer-agnostic functions (`code/core/src/preview-api/index.ts`), with different signatures (see `core-api.md`), meant for non-renderer infrastructure code.

```ts
// code/renderers/react/src/portable-stories.tsx:46
export function setProjectAnnotations(
  projectAnnotations: NamedOrDefaultProjectAnnotations<any> | NamedOrDefaultProjectAnnotations<any>[]
): NormalizedProjectAnnotations<ReactRenderer>;

// code/renderers/react/src/portable-stories.tsx:106
export function composeStory<TArgs extends Args = Args>(
  story: StoryAnnotationsOrFn<ReactRenderer, TArgs>,
  componentAnnotations: Meta<TArgs | any>,
  projectAnnotations?: ProjectAnnotations<ReactRenderer>,
  exportsName?: string
): ComposedStoryFn<ReactRenderer, Partial<TArgs>>;

// code/renderers/react/src/portable-stories.tsx:148
export function composeStories<TModule extends Store_CSFExports<ReactRenderer, any>>(
  csfExports: TModule,
  projectAnnotations?: ProjectAnnotations<ReactRenderer>
): Omit<StoriesWithPartialProps<ReactRenderer, TModule>, keyof Store_CSFExports>;
// `Store_CSFExports` is the internal CSF module shape — narrows `TModule` to a
// real story module (default meta + named story exports) rather than any object
// with a `default: Meta`. The `Omit` key is `keyof Store_CSFExports` (not
// `keyof TModule`) so only the CSF bookkeeping fields are stripped from the
// returned object while the story names are preserved.

export const INTERNAL_DEFAULT_PROJECT_ANNOTATIONS: ProjectAnnotations<ReactRenderer>;
```

**Usage (plain Vitest or Jest setup, once; not with `@storybook/addon-vitest`):**
```ts
// test-setup.ts
import { setProjectAnnotations } from '@storybook/react-vite';
import * as projectAnnotations from './.storybook/preview';

setProjectAnnotations([projectAnnotations]);
```

With `@storybook/addon-vitest` the plugin applies these annotations, and the call throws `ProjectAnnotationsAlreadyAppliedError`. `[SRC:code/core/src/preview-api/modules/store/csf/portable-stories.ts:L69]` `[SRC:MIGRATION.md:L1665]`

**Usage (per test file):**
```ts
import { composeStories } from '@storybook/react-vite';
import * as stories from './Button.stories';
const { Primary } = composeStories(stories);

test('renders', () => {
  render(<Primary />);
  // assertions...
});
```

Sources: `[AST:code/renderers/react/src/portable-stories.tsx:L46]` `[AST:code/renderers/react/src/portable-stories.tsx:L106]` `[AST:code/renderers/react/src/portable-stories.tsx:L148]`

## Manager / Store types (custom panel & toolbar authoring)

These types are needed when you're **writing a manager-side addon** — a toolbar button, sidebar entry, custom panel, or status-store consumer — not when authoring stories. Imported from `storybook/manager-api`, `storybook/internal/types`, or `storybook/viewport` depending on which the symbol lives in.

### Manager API context and state

| Export | Kind | Signature | Source |
|---|---|---|---|
| `Combo` | interface | `{ api: API; state: State }` — the payload `ManagerConsumer` renders its children with | `[AST:code/core/src/manager-api/root.tsx:L116]` |
| `State` | type | `layout.SubState & stories.SubState & refs.SubState & …` — intersection of every manager slice | `[AST:code/core/src/manager-api/root.tsx:L82]` |
| `StoreOptions` | interface | `Options`, the store's `{ persistence: 'none' \| 'session' \| string }` — persistence options passed to `store.set` (exported under this name type-only) | `[AST:code/core/src/manager-api/root.tsx:L77]` `[AST:code/core/src/manager-api/store.ts:L55]` |
| `ManagerContext` | const | `React.Context<{ api: API; state: State }>` — underlying context that `ManagerConsumer` / `useStorybookApi` read | `[AST:code/core/src/manager-api/root.tsx:L80]` |
| `ManagerProviderProps` | type | `RouterData & API_ProviderData<API> & { children: ReactNode \| FC<Combo> }` — `children` is a node or a component that receives the `Combo` | `[AST:code/core/src/manager-api/root.tsx:L121]` |
| `Refs` | type | `API_Refs` — map of composed refs keyed by ref ID | `[AST:code/core/src/manager-api/root.tsx:L340]` |
| `API_EventMap` | interface | `{ [eventId: string]: Listener }` — `api.on(eventId, listener)` event registry | `[AST:code/core/src/manager-api/root.tsx:L344]` |
| `API_KeyCollection` | type | `string[]` — shortcut key sequence representation | `[AST:code/core/src/manager-api/modules/shortcuts.ts:L101]` |

### Story hierarchy (index hash)

Every story/doc/component in the manager is represented as a `HashEntry` keyed by ID. Walking this tree is how toolbar filters, sidebar rendering, and story-picker UIs work.

Import these names from `storybook/manager-api`: its `root.tsx` re-exports the `API_*` types that `code/core/src/types/modules/api-stories.ts` declares under these shorter names (`export type { API_IndexHash as IndexHash, ... }`). `storybook/internal/types` exports only the `API_*` names. Each row cites the alias, then the declaration.

| Export | Kind | Signature | Source |
|---|---|---|---|
| `IndexHash` | interface | `{ [id: string]: API_HashEntry }` — flat manager-side story index (`API_IndexHash`) | `[AST:code/core/src/manager-api/root.tsx:L330]` `[AST:code/core/src/types/modules/api-stories.ts:L93]` |
| `HashEntry` | type | `RootEntry \| GroupEntry \| ComponentEntry \| DocsEntry \| StoryEntry \| TestEntry` — union of all entry kinds (`API_HashEntry`) | `[AST:code/core/src/manager-api/root.tsx:L337]` `[AST:code/core/src/types/modules/api-stories.ts:L80]` |
| `LeafEntry` | type | `DocsEntry \| StoryEntry \| TestEntry` — entries with no children (`API_LeafEntry`) | `[AST:code/core/src/manager-api/root.tsx:L338]` `[AST:code/core/src/types/modules/api-stories.ts:L69]` |
| `RootEntry` | interface | `extends API_BaseEntry { type: 'root'; … }` — top of the hierarchy (`API_RootEntry`) | `[AST:code/core/src/manager-api/root.tsx:L331]` `[AST:code/core/src/types/modules/api-stories.ts:L16]` |
| `GroupEntry` | interface | `extends API_BaseEntry { type: 'group'; … }` — folder/group node (`API_GroupEntry`) | `[AST:code/core/src/manager-api/root.tsx:L332]` `[AST:code/core/src/types/modules/api-stories.ts:L22]` |
| `ComponentEntry` | interface | `extends API_BaseEntry { type: 'component'; … }` — component node grouping its stories (`API_ComponentEntry`) | `[AST:code/core/src/manager-api/root.tsx:L333]` `[AST:code/core/src/types/modules/api-stories.ts:L28]` |
| `DocsEntry` | interface | `extends API_BaseEntry { type: 'docs'; … }` — MDX / Autodocs entry (`API_DocsEntry`) | `[AST:code/core/src/manager-api/root.tsx:L334]` `[AST:code/core/src/types/modules/api-stories.ts:L35]` |
| `StoryEntry` | interface | `extends API_BaseEntry { type: 'story'; … }` — single story (`API_StoryEntry`) | `[AST:code/core/src/manager-api/root.tsx:L335]` `[AST:code/core/src/types/modules/api-stories.ts:L47]` |
| `TestEntry` | interface | `extends Omit<API_StoryEntry, 'subtype' \| 'children' \| 'parent'> { parent: StoryId; subtype: 'test' }` — a story's test (`API_TestEntry`) | `[AST:code/core/src/manager-api/root.tsx:L336]` `[SRC:code/core/src/types/modules/api-stories.ts:L64]` |

### Viewport types (`storybook/viewport`)

| Export | Kind | Signature | Source |
|---|---|---|---|
| `GlobalState` | type | `{ value: string \| undefined; isRotated?: boolean }` — viewport toolbar global state | `[AST:code/core/src/viewport/types.ts:L16]` |
| `ViewportParameters` | interface | `{ viewport?: { disable?: boolean; options: Record<string, Viewport> } }` — story-level viewport config; `options` maps a key to one `Viewport` (`{ name: string; styles: ViewportStyles; type?: ViewportType }`), so it is itself a `ViewportMap` (`Record<string, Viewport>`, `types.ts:L14`) | `[AST:code/core/src/viewport/types.ts:L33]` `[AST:code/core/src/viewport/types.ts:L1]` |
| `ViewportStyles` | interface | `{ height: string; width: string }` — CSS dimensions | `[AST:code/core/src/viewport/types.ts:L9]` |
| `ViewportType` | type | `'desktop' \| 'mobile' \| 'tablet' \| 'watch' \| 'other'` | `[AST:code/core/src/viewport/types.ts:L7]` |
| `InitialViewportKeys` | type | `keyof typeof INITIAL_VIEWPORTS` — keys of the built-in viewport map | `[AST:code/core/src/viewport/defaults.ts:L230]` |
| `Viewport` | interface | `{ name: string; styles: ViewportStyles; type?: ViewportType }` — one viewport definition | `[AST:code/core/src/viewport/types.ts:L1]` |
| `ViewportMap` | type | `Record<string, Viewport>` — viewports keyed by name; `INITIAL_VIEWPORTS` and `MINIMAL_VIEWPORTS` (`core-api.md`) satisfy it | `[AST:code/core/src/viewport/types.ts:L14]` |
| `GlobalStateUpdate` | type | `Partial<GlobalState>` — a partial update of the viewport global | `[AST:code/core/src/viewport/types.ts:L31]` |
| `ViewportGlobals` | interface | `{ viewport?: GlobalState \| GlobalState['value'] }` — the `viewport` global, either the full state or just its `value` | `[AST:code/core/src/viewport/types.ts:L56]` |
| `ViewportTypes` | interface | `{ parameters: ViewportParameters; globals: ViewportGlobals }` — the viewport feature's type bundle (`ViewportGlobals` and `ViewportTypes` are also re-exported from `storybook/internal/csf`, through `core-annotations.ts`) | `[AST:code/core/src/viewport/types.ts:L65]` |

## CSF4 factory API

CSF4 (introduced in v10; the v11 docs call it CSF Next) offers a factory-based alternative to the CSF3 object form. Use it when you want typed `meta.story()` calls with stronger type inference and per-story `test()` methods.

```ts
// code/renderers/react/src/preview.tsx
export function __definePreview<Addons extends PreviewAddonEntry[]>(
  input: { addons: Addons } & ProjectAnnotations<ReactTypes & InferTypes<Addons>>
): ReactPreview<ReactTypes & InferTypes<Addons>>;

export interface ReactPreview<T extends AddonTypes> extends Omit<Preview<ReactTypes & T>, 'meta' | 'type'> {
  type<R>(): ReactPreview<T & R>;  // narrows the preview with extra types, e.g. args not inferred from the component
  meta<TArgs extends Args, Decorators extends DecoratorFunction<ReactTypes & T, any>, TMetaArgKeys extends PropertyKey = never>(
    meta: { render?: ArgsStoryFn<ReactTypes & T, TArgs & T['args']>; component?: ComponentType<TArgs> }
      & MetaInput<ReactTypes & T, TArgs, Decorators, TMetaArgKeys>
  ): ReactMeta<MetaTypes<ReactTypes & T, TArgs, Decorators, TMetaArgKeys>, TMetaArgKeys>;
}

// TMetaArgKeys is the union of the arg names set in meta (v10 had the meta input type here)
export interface ReactMeta<T extends ReactTypes, TMetaArgKeys extends PropertyKey = never> extends Meta<T, TMetaArgKeys> {
  // a render function, or annotations whose render takes no args
  story<TInput extends (() => ReactTypes['storyResult']) | (StoryAnnotations<T, T['args']> & { render: () => ReactTypes['storyResult'] })>(
    story: TInput
  ): ReactStory<T, TInput extends () => ReactTypes['storyResult'] ? { render: TInput } : TInput>;
  // the primary overload: args the meta already sets become optional, any other required arg must be given here
  story<TInput extends Simplify<StoryAnnotations<T, T['args'], StoryArgs<T['args'], TMetaArgKeys>>>>(
    story: TInput
  ): ReactStory<T, TInput>;
  // no argument: it matches only once the meta sets every required arg, else its rest type is [never]
  story(
    ..._args: Partial<T['args']> extends StoryArgs<T['args'], TMetaArgKeys> ? [] : [never]
  ): ReactStory<T, {}>;
  // adds types to the stories made from the returned meta, such as an arg only one story has
  type<S>(): ReactMeta<T & S, TypedMetaArgKeys<TMetaArgKeys, S>>;
}

export interface ReactStory<
  T extends ReactTypes,
  TInput extends { play?: (...args: never[]) => void; render?: (...args: never[]) => T['storyResult'] },
> extends Story<T, TInput> {
  Component: ComponentType<Partial<T['args']>>;  // for portable stories
}
```

An arg of the meta is typed as the component declares it, so a `fn()` arg has no mock API in `play` or `beforeEach`: wrap it, `mocked(args.onClick).mockReturnValue(…)`. `expect(args.onClick)` needs no wrapping. `[AST:code/renderers/react/src/preview.tsx:L52]` `[AST:code/renderers/react/src/preview.tsx:L99]` `[AST:code/renderers/react/src/preview.tsx:L136]` `[AST:code/renderers/react/src/preview.tsx:L232]` `[SRC:MIGRATION.md:L1428]`

`ReactTypes`, which the factory types above build on (`ReactTypes & InferTypes<Addons>`, `T extends ReactTypes`), is a type-only export of `@storybook/react` (`index.ts`, so also of `@storybook/react-vite`): `interface ReactTypes extends ReactRenderer { parameters: ReactParameters }`, where `ReactParameters` (exported by `types.ts`, but not re-exported by `@storybook/react`, whose `index.ts` does not list it) is `{ react?: { rsc?: boolean; rootOptions?: RootOptions } }` (`rsc`: "Whether to enable React Server Components"; `rootOptions`: "Options passed to React root creation", `RootOptions` from `react-dom/client`). `[AST:code/renderers/react/src/types.ts:L33]` `[AST:code/renderers/react/src/types.ts:L19]`

**Usage (CSF4):**
```ts
// .storybook/preview.ts
import { definePreview } from '@storybook/react-vite';  // @storybook/react exports it only as __definePreview
const preview = definePreview({ addons: [], /* config */ });
export default preview;

// Button.stories.ts
import preview from '../.storybook/preview';
import { Button } from './Button';
import { expect, fn } from 'storybook/test';

const meta = preview.meta({ component: Button, args: { onClick: fn() } });
export const Primary = meta.story({ args: { label: 'x' } });
Primary.test('clicks', async ({ canvas, userEvent, args }) => {
  await userEvent.click(canvas.getByRole('button'));
  await expect(args.onClick).toHaveBeenCalled();
});
```

`[AST:code/renderers/react/src/preview.tsx]` `[SRC:code/renderers/react/template/stories/test-fn.stories.tsx:L25]`
