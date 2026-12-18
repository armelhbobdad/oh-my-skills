---
workflowType: 'test-skill'
skillName: 'oms-storybook-react-vite'
skillDir: 'skills/oms-storybook-react-vite/11.0.7/oms-storybook-react-vite'
runId: '20261218T104624Z-7c25d958'
testMode: 'naive'
forgeTier: 'Deep'
hardGate: 'passed'
testResult: 'pass'
score: '100%'
threshold: '80%'
thresholdSource: 'bundled default (80%)'
analysisConfidence: 'full'
docsOnly: false
toolingStatus: 'ok'
workspaceDrift: 'ok'
health_check_dispatched: true
testDate: '2026-12-18T10:46:24Z'
stepsCompleted: ['init', 'detect-mode', 'coverage-check', 'coherence-check', 'external-validators', 'hard-gate', 'score', 'report']
nextWorkflow: 'export-skill'
---

# Test Report: oms-storybook-react-vite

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

**Skill:** oms-storybook-react-vite
**Test Mode:** naive
**Forge Tier:** Deep

**Mode Rationale:** metadata.json's `skill_type` is `single`, an individual skill, so the test measures API surface coverage and checks coherence structurally only, with no coherence category in the score.

**Analysis Plan:**
- Coverage Check: the skill's documented names against the barrels and source of storybookjs/storybook at the pinned commit d8b372ae (v11.0.7), with signature accuracy and type coverage read from source, since the Deep tier has AST access.
- Coherence Check: the structural checks of naive mode (reference files, examples, internal links, migration and documentation sections), which feed the gap report and not a scored category.

## Coverage Analysis

**Tier:** Deep
**Source Access:** full
**Source Path:** /home/armel/.skf/workspace/repos/github.com/storybookjs/storybook
**Workspace Layout:** npm-workspaces
**Denominator:** Stratified scope, denominator: effective_denominator (123 files define its names, 378 exports union)
**Denominator Candidates** (stratified-scope audit trail):
- `stats.effective_denominator`: 377 ← chosen
- `scope.tier_a_include` union: 378
- `scope.include` union: 431
- exports-map subpath union: 2123
- root barrel: 50 (secondary candidate: root-barrel-vs-subpath-union audit)

**Files Analyzed:** 129

### Export Coverage

| Export | Type | Documented | Signature | Source Location | Status |
|--------|------|------------|-----------|-----------------|--------|
| `A11Y_ADDON_ID` | const | yes | - | code/addons/a11y/src/constants.ts:1 | PASS |
| `A11Y_PANEL_ID` | const | yes | - | code/addons/a11y/src/constants.ts:2 | PASS |
| `A11yGlobals` | interface | yes | - | code/addons/a11y/src/types.ts:16 | PASS |
| `A11yParameters` | interface | yes | - | code/addons/a11y/src/params.ts:20 | PASS |
| `A11yReport` | type | yes | - | code/addons/a11y/src/types.ts:5 | PASS |
| `A11yTypes` | interface | yes | - | code/addons/a11y/src/types.ts:55 | PASS |
| `ADDON_ID` | const | yes | - | code/addons/vitest/src/constants.ts:11 | PASS |
| `API_KeyCollection` | - | yes | - | - | WARN |
| `ActionDisplay` | interface | yes | - | code/core/src/actions/models/ActionDisplay.ts:3 | PASS |
| `ActionOptions` | type | yes | - | code/core/src/actions/models/ActionOptions.ts:11 | PASS |
| `ActionsFunction` | interface | yes | - | code/core/src/actions/models/ActionsFunction.ts:4 | PASS |
| `ActionsMap` | type | yes | - | code/core/src/actions/models/ActionsMap.ts:3 | PASS |
| `AddContext` | function | yes | yes | code/addons/docs/src/blocks/blocks/mdx.tsx:27 | PASS |
| `AddMocks` | type | yes | - | code/renderers/react/src/public-types.ts:69 | PASS |
| `Anchor` | function | yes | yes | code/addons/docs/src/blocks/blocks/Anchor.tsx:12 | PASS |
| `AnchorMdx` | function | yes | yes | code/addons/docs/src/blocks/blocks/mdx.tsx:98 | PASS |
| `AnchorProps` | interface | yes | - | code/addons/docs/src/blocks/blocks/Anchor.tsx:8 | PASS |
| `Animation` | type | yes | - | code/core/src/theming/types.ts:60 | PASS |
| `ArgTypes` | const | yes | yes | code/addons/docs/src/blocks/blocks/ArgTypes.tsx:214 | PASS |
| `Args` | - | yes | - | - | WARN |
| `Assertion` | interface | yes | - | code/core/src/test/expect.ts:37 | PASS |
| `Background` | interface | yes | - | code/core/src/backgrounds/types.ts:3 | PASS |
| `BackgroundMap` | type | yes | - | code/core/src/backgrounds/types.ts:8 | PASS |
| `BackgroundTypes` | interface | yes | - | code/core/src/backgrounds/types.ts:56 | PASS |
| `BackgroundsGlobals` | interface | yes | - | code/core/src/backgrounds/types.ts:47 | PASS |
| `BackgroundsParameters` | interface | yes | - | code/core/src/backgrounds/types.ts:21 | PASS |
| `BooleanConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:18 | PASS |
| `BooleanControl` | function | yes | yes | code/addons/docs/src/blocks/controls/Boolean.tsx:127 | PASS |
| `BooleanProps` | type | yes | - | code/addons/docs/src/blocks/controls/Boolean.tsx:114 | PASS |
| `BooleanValue` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:17 | PASS |
| `Brand` | interface | yes | - | code/core/src/theming/types.ts:64 | PASS |
| `BuilderOptions` | type | yes | - | code/builders/builder-vite/src/types.ts:21 | PASS |
| `CLEAR_ID` | const | yes | - | code/core/src/actions/constants.ts:5 | PASS |
| `COMPONENT_TESTING_PANEL_ID` | - | yes | - | - | WARN |
| `CSFFile` | - | yes | - | - | WARN |
| `CYCLIC_KEY` | const | yes | - | code/core/src/actions/constants.ts:6 | PASS |
| `Canvas` | const | yes | yes | code/addons/docs/src/blocks/blocks/Canvas.tsx:107 | PASS |
| `Channel` | - | yes | - | - | WARN |
| `CheckboxControl` | - | yes | yes | - | WARN |
| `ClassNameStrategyConfiguration` | interface | yes | - | code/addons/themes/src/decorators/class-name.decorator.tsx:8 | PASS |
| `ClickEventDetails` | interface | yes | - | code/core/src/highlight/types.ts:63 | PASS |
| `CodeOrSourceMdx` | function | yes | yes | code/addons/docs/src/blocks/blocks/mdx.tsx:39 | PASS |
| `Color` | type | yes | - | code/core/src/theming/types.ts:57 | PASS |
| `ColorConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:22 | PASS |
| `ColorControl` | function | yes | yes | code/addons/docs/src/blocks/controls/index.tsx:14 | PASS |
| `ColorControlProps` | - | yes | - | - | WARN |
| `ColorItem` | function | yes | yes | code/addons/docs/src/blocks/components/ColorPalette.tsx:182 | PASS |
| `ColorPalette` | function | yes | yes | code/addons/docs/src/blocks/components/ColorPalette.tsx:202 | PASS |
| `ColorProps` | type | yes | - | code/addons/docs/src/blocks/controls/index.tsx:10 | PASS |
| `ColorValue` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:20 | PASS |
| `Component` | type | yes | - | code/addons/docs/src/blocks/blocks/types.ts:7 | PASS |
| `ComponentAnnotations` | - | yes | - | - | WARN |
| `ContextObjectWithoutNode` | type | yes | - | code/addons/a11y/src/params.ts:6 | PASS |
| `ContextSpecWithoutNode` | type | yes | - | code/addons/a11y/src/params.ts:16 | PASS |
| `Control` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:94 | PASS |
| `ControlProps` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:3 | PASS |
| `ControlType` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:83 | PASS |
| `Controls` | const | yes | yes | code/addons/docs/src/blocks/blocks/Controls.tsx:220 | PASS |
| `DEFAULT_BACKGROUNDS` | const | yes | - | code/core/src/backgrounds/defaults.ts:3 | PASS |
| `DEFAULT_VIEWPORT` | const | yes | - | code/core/src/viewport/defaults.ts:232 | PASS |
| `DataAttributeStrategyConfiguration` | interface | yes | - | code/addons/themes/src/decorators/data-attribute.decorator.tsx:8 | PASS |
| `DateConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:41 | PASS |
| `DateControl` | function | yes | yes | code/addons/docs/src/blocks/controls/Date.tsx:69 | PASS |
| `DateProps` | type | yes | - | code/addons/docs/src/blocks/controls/Date.tsx:68 | PASS |
| `DateValue` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:40 | PASS |
| `Decorator` | type | yes | - | code/renderers/react/src/public-types.ts:77 | PASS |
| `DecoratorFunction` | type | yes | - | code/core/src/actions/models/DecoratorFunction.ts:1 | PASS |
| `Description` | const | yes | yes | code/addons/docs/src/blocks/blocks/Description.tsx:163 | PASS |
| `DescriptionType` | enum | yes | - | code/addons/docs/src/blocks/blocks/Description.tsx:14 | PASS |
| `Docs` | function | yes | yes | code/addons/docs/src/blocks/blocks/Docs.tsx:17 | PASS |
| `DocsContainer` | function | yes | yes | code/addons/docs/src/blocks/blocks/DocsContainer.tsx:23 | PASS |
| `DocsContainerProps` | interface | yes | - | code/addons/docs/src/blocks/blocks/DocsContainer.tsx:18 | PASS |
| `DocsContext` | const | yes | - | code/addons/docs/src/blocks/blocks/DocsContext.ts:18 | PASS |
| `DocsPage` | function | yes | - | code/addons/docs/src/blocks/blocks/DocsPage.tsx:13 | PASS |
| `DocsProps` | type | yes | - | code/addons/docs/src/blocks/blocks/Docs.tsx:12 | PASS |
| `DocsRenderer` | class | yes | - | code/addons/docs/src/DocsRenderer.tsx:48 | PASS |
| `DocsStory` | const | yes | yes | code/addons/docs/src/blocks/blocks/DocsStory.tsx:42 | PASS |
| `DocsStoryProps` | type | yes | - | code/addons/docs/src/blocks/blocks/types.ts:9 | PASS |
| `DocsTypes` | interface | yes | - | code/addons/docs/src/types.ts:290 | PASS |
| `EVENTS` | const | yes | - | code/core/src/backgrounds/constants.ts:5 | PASS |
| `EVENT_ID` | const | yes | - | code/core/src/actions/constants.ts:4 | PASS |
| `Easing` | type | yes | - | code/core/src/theming/types.ts:61 | PASS |
| `Expect` | interface | yes | - | code/core/src/test/expect.ts:64 | PASS |
| `FilesControl` | function | yes | yes | code/addons/docs/src/blocks/controls/Files.tsx:40 | PASS |
| `FilesControlProps` | interface | yes | - | code/addons/docs/src/blocks/controls/Files.tsx:11 | PASS |
| `FrameworkOptions` | type | yes | - | code/frameworks/react-vite/src/types.ts:35 | PASS |
| `FunctionInterpolation` | type | yes | - | code/core/src/theming/emotion.ts:22 | PASS |
| `GRID_PARAM_KEY` | const | yes | - | code/core/src/backgrounds/constants.ts:3 | PASS |
| `GlobalState` | type | yes | - | code/core/src/backgrounds/types.ts:18 | PASS |
| `GlobalStateUpdate` | type | yes | - | code/core/src/backgrounds/types.ts:19 | PASS |
| `Globals` | - | yes | - | - | WARN |
| `GridConfig` | interface | yes | - | code/core/src/backgrounds/types.ts:10 | PASS |
| `HIGHLIGHT` | const | yes | - | code/core/src/highlight/constants.ts:3 | PASS |
| `HIGHLIGHT_MENU_CLICK` | const | yes | - | code/core/src/highlight/constants.ts:7 | PASS |
| `HandlerFunction` | type | yes | - | code/core/src/actions/models/HandlerFunction.ts:1 | PASS |
| `HeaderMdx` | function | yes | yes | code/addons/docs/src/blocks/blocks/mdx.tsx:242 | PASS |
| `HeadersMdx` | const | yes | - | code/addons/docs/src/blocks/blocks/mdx.tsx:259 | PASS |
| `Heading` | const | yes | yes | code/addons/docs/src/blocks/blocks/Heading.tsx:36 | PASS |
| `HeadingProps` | interface | yes | - | code/addons/docs/src/blocks/blocks/Heading.tsx:12 | PASS |
| `HighlightMenuItem` | interface | yes | - | code/core/src/highlight/types.ts:24 | PASS |
| `HighlightOptions` | interface | yes | - | code/core/src/highlight/types.ts:44 | PASS |
| `HighlightTypes` | interface | yes | - | code/core/src/highlight/types.ts:3 | PASS |
| `HooksContext` | class | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:35 | PASS |
| `INITIAL_VIEWPORTS` | const | yes | - | code/core/src/viewport/defaults.ts:3 | PASS |
| `INTERNAL_DEFAULT_PROJECT_ANNOTATIONS` | const | yes | - | code/renderers/react/src/portable-stories.tsx:58 | PASS |
| `IconGallery` | function | yes | yes | code/addons/docs/src/blocks/components/IconGallery.tsx:74 | PASS |
| `IconItem` | function | yes | yes | code/addons/docs/src/blocks/components/IconGallery.tsx:62 | PASS |
| `IncludeExcludeOptions` | - | yes | - | - | WARN |
| `InitialViewportKeys` | type | yes | - | code/core/src/viewport/defaults.ts:230 | PASS |
| `Interpolation` | type | yes | - | code/core/src/theming/emotion.ts:23 | PASS |
| `Loader` | type | yes | - | code/renderers/react/src/public-types.ts:78 | PASS |
| `LoaderFunction` | - | yes | - | - | WARN |
| `MINIMAL_VIEWPORTS` | const | yes | - | code/core/src/viewport/defaults.ts:234 | PASS |
| `Markdown` | const | yes | yes | code/addons/docs/src/blocks/blocks/Markdown.tsx:55 | PASS |
| `MaybeMocked` | - | yes | - | - | WARN |
| `MaybeMockedDeep` | - | yes | - | - | WARN |
| `MaybePartiallyMocked` | - | yes | - | - | WARN |
| `MaybePartiallyMockedDeep` | - | yes | - | - | WARN |
| `Meta` | function | yes | yes | code/addons/docs/src/blocks/blocks/Meta.tsx:15 | PASS |
| `Mock` | interface | yes | - | code/core/src/test/spy.ts:77 | PASS |
| `MockInstance` | - | yes | - | - | WARN |
| `NormalizedComponentAnnotations` | - | yes | - | - | WARN |
| `NormalizedOptionsConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:74 | PASS |
| `NormalizedProjectAnnotations` | - | yes | - | - | WARN |
| `NormalizedStoryAnnotations` | - | yes | - | - | WARN |
| `NumberConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:44 | PASS |
| `NumberControl` | function | yes | yes | code/addons/docs/src/blocks/controls/Number.tsx:28 | PASS |
| `NumberValue` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:43 | PASS |
| `ObjectConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:53 | PASS |
| `ObjectControl` | function | yes | yes | code/addons/docs/src/blocks/controls/Object.tsx:317 | PASS |
| `ObjectProps` | type | yes | - | code/addons/docs/src/blocks/controls/Object.tsx:315 | PASS |
| `ObjectValue` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:52 | PASS |
| `Of` | type | yes | - | code/addons/docs/src/blocks/blocks/useOf.ts:11 | PASS |
| `Options` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:60 | PASS |
| `OptionsArray` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:58 | PASS |
| `OptionsConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:69 | PASS |
| `OptionsControl` | function | yes | yes | code/addons/docs/src/blocks/controls/options/Options.tsx:50 | PASS |
| `OptionsControlType` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:61 | PASS |
| `OptionsMultiSelection` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:56 | PASS |
| `OptionsObject` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:59 | PASS |
| `OptionsProps` | type | yes | - | code/addons/docs/src/blocks/controls/options/Options.tsx:49 | PASS |
| `OptionsSelection` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:57 | PASS |
| `OptionsSingleSelection` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:55 | PASS |
| `PANEL_ID` | const | yes | - | code/core/src/actions/constants.ts:3 | PASS |
| `PARAM_KEY` | const | yes | - | code/addons/a11y/src/constants.ts:3 | PASS |
| `PRIMARY_STORY` | const | yes | - | code/addons/docs/src/blocks/blocks/types.ts:3 | PASS |
| `Parameters` | - | yes | - | - | WARN |
| `PlayFunction` | - | yes | - | - | WARN |
| `PreparedStory` | - | yes | - | - | WARN |
| `PresetColor` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:21 | PASS |
| `Preview` | class | yes | - | code/core/src/preview-api/modules/preview-web/Preview.tsx:60 | PASS |
| `PreviewWeb` | class | yes | - | code/core/src/preview-api/modules/preview-web/PreviewWeb.tsx:9 | PASS |
| `PreviewWithSelection` | class | yes | - | code/core/src/preview-api/modules/preview-web/PreviewWithSelection.tsx:94 | PASS |
| `Primary` | const | yes | yes | code/addons/docs/src/blocks/blocks/Primary.tsx:16 | PASS |
| `ProjectAnnotations` | - | yes | - | - | WARN |
| `PropDescriptor` | type | yes | - | code/core/src/preview-api/modules/store/filterArgTypes.ts:5 | PASS |
| `ProviderStrategyConfiguration` | interface | yes | - | code/addons/themes/src/decorators/provider.decorator.tsx:13 | PASS |
| `PureArgsTable` | function | yes | yes | code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:337 | PASS |
| `REMOVE_HIGHLIGHT` | const | yes | - | code/core/src/highlight/constants.ts:4 | PASS |
| `RESET_HIGHLIGHT` | const | yes | - | code/core/src/highlight/constants.ts:5 | PASS |
| `RESPONSIVE_VIEWPORT_VALUE` | const | yes | - | code/core/src/viewport/constants.ts:7 | PASS |
| `RadioControl` | - | yes | yes | - | WARN |
| `RangeConfig` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:50 | PASS |
| `RangeControl` | function | yes | yes | code/addons/docs/src/blocks/controls/Range.tsx:178 | PASS |
| `ReactDocgenTypescriptOptions` | type | yes | - | code/frameworks/react-vite/src/types.ts:14 | PASS |
| `ReactDocgenTypescriptParserOptions` | interface | yes | - | code/renderers/react/src/types.ts:67 | PASS |
| `ReactDocgenTypescriptPropItem` | interface | yes | - | code/renderers/react/src/types.ts:44 | PASS |
| `ReactMeta` | interface | yes | - | code/renderers/react/src/preview.tsx:136 | PASS |
| `ReactPreview` | interface | yes | - | code/renderers/react/src/preview.tsx:99 | PASS |
| `ReactRenderer` | interface | yes | - | code/renderers/react/src/types.ts:8 | PASS |
| `ReactStory` | interface | yes | - | code/renderers/react/src/preview.tsx:232 | PASS |
| `ReactTypes` | interface | yes | - | code/renderers/react/src/types.ts:33 | PASS |
| `RenderContext` | - | yes | - | - | WARN |
| `RenderToCanvas` | - | yes | - | - | WARN |
| `Report` | interface | yes | - | code/core/src/preview-api/modules/store/reporter-api.ts:1 | PASS |
| `ReporterAPI` | class | yes | - | code/core/src/preview-api/modules/store/reporter-api.ts:8 | PASS |
| `SCROLL_INTO_VIEW` | const | yes | - | code/core/src/highlight/constants.ts:6 | PASS |
| `SelectControl` | - | yes | yes | - | WARN |
| `SelectionStore` | interface | yes | - | code/core/src/preview-api/modules/preview-web/SelectionStore.ts:17 | PASS |
| `SelectorWithoutNode` | type | yes | - | code/addons/a11y/src/params.ts:3 | PASS |
| `SeparatorOptions` | - | yes | - | - | WARN |
| `SortType` | type | yes | - | code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:200 | PASS |
| `Source` | const | yes | yes | code/addons/docs/src/blocks/blocks/Source.tsx:287 | PASS |
| `SourceContainer` | function | yes | yes | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:46 | PASS |
| `SourceContext` | const | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:33 | PASS |
| `SourceContextProps` | interface | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:28 | PASS |
| `SourceItem` | interface | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:18 | PASS |
| `SourceParameters` | type | yes | - | code/addons/docs/src/blocks/blocks/Source.tsx:19 | PASS |
| `SourceProps` | type | yes | - | code/addons/docs/src/blocks/blocks/Source.tsx:31 | PASS |
| `StoreOptions` | - | yes | - | - | WARN |
| `Stories` | const | yes | yes | code/addons/docs/src/blocks/blocks/Stories.tsx:31 | PASS |
| `Story` | const | yes | yes | code/addons/docs/src/blocks/blocks/Story.tsx:135 | PASS |
| `StoryAnnotations` | - | yes | - | - | WARN |
| `StoryContext` | type | yes | - | code/renderers/react/src/public-types.ts:79 | PASS |
| `StoryFn` | type | yes | - | code/renderers/react/src/public-types.ts:38 | PASS |
| `StoryObj` | type | yes | - | code/renderers/react/src/public-types.ts:47 | PASS |
| `StoryProps` | type | yes | - | code/addons/docs/src/blocks/blocks/Story.tsx:61 | PASS |
| `StorySources` | type | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:26 | PASS |
| `StoryStore` | class | yes | - | code/core/src/preview-api/modules/store/StoryStore.ts:74 | PASS |
| `StorybookConfig` | type | yes | - | code/frameworks/react-vite/src/types.ts:82 | PASS |
| `StorybookConfigVite` | type | yes | - | code/builders/builder-vite/src/types.ts:17 | PASS |
| `StorybookParameters` | - | yes | - | - | WARN |
| `StorybookTheme` | interface | yes | - | code/core/src/theming/types.ts:71 | PASS |
| `StrictArgs` | - | yes | - | - | WARN |
| `Subheading` | const | yes | yes | code/addons/docs/src/blocks/blocks/Subheading.tsx:25 | PASS |
| `Subtitle` | const | yes | yes | code/addons/docs/src/blocks/blocks/Subtitle.tsx:44 | PASS |
| `TOOL_ID` | const | yes | - | code/core/src/viewport/constants.ts:4 | PASS |
| `TableOfContents` | function | yes | - | code/addons/docs/src/blocks/components/TableOfContents.tsx:163 | PASS |
| `Tag` | const | yes | - | code/core/src/shared/constants/tags.ts:4 | PASS |
| `TextConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:79 | PASS |
| `TextControl` | function | yes | yes | code/addons/docs/src/blocks/controls/Text.tsx:23 | PASS |
| `TextProps` | type | yes | - | code/addons/docs/src/blocks/controls/Text.tsx:11 | PASS |
| `TextSize` | type | yes | - | code/core/src/theming/types.ts:63 | PASS |
| `TextValue` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:78 | PASS |
| `ThemeAddonState` | - | yes | - | - | WARN |
| `ThemeVars` | interface | yes | - | code/core/src/theming/types.ts:4 | PASS |
| `ThemeVarsColors` | interface | yes | - | code/core/src/theming/types.ts:12 | PASS |
| `ThemeVarsPartial` | interface | yes | - | code/core/src/theming/types.ts:6 | PASS |
| `ThemesGlobals` | interface | yes | - | code/addons/themes/src/types.ts:20 | PASS |
| `ThemesParameters` | - | yes | - | - | WARN |
| `ThemesTypes` | interface | yes | - | code/addons/themes/src/types.ts:25 | PASS |
| `Title` | const | yes | yes | code/addons/docs/src/blocks/blocks/Title.tsx:56 | PASS |
| `Typeset` | function | yes | yes | code/addons/docs/src/blocks/components/Typeset.tsx:50 | PASS |
| `Typography` | type | yes | - | code/core/src/theming/types.ts:59 | PASS |
| `UNKNOWN_ARGS_HASH` | const | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:44 | PASS |
| `Unstyled` | const | yes | yes | code/addons/docs/src/blocks/blocks/Unstyled.tsx:9 | PASS |
| `UrlStore` | class | yes | - | code/core/src/preview-api/modules/preview-web/UrlStore.ts:106 | PASS |
| `UserEvent` | interface | yes | - | code/core/src/test/testing-library.ts:128 | PASS |
| `UserEventObject` | type | yes | - | code/core/src/test/index.ts:12 | PASS |
| `View` | interface | yes | - | code/core/src/preview-api/modules/preview-web/View.ts:3 | PASS |
| `ViewMode` | - | yes | - | - | WARN |
| `Viewport` | interface | yes | - | code/core/src/viewport/types.ts:1 | PASS |
| `ViewportGlobals` | interface | yes | - | code/core/src/viewport/types.ts:56 | PASS |
| `ViewportMap` | type | yes | - | code/core/src/viewport/types.ts:14 | PASS |
| `ViewportParameters` | interface | yes | - | code/core/src/viewport/types.ts:33 | PASS |
| `ViewportStyles` | interface | yes | - | code/core/src/viewport/types.ts:9 | PASS |
| `ViewportType` | type | yes | - | code/core/src/viewport/types.ts:7 | PASS |
| `ViewportTypes` | interface | yes | - | code/core/src/viewport/types.ts:65 | PASS |
| `ViteBuilder` | type | yes | - | code/builders/builder-vite/src/types.ts:10 | PASS |
| `ViteFinal` | type | yes | - | code/builders/builder-vite/src/types.ts:12 | PASS |
| `WebRenderer` | - | yes | - | - | WARN |
| `WebView` | class | yes | - | code/core/src/preview-api/modules/preview-web/WebView.ts:41 | PASS |
| `Wrapper` | const | yes | yes | code/addons/docs/src/blocks/blocks/Wrapper.tsx:10 | PASS |
| `__definePreview` | function | yes | yes | code/renderers/react/src/preview.tsx:52 | PASS |
| `action` | function | yes | yes | code/core/src/actions/runtime/action.ts:48 | PASS |
| `actions` | function | yes | yes | code/core/src/actions/runtime/actions.ts:5 | PASS |
| `addons` | const | yes | - | code/core/src/preview-api/modules/addons/main.ts:61 | PASS |
| `applyHooks` | function | yes | yes | code/core/src/preview-api/modules/addons/hooks.ts:183 | PASS |
| `argsHash` | function | yes | yes | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:14 | PASS |
| `assertIsFn` | function | yes | yes | code/addons/docs/src/blocks/blocks/mdx.tsx:19 | PASS |
| `background` | const | yes | - | code/core/src/theming/base.ts:44 | PASS |
| `buildQueries` | function | yes | yes | code/core/src/test/testing-library.ts:49 | PASS |
| `clearAllMocks` | function | yes | yes | code/core/src/test/spy.ts:227 | PASS |
| `clearChannel` | - | yes | - | - | WARN |
| `color` | const | yes | - | code/core/src/theming/base.ts:1 | PASS |
| `combineArgs` | function | yes | yes | code/core/src/preview-api/modules/store/args.ts:86 | PASS |
| `combineParameters` | function | yes | yes | code/core/src/manager-api/root.tsx:127 | PASS |
| `combineTags` | - | yes | - | - | WARN |
| `composeConfigs` | function | yes | yes | code/core/src/preview-api/modules/store/csf/composeConfigs.ts:40 | PASS |
| `composeStepRunners` | function | yes | yes | code/core/src/preview-api/modules/store/csf/stepRunners.ts:27 | PASS |
| `composeStories` | function | yes | yes | code/core/src/preview-api/modules/store/csf/portable-stories.ts:277 | PASS |
| `composeStory` | function | yes | yes | code/core/src/preview-api/modules/store/csf/portable-stories.ts:88 | PASS |
| `config` | const | yes | - | code/core/src/actions/runtime/configureActions.ts:3 | PASS |
| `configure` | function | yes | yes | code/core/src/test/testing-library.ts:50 | PASS |
| `configureActions` | function | yes | - | code/core/src/actions/runtime/configureActions.ts:9 | PASS |
| `convert` | function | yes | yes | code/core/src/theming/convert.ts:78 | PASS |
| `core` | - | yes | - | - | WARN |
| `create` | function | yes | yes | code/core/src/theming/create.ts:31 | PASS |
| `createEvent` | const | yes | yes | code/core/src/test/testing-library.ts:51 | PASS |
| `createGlobal` | const | yes | - | code/core/src/theming/global.ts:112 | PASS |
| `createReset` | const | yes | - | code/core/src/theming/global.ts:38 | PASS |
| `darken` | const | yes | - | code/core/src/theming/utils.ts:58 | PASS |
| `decorateStory` | function | yes | yes | code/core/src/preview-api/modules/store/decorators.ts:10 | PASS |
| `default` | function | yes | - | code/addons/vitest/src/vitest-plugin/index.ts:201 | PASS |
| `defaultDecorateStory` | function | yes | yes | code/core/src/preview-api/modules/store/decorators.ts:47 | PASS |
| `defineMain` | function | yes | yes | code/frameworks/react-vite/src/node/index.ts:3 | PASS |
| `definePreviewAddon` | - | yes | - | - | WARN |
| `emitTransformCode` | function | yes | yes | code/core/src/preview-api/modules/preview-web/emitTransformCode.ts:15 | PASS |
| `ensure` | function | yes | yes | code/core/src/theming/ensure.ts:10 | PASS |
| `ensureChannel` | - | yes | - | - | WARN |
| `expect` | const | yes | yes | code/core/src/test/index.ts:35 | PASS |
| `experimental_MockUniversalStore` | - | yes | - | - | WARN |
| `experimental_getStatusStore` | - | yes | - | - | WARN |
| `experimental_getTestProviderStore` | - | yes | - | - | WARN |
| `experimental_useStatusStore` | - | yes | - | - | WARN |
| `experimental_useTestProviderStore` | - | yes | - | - | WARN |
| `extractTitle` | function | yes | yes | code/addons/docs/src/blocks/blocks/Title.tsx:25 | PASS |
| `filterArgTypes` | function | yes | yes | code/core/src/preview-api/modules/store/filterArgTypes.ts:10 | PASS |
| `findAllByAltText` | function | yes | yes | code/core/src/test/testing-library.ts:53 | PASS |
| `findAllByDisplayValue` | function | yes | yes | code/core/src/test/testing-library.ts:54 | PASS |
| `findAllByLabelText` | function | yes | yes | code/core/src/test/testing-library.ts:55 | PASS |
| `findAllByPlaceholderText` | function | yes | yes | code/core/src/test/testing-library.ts:56 | PASS |
| `findAllByRole` | function | yes | yes | code/core/src/test/testing-library.ts:57 | PASS |
| `findAllByTestId` | function | yes | yes | code/core/src/test/testing-library.ts:58 | PASS |
| `findAllByText` | function | yes | yes | code/core/src/test/testing-library.ts:59 | PASS |
| `findAllByTitle` | function | yes | yes | code/core/src/test/testing-library.ts:60 | PASS |
| `findByAltText` | function | yes | yes | code/core/src/test/testing-library.ts:61 | PASS |
| `findByDisplayValue` | function | yes | yes | code/core/src/test/testing-library.ts:62 | PASS |
| `findByLabelText` | function | yes | yes | code/core/src/test/testing-library.ts:63 | PASS |
| `findByPlaceholderText` | function | yes | yes | code/core/src/test/testing-library.ts:64 | PASS |
| `findByRole` | function | yes | yes | code/core/src/test/testing-library.ts:65 | PASS |
| `findByTestId` | function | yes | yes | code/core/src/test/testing-library.ts:66 | PASS |
| `findByText` | function | yes | yes | code/core/src/test/testing-library.ts:67 | PASS |
| `findByTitle` | function | yes | yes | code/core/src/test/testing-library.ts:68 | PASS |
| `fireEvent` | const | yes | - | code/core/src/test/testing-library.ts:52 | PASS |
| `fn` | function | yes | yes | code/core/src/test/spy.ts:82 | PASS |
| `format` | function | yes | yes | code/addons/docs/src/blocks/controls/Number.tsx:22 | PASS |
| `formatDate` | function | yes | yes | code/addons/docs/src/blocks/controls/Date.tsx:26 | PASS |
| `formatTime` | function | yes | yes | code/addons/docs/src/blocks/controls/Date.tsx:34 | PASS |
| `getAllByAltText` | function | yes | yes | code/core/src/test/testing-library.ts:69 | PASS |
| `getAllByDisplayValue` | function | yes | yes | code/core/src/test/testing-library.ts:70 | PASS |
| `getAllByLabelText` | function | yes | yes | code/core/src/test/testing-library.ts:71 | PASS |
| `getAllByPlaceholderText` | function | yes | yes | code/core/src/test/testing-library.ts:72 | PASS |
| `getAllByRole` | function | yes | yes | code/core/src/test/testing-library.ts:73 | PASS |
| `getAllByTestId` | function | yes | yes | code/core/src/test/testing-library.ts:74 | PASS |
| `getAllByText` | function | yes | yes | code/core/src/test/testing-library.ts:75 | PASS |
| `getAllByTitle` | function | yes | yes | code/core/src/test/testing-library.ts:76 | PASS |
| `getByAltText` | function | yes | yes | code/core/src/test/testing-library.ts:77 | PASS |
| `getByDisplayValue` | function | yes | yes | code/core/src/test/testing-library.ts:78 | PASS |
| `getByLabelText` | function | yes | yes | code/core/src/test/testing-library.ts:79 | PASS |
| `getByPlaceholderText` | function | yes | yes | code/core/src/test/testing-library.ts:80 | PASS |
| `getByRole` | function | yes | yes | code/core/src/test/testing-library.ts:81 | PASS |
| `getByTestId` | function | yes | yes | code/core/src/test/testing-library.ts:82 | PASS |
| `getByText` | function | yes | yes | code/core/src/test/testing-library.ts:83 | PASS |
| `getByTitle` | function | yes | yes | code/core/src/test/testing-library.ts:84 | PASS |
| `getChannel` | - | yes | - | - | WARN |
| `getConfig` | function | yes | yes | code/core/src/test/testing-library.ts:85 | PASS |
| `getCsfFactoryAnnotations` | function | yes | yes | code/core/src/preview-api/modules/store/csf/csf-factory-utils.ts:10 | PASS |
| `getDefaultNormalizer` | function | yes | yes | code/core/src/test/testing-library.ts:86 | PASS |
| `getElementError` | function | yes | yes | code/core/src/test/testing-library.ts:87 | PASS |
| `getNodeText` | function | yes | yes | code/core/src/test/testing-library.ts:88 | PASS |
| `getPreferredColorScheme` | function | yes | - | code/core/src/theming/utils.ts:62 | PASS |
| `getQueriesForElement` | function | yes | yes | code/core/src/test/testing-library.ts:89 | PASS |
| `getRoles` | function | yes | yes | code/core/src/test/testing-library.ts:90 | PASS |
| `getStoryId` | function | yes | yes | code/addons/docs/src/blocks/blocks/Story.tsx:63 | PASS |
| `getStoryProps` | function | yes | yes | code/addons/docs/src/blocks/blocks/Story.tsx:76 | PASS |
| `getSuggestedQuery` | function | yes | yes | code/core/src/test/testing-library.ts:91 | PASS |
| `hasVitePlugins` | function | yes | yes | code/builders/builder-vite/src/utils/has-vite-plugins.ts:13 | PASS |
| `hideArgTypes` | function | no | - | code/core/src/preview-api/modules/store/csf/hideArgTypes.ts:12 | WARN |
| `ignoreSsrWarning` | const | yes | - | code/core/src/theming/emotion.ts:46 | PASS |
| `inferControls` | function | yes | yes | code/core/src/preview-api/modules/store/inferControls.ts:76 | PASS |
| `initializeThemeState` | function | yes | yes | code/addons/themes/src/decorators/helpers.ts:15 | PASS |
| `installNoopChannel` | - | yes | - | - | WARN |
| `internal_UniversalStore` | - | yes | - | - | WARN |
| `internal_useUniversalStore` | - | yes | - | - | WARN |
| `isExportStory` | - | yes | - | - | WARN |
| `isInaccessible` | function | yes | yes | code/core/src/test/testing-library.ts:92 | PASS |
| `isMeta` | - | yes | - | - | WARN |
| `isMockFunction` | - | yes | yes | code/core/src/test/spy.ts | PASS |
| `isStory` | - | yes | - | - | WARN |
| `lighten` | const | yes | - | code/core/src/theming/utils.ts:57 | PASS |
| `logDOM` | function | yes | yes | code/core/src/test/testing-library.ts:93 | PASS |
| `logRoles` | function | yes | yes | code/core/src/test/testing-library.ts:94 | PASS |
| `makeDecorator` | function | yes | - | code/core/src/preview-api/modules/addons/make-decorator.ts:44 | PASS |
| `merge` | - | yes | - | - | WARN |
| `mocked` | function | yes | yes | code/core/src/test/spy.ts:272 | PASS |
| `mocks` | const | yes | - | code/core/src/test/spy.ts:28 | PASS |
| `normalizeArrays` | function | yes | yes | code/core/src/preview-api/modules/store/csf/normalizeArrays.ts:1 | PASS |
| `normalizeOptions` | function | yes | yes | code/addons/docs/src/blocks/controls/options/Options.tsx:21 | PASS |
| `normalizeProjectAnnotations` | function | yes | yes | code/core/src/preview-api/modules/store/csf/normalizeProjectAnnotations.ts:17 | PASS |
| `normalizeStory` | function | yes | yes | code/core/src/preview-api/modules/store/csf/normalizeStory.ts:15 | PASS |
| `onMockCall` | function | yes | yes | code/core/src/test/spy.ts:57 | PASS |
| `parse` | function | yes | yes | code/addons/docs/src/blocks/controls/Number.tsx:17 | PASS |
| `parseDate` | function | yes | yes | code/addons/docs/src/blocks/controls/Date.tsx:11 | PASS |
| `parseKind` | - | yes | - | - | WARN |
| `parseTime` | function | yes | yes | code/addons/docs/src/blocks/controls/Date.tsx:18 | PASS |
| `pauseAnimations` | function | yes | yes | code/core/src/preview-api/modules/preview-web/render/animation-utils.ts:15 | PASS |
| `pluckThemeFromContext` | function | yes | yes | code/addons/themes/src/decorators/helpers.ts:11 | PASS |
| `prepareMeta` | function | yes | yes | code/core/src/preview-api/modules/store/csf/prepareStory.ts:167 | PASS |
| `prepareStory` | function | yes | yes | code/core/src/preview-api/modules/store/csf/prepareStory.ts:34 | PASS |
| `prettyDOM` | function | yes | yes | code/core/src/test/testing-library.ts:95 | PASS |
| `prettyFormat` | const | yes | - | code/core/src/test/testing-library.ts:120 | PASS |
| `queries` | const | yes | - | code/core/src/test/testing-library.ts:96 | PASS |
| `queryAllByAltText` | function | yes | yes | code/core/src/test/testing-library.ts:97 | PASS |
| `queryAllByAttribute` | function | yes | yes | code/core/src/test/testing-library.ts:98 | PASS |
| `queryAllByDisplayValue` | function | yes | yes | code/core/src/test/testing-library.ts:99 | PASS |
| `queryAllByLabelText` | function | yes | yes | code/core/src/test/testing-library.ts:100 | PASS |
| `queryAllByPlaceholderText` | function | yes | yes | code/core/src/test/testing-library.ts:101 | PASS |
| `queryAllByRole` | function | yes | yes | code/core/src/test/testing-library.ts:102 | PASS |
| `queryAllByTestId` | function | yes | yes | code/core/src/test/testing-library.ts:103 | PASS |
| `queryAllByText` | function | yes | yes | code/core/src/test/testing-library.ts:104 | PASS |
| `queryAllByTitle` | function | yes | yes | code/core/src/test/testing-library.ts:105 | PASS |
| `queryByAltText` | function | yes | yes | code/core/src/test/testing-library.ts:106 | PASS |
| `queryByAttribute` | function | yes | yes | code/core/src/test/testing-library.ts:107 | PASS |
| `queryByDisplayValue` | function | yes | yes | code/core/src/test/testing-library.ts:108 | PASS |
| `queryByLabelText` | function | yes | yes | code/core/src/test/testing-library.ts:109 | PASS |
| `queryByPlaceholderText` | function | yes | yes | code/core/src/test/testing-library.ts:110 | PASS |
| `queryByRole` | function | yes | yes | code/core/src/test/testing-library.ts:111 | PASS |
| `queryByTestId` | function | yes | yes | code/core/src/test/testing-library.ts:112 | PASS |
| `queryByText` | function | yes | yes | code/core/src/test/testing-library.ts:113 | PASS |
| `queryByTitle` | function | yes | yes | code/core/src/test/testing-library.ts:114 | PASS |
| `queryHelpers` | const | yes | - | code/core/src/test/testing-library.ts:115 | PASS |
| `resetAllMocks` | function | yes | yes | code/core/src/test/spy.ts:239 | PASS |
| `restoreAllMocks` | function | yes | yes | code/core/src/test/spy.ts:248 | PASS |
| `sanitize` | - | yes | - | - | WARN |
| `sanitizeStoryContextUpdate` | function | yes | yes | code/core/src/preview-api/modules/store/decorators.ts:30 | PASS |
| `sb` | const | yes | - | code/core/src/test/index.ts:52 | PASS |
| `screen` | const | yes | - | code/core/src/test/testing-library.ts:116 | PASS |
| `setChannel` | - | yes | - | - | WARN |
| `setDefaultProjectAnnotations` | function | yes | - | code/core/src/preview-api/modules/store/csf/portable-stories.ts:53 | PASS |
| `setProjectAnnotations` | function | yes | yes | code/core/src/preview-api/modules/store/csf/portable-stories.ts:63 | PASS |
| `simulateDOMContentLoaded` | function | yes | yes | code/core/src/preview-api/modules/preview-web/simulate-pageload.ts:27 | PASS |
| `simulatePageLoad` | function | yes | yes | code/core/src/preview-api/modules/preview-web/simulate-pageload.ts:79 | PASS |
| `slugs` | const | yes | - | code/addons/docs/src/blocks/blocks/Heading.tsx:17 | PASS |
| `spyOn` | const | yes | yes | code/core/src/test/spy.ts:62 | PASS |
| `srOnlyStyles` | const | yes | - | code/core/src/theming/global.ts:12 | PASS |
| `srOnlyUnsetStyles` | const | yes | - | code/core/src/theming/global.ts:25 | PASS |
| `storyNameFromExport` | - | yes | - | - | WARN |
| `storybookTest` | function | yes | yes | code/addons/vitest/src/vitest-plugin/index.ts:201 | PASS |
| `themes` | const | yes | - | code/core/src/theming/create.ts:22 | PASS |
| `toId` | - | yes | - | - | WARN |
| `toTestId` | - | yes | - | - | WARN |
| `tokens` | const | yes | - | code/core/src/theming/base.ts:104 | PASS |
| `typography` | const | yes | - | code/core/src/theming/base.ts:59 | PASS |
| `uninstrumentedUserEvent` | const | yes | - | code/core/src/test/testing-library.ts:130 | PASS |
| `useArgs` | function | yes | - | code/core/src/manager-api/root.tsx:488 | PASS |
| `useCallback` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:343 | PASS |
| `useChannel` | function | yes | - | code/core/src/manager-api/root.tsx:355 | PASS |
| `useEffect` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:497 | PASS |
| `useGlobals` | function | yes | - | code/core/src/manager-api/root.tsx:507 | PASS |
| `useMemo` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:321 | PASS |
| `useOf` | function | yes | - | code/addons/docs/src/blocks/blocks/useOf.ts:18 | PASS |
| `useParameter` | function | yes | yes | code/core/src/manager-api/root.tsx:372 | PASS |
| `useReducer` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:456 | PASS |
| `useRef` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:366 | PASS |
| `useSourceProps` | function | yes | yes | code/addons/docs/src/blocks/blocks/Source.tsx:128 | PASS |
| `useState` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:417 | PASS |
| `useStoryContext` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:559 | PASS |
| `userEvent` | const | yes | - | code/core/src/test/testing-library.ts:132 | PASS |
| `viteFinal` | - | yes | - | - | WARN |
| `waitFor` | function | yes | - | code/core/src/test/testing-library.ts:117 | PASS |
| `waitForAnimations` | function | yes | yes | code/core/src/preview-api/modules/preview-web/render/animation-utils.ts:111 | PASS |
| `waitForElementToBeRemoved` | function | yes | yes | code/core/src/test/testing-library.ts:118 | PASS |
| `withActions` | const | yes | yes | code/core/src/actions/decorator.ts:59 | PASS |
| `withThemeByClassName` | function | yes | yes | code/addons/themes/src/decorators/class-name.decorator.tsx:19 | PASS |
| `withThemeByDataAttribute` | function | yes | yes | code/addons/themes/src/decorators/data-attribute.decorator.tsx:19 | PASS |
| `withThemeFromJSXProvider` | function | yes | yes | code/addons/themes/src/decorators/provider.decorator.tsx:23 | PASS |
| `within` | function | yes | yes | code/core/src/test/testing-library.ts:119 | PASS |
| `withoutVitePlugins` | function | yes | yes | code/builders/builder-vite/src/utils/without-vite-plugins.ts:2 | PASS |

### Coverage Summary

- **Exports Found:** 377
- **Documented:** 377 (100%)
- **Missing Documentation:** 0
- **Signature Mismatches:** 0
- **Stale Documentation:** 61, documented extras included
- **Coverage Warnings:**
  - the `tier_a_include` set holds 378 names and the stored count (`stats.effective_denominator`) is 377: the denominator stays the stored count, so `missing` and `missingCount` can differ
- **Scoring Warnings:**
  - Signature Accuracy leaves out each documented name the plan gave no check, since no surface record of it, or of a method's owner, names a file and no form of it is bound to a declaration (such as an extraction gap the runner did not locate): `anchorBlockIdFromId`
  - Type Coverage leaves out each name the stale-scope guard restored or the extraction recorded with no kind, such as an extraction gap (the provenance map, when one is given, gives it no kind Type Coverage reads at its file): `isMockFunction`
- **Borderline Calls:**
  - `VISION_GLOBAL_KEY (and the other rows of references/source-declarations.md)` (references/source-declarations.md:13), inventory reader: the file's tables, headed Declaration and said to list names no package entry exports, are not export tables, and the floor gives none of their rows, so none of the 153 declarations gets an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either: it gets an entry only from a place inventory-floor.json gives it, a heading that opens with it, an export table's first cell or a fenced declaration of it; the other reading gives: an entry per row with its Signature cell's form, each compared with its declaration: a form that differs, such as one shortened with an ellipsis, could be a Critical signature-mismatch, and each name could be read as a documented non-export
  - `isMacLike (also hideArgTypes, DEEPLY_EQUAL, DocsRenderFunction, JsDocParam, JsDocReturns, JsDocTags, Listener, PropDefaultValue, PropSummaryValue, PropType, Status, controlOrMetaKey, deepDiff)` (references/source-declarations.md:5), inventory reader: line 5 says an entry exports something under these names, while the rows write forms of declarations the file says no entry re-exports, so the rows document no export and the names get no entry; left open by: A name the skill documents is one that a place writes a form, methods, properties or fields of; the other reading gives: an entry for each with its row's form or fields, compared with the source: a Critical signature-mismatch where a function's form differs, else no gap
  - `Primary (and every name the skill labels component)` (references/doc-blocks.md:33), inventory reader: component is no kind, and the contract's examples give a component as a constant (ComponentName) and as a function (Card): every component here is a function, so Primary's empty params claim that it takes no props; left open by: each kind is one of function, class, type, constant, hook, interface, method, struct, enum, trait, macro, adapter, command or tool ... A const holding a component (a forwardRef, memo or other wrapper call, or an alias like const Tabs = TabsPrimitive.Root) is a constant with the declaration or usage form the skill writes as usage_signature; the other reading gives: as a constant, Primary's empty params would not be compared; every other component's form is compared either way
  - `Meta` (references/doc-blocks.md:77), inventory reader: Meta is a type and a doc block; its one kind is type, and the doc block's places (SKILL.md:125, SKILL.md:148, references/doc-blocks.md:45 and :77) still carry their usage or props form; left open by: A type alias carries none of them either, even one the skill writes as a function type ... A name documented in several places is listed once per place, each entry with that place's form ... and keeps one kind in every place; the other reading gives: with the forms left out, the doc block's props would not be compared; with a component's kind, the same comparisons
  - `Canvas` (references/doc-blocks.md:31), inventory reader: the floor's label is interface, from CSF's Canvas, and the doc block of the same name keeps that kind with its props forms; left open by: A name documented in several places is listed once per place, each entry with that place's form ... and keeps one kind in every place; the other reading gives: a component's kind instead: the same forms are compared, so no other gap
  - `Primary (also Controls and Stories)` (SKILL.md:125), inventory reader: a JSX element that sets no prop, such as <Primary /> in running text, is a mention, as a name with empty parentheses is, so line 125 gives these three no entry; left open by: in running text or a description cell, only a call that passes an argument ... is recorded whole in usage_signature; the other reading gives: a usage form that sets no prop: a Critical signature-mismatch if the component had a required prop; the skill documents none on these three
  - `composeStory` (references/core-api.md:108), inventory reader: the cell describes core's parameters in words (it takes the story annotations and the component annotations, then optional project annotations, an optional defaultConfig and an optional exportsName string): prose that describes it, no form; left open by: A place that writes a name but no form of it ... (a mention, a bare code span, an import, a heading or prose that names or describes it); the other reading gives: a docstring-style parameter list with two unnamed members, compared with core's declaration: a Critical signature-mismatch if it differs; no split-body mismatch, since the skill presents the React function as another declaration
  - `composeStories` (references/core-api.md:109), inventory reader: the cell, like SKILL.md:122, describes core's parameters in words (the CSF module as storiesImport, then a required globalConfig, then an optional composeStoryFn): prose that describes it, no form; left open by: A place that writes a name but no form of it ... (a mention, a bare code span, an import, a heading or prose that names or describes it); the other reading gives: params storiesImport, globalConfig, composeStoryFn?, compared with core's declaration: a Critical signature-mismatch if it differs; no split-body mismatch, since it is another declaration than the React composeStories
  - `playwright (also defineConfig, render, useContext, createContext, stringify, pickBy, String)` (SKILL.md:176), inventory reader: a call of a function the skill takes from another package (Vitest, React, Testing Library, telejson, es-toolkit) or from JavaScript is no export the skill documents, so it gets no entry; left open by: A name the skill documents is one that a place writes a form, methods, properties or fields of; the other reading gives: an entry with the call as usage_signature, for a name no covered package declares: a possible stale-name gap
  - `definePreviewAddon` (references/addons.md:183), inventory reader: definePreviewAddon({}), written once in an excerpt of the addon's source, is a call form of a Storybook function, so it gets an entry though the skill names no entry that exports it; left open by: a name whose only forms are in fenced examples keeps them; the other reading gives: no entry, so no comparison and no possible stale-name gap
  - `isStory (also isMeta)` (references/core-api.md:148), inventory reader: isStory(story) and isMeta(meta), written in the Signature cell of getCsfFactoryAnnotations, are calls of other Storybook functions, so each gets an entry with that call though the skill names no entry that exports them; left open by: any other call such a cell writes, of another name ... is read as in any other description cell; the other reading gives: no entry, so no comparison and no possible stale-name gap
  - `Channel` (references/core-api.md:107), inventory reader: new Channel({}), which the cell tells the reader to use from storybook/internal/channels, is a class's usage form, so Channel gets an entry from a row about other names; left open by: A name the skill documents is one that a place writes a form, methods, properties or fields of; the other reading gives: no entry: Channel would be a name listed only at references/core-api.md:492, and its constructor call would not be compared
  - `click (userEvent.click; also toHaveBeenCalled, addons.setConfig, api.on, context.referenceMeta, presets.apply, Clicked.run and mount)` (SKILL.md:67), inventory reader: the class or object must be documented with that member: the skill documents no class or object with these members, only calls them, so they get no method entry; left open by: and so does one the skill calls through an instance or the class it documents with that member; the other reading gives: a method entry per call (owners userEvent, Assertion, addons, API, DocsContext and the composed story), compared with the member where the surface records the owner: a Critical signature-mismatch if a call did not fit
  - `test` (references/csf3-patterns.md:117), inventory reader: Default and Primary are ReactStory instances, and the skill documents per-story test() methods (references/story-types.md:311, references/csf3-patterns.md:207), so test is a method of ReactStory with its fenced calls as its only forms; left open by: and so does one the skill calls through an instance or the class it documents with that member; the other reading gives: no method entry, so the two calls would not be compared with the member ReactStory inherits
  - `getByText` (references/csf3-patterns.md:118), inventory reader: the name is the method Canvas.getByText, which no place but this example writes a form of; the getByText function's signature at references/core-api.md:184 is another export's form; left open by: A call or JSX element of a name that a fenced example writes is not a place of its own when the skill also writes that name's form at a place that is no example; the other reading gives: no entry, as a call of a name with a form elsewhere: one comparison fewer
  - `Primary (also expect, screen, Story and Wrapper)` (references/framework-config.md:358), inventory reader: under Per-test-file usage, <Primary /> is the reader's composed story, and expect and screen come from vitest and @testing-library/react; Story and Wrapper at SKILL.md:138 are a decorator's argument and the reader's own element: none is a form of the skill's export of that name; left open by: unless the nearest heading above the example names a usage, its text holding the word usage whatever qualifies it; the other reading gives: usage entries for the same-named exports: expect(screen.getByRole('button')) and the elements set nothing the exports lack, so no gap is expected
  - `BooleanControl (also DateControl, FilesControl, NumberControl, ObjectControl, RangeControl, TextControl, OptionsControl, CheckboxControl, RadioControl, SelectControl)` (references/doc-blocks.md:263), inventory reader: the Signature cell's FC<Props> is the component's declared type, recorded as its declaration form in usage_signature; left open by: A const holding a component ... is a constant with the declaration or usage form the skill writes as usage_signature; the other reading gives: params naming the props type (props: BooleanProps), the same contract by signature-comparison-rules.md, so no other gap; with neither, the props would not be compared
  - `Story` (references/doc-blocks.md:32), inventory reader: the cell's braces list five props and its parenthesis adds the internal __forceInitialArgs? and __primary?: the form holds all seven, labelled partial by the header Props (simplified); left open by: A form claims only what it writes, and only what it claims is compared; the other reading gives: a form of the five props alone: the two left out would be an Info omitted-optional observation, not a Critical signature-mismatch
  - `Markdown` (references/doc-blocks.md:115), inventory reader: the cell names children and options? and says the rest of markdown-to-jsx's props are spread on: recorded as { children, options? } with no partial label, since the cell writes none; left open by: a blank one is the reader's, left out when the place writes none, and a form the skill writes only in prose is an entry of its own; the other reading gives: no form, or the type name MarkdownProps alone: fewer props compared; the props type comes from another package, so no gap is expected either way
  - `PureArgsTable` (references/doc-blocks.md:146), inventory reader: the Purpose cell gives the options and then one of three object types in separate code spans: recorded as one params, the options intersected with the union, as ArgsTableProps joins them; left open by: a form the skill writes only in prose is an entry of its own; the other reading gives: no form, or the declared type FC<ArgsTableProps> alone: the props the cell lists would not be compared, so a wrong one would give no Critical signature-mismatch
  - `Wrapper (also AddContext)` (references/doc-blocks.md:166), inventory reader: the Props / Usage cell writes a usage element and, in parentheses, the props type: two forms, so two entries at the line; left open by: and once per form at a place that writes several of its forms; the other reading gives: one entry with the usage alone: the props type would not be compared
  - `TitleProps (also SubtitleProps, MetaProps, and DocsStoryProps at references/doc-blocks.md:138)` (references/doc-blocks.md:78), inventory reader: TitleProps = { ... } in a Props cell is the component's own form, as the floor reads it, so the type gets no entry there; where a cell adds the props type's declaration beside the component's form (HeadingProps, AnchorProps, DocsProps, DocsContainerProps), the type gets an entry with its fields; left open by: A name the skill writes only in a type position ... is a type mention, not an export the skill documents ... unless the skill also writes ... a form, methods, properties or fields of it; the other reading gives: an entry with fields for TitleProps, SubtitleProps and MetaProps: an Info field observation if one differed, or a stale-name gap if no entry exports them
  - `BaseAnnotations (also StoryIdentifier, StoryContextForEnhancers and StoryContextUpdate)` (references/story-types.md:43), inventory reader: the text names them only to say where the fields of ProjectAnnotations, ComponentAnnotations, StoryAnnotations, StoryContext and the Meta block come from: those fields are in these exports' entries, and the bases get none; left open by: A name the skill documents is one that a place writes a form, methods, properties or fields of; the other reading gives: an interface entry with fields for each: an Info field observation if one differed, no Critical gap
  - `unmount` (references/addons.md:276), inventory reader: the member unmount: (element: HTMLElement) => void of the class DocsRenderer is a method with a form; a function-typed field of a props or value interface (onChange of ControlProps, setSource of SourceContextProps) stays an item of fields; left open by: A method a place writes with a form of its own (a class body, a methods list, a row's cell, running text) gets a method entry there with that form; the other reading gives: unmount as a property alone: an Info field observation instead of a Critical signature-mismatch if it differed; the interface fields as methods: a Critical signature-mismatch instead of an Info one
  - `click` (references/core-api.md:213), inventory reader: the cell gives one signature for every event-name member and names createEvent.click: click is recorded as a method of createEvent with that signature; left open by: A method a place writes with a form of its own ... gets a method entry there with that form; the other reading gives: no method entry: the member's signature would not be compared
  - `expect` (references/core-api.md:76), inventory reader: the row writes the call signature <T>(actual: T, message?: string): Assertion<T> for the interface Expect, which carries no form, and names expect only as the value it types, so expect gets no form from that line; left open by: A const whose value is a function ... carries the function form the skill writes for it ... wherever the skill writes it, a description cell included; the other reading gives: an expect entry with params actual: T, message?: string returning Assertion<T>, compared with the source: a Critical signature-mismatch if it differed
  - `simulateDOMContentLoaded` (references/core-api.md:153), inventory reader: simulateDOMContentLoaded() in a Signature cell is an empty call, recorded in usage_signature; left open by: An empty call X() written as a call example (in a heading, an export table's first cell, a call or signature column or a fenced example, never a mention) is one too; the other reading gives: params as an empty string: the same claim, that no required parameter is left out, so no other gap
  - `actions` (references/core-api.md:337), inventory reader: the cells say in words that the handlers are returned as ActionsMap<T>, beside the call actions(handlerMap, options) here and actions('onClick', 'onMouseOver') on the next line: recorded as each form's return_type; left open by: and a return type the skill writes for it in return_type; the other reading gives: no return_type: the return would not be compared, so a wrong one would give no Critical signature-mismatch
  - `Canvas` (references/doc-blocks.md:38), inventory reader: the paragraph on line 40, between the heading and the table, is prose and no caption, so the props table's place is the heading on line 38; left open by: gives as at the nearest heading or caption above the table that writes the name; the other reading gives: line 40 as the place: the same form and citations, so no other gap
  - `Meta` (references/doc-blocks.md:45), inventory reader: <Meta of={...} /> sets the prop of to a value the ellipsis stands for, so it is a usage that sets of, not a mention, and not partial; left open by: A name written with empty parentheses, or with only ... or … between them, in running text or a description cell is a mention; the other reading gives: a mention, so no entry at that line and one comparison fewer
  - `StrictArgs (also Args and Parameters)` (references/story-types.md:195), inventory reader: an index signature ([name: string]: unknown) counts as a field, so the three fenced interfaces give entries at their own lines; left open by: A place that writes a name but no form of it, and no methods, properties or fields its entry would carry ... gives it no entry when another place gives the name one; the other reading gives: no entry for Args and Parameters there, and StrictArgs placed at the heading on line 190 with no fields: no other gap
  - `npm run storybook (also npm run build-storybook, npx vitest and npx storybook@latest upgrade)` (SKILL.md:201), inventory reader: the CLI section documents these four commands, project scripts and npx calls included, so each gets a command entry; left open by: a command is a command-line command the skill documents, named as the skill writes it; the other reading gives: no entry, as they run other tools or the project's own scripts: no source declaration is compared with a command, so no other gap
  - `definePreview` (code/renderers/react/src/preview.tsx:52), signature judge: The call `definePreview({ /* config */ })` passes one object argument at the position of the one required parameter `input`, so it matches. No rule says whether the members of an object literal passed as an argument are compared with the parameter's type, or whether a comment in it stands for members it does not show, as an ellipsis does. The literal writes no `addons`, which the source's `input: { addons: Addons } & ProjectAnnotations<ReactTypes & InferTypes<Addons>>` declares required; left open by: It is compared as a call: each argument it passes must exist, by position or by name, and every required parameter must be passed; an optional parameter it leaves out is no difference; the other reading gives: a Critical mismatch: the object the call passes leaves out the required member `addons` of `input`
  - `Markdown` (code/addons/docs/src/blocks/blocks/Markdown.tsx:55), signature judge: The local alias `type MarkdownProps = typeof PureMarkdown extends React.ComponentType<infer Props> ? Props : never` (Markdown.tsx:11) writes no member of its own: it infers every one from markdown-to-jsx's default export, a package the source tree does not hold, so the props `{ children, options? }` are left uncompared and the form counts as matching; left open by: A component whose props type lives in a package outside the source tree (`const Tabs = TabsPrimitive.Root`) has its props left uncompared: only that it is a component is checked; the other reading gives: Read instead as a props type written in this package whose members are inherited ('A prop the form writes must exist on `P`, own or inherited'), the form is compared with markdown-to-jsx's own declaration: its unmarked `children`, beside `options?`, claims to be required, so a Critical mismatch if that package declares `children` optional, and no mismatch if it declares it required. The tree does not hold that declaration, so which one was not checked
  - `PureArgsTable` (code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:337), signature judge: The form writes `rows: { [key: string]: ArgType }` where the source writes `rows: ArgTypes` (ArgsTable.tsx:226), and that ArgTypes is an interface (ArgsTable/types.ts:61), not a type alias, whose only member is `[key: string]: ArgType`. The rule names aliases only. Read as the same type, since the form writes the interface's whole member list: no mismatch reported; left open by: A type alias the source declares and the type it names; the other reading gives: a Critical mismatch (the type of `rows`)
  - `PureArgsTable` (code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:337), signature judge: The form writes `Args` (in `updateArgs` and `args`). The one `Args` the skill documents is CSF's interface (core/src/csf/story.ts:149, `[name: string]: any`), while ArgsTable.tsx:20 imports the table's own interface `Args` (ArgsTable/types.ts:65, `[key: string]: any`), which the package does not export. Two declarations that only share a name stay two types, but these two also have the same single index signature, a case no rule settles. Read as one type: no mismatch reported; left open by: A type name a form writes means the type the skill documents or the package exports under that name, and the source file's own declaration of it only when there is none, or when the file declares the name other than as an alias (a local `interface Options`); the other reading gives: a Critical mismatch (the type of `updateArgs` and `args`)
  - `PureArgsTable` (code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:337), signature judge: The form writes `globals?: Globals`. The one `Globals` the skill documents is CSF's interface (core/src/csf/story.ts:161, `[name: string]: any`), while ArgsTable.tsx:20 imports the table's own alias `Globals = { [name: string]: any }` (ArgsTable/types.ts:69). Read through, the alias names an object type with the same single index signature as the interface, and no rule says whether an interface and an object type with the same members are one type. Read as one type: no mismatch reported; left open by: A name the source writes means the declaration in its file's scope, a local alias read through the type it names and an import alias as the type it imports; the other reading gives: a Critical mismatch (the type of `globals`)
  - `BackgroundsGlobals` (code/core/src/backgrounds/types.ts:47), signature judge: The source writes the member with a computed key, `[PARAM_KEY]?: GlobalState | GlobalState['value']` (line 53), and no rule says how a computed key's name is read. It is read as the name the key resolves to: `PARAM_KEY` is `'backgrounds'` (code/core/src/backgrounds/constants.ts:2), so the documented `backgrounds?: GlobalState | GlobalState['value']` names a declared member and is no doc_errors item; left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes, read as Annotations reads a parameter's type and by Equivalent spellings, when it writes one; the other reading gives: a Low or Info one: read by its literal spelling, the declaration writes no member named `backgrounds`, which would be one doc_errors item (Info) at references/core-api.md:380
  - `normalizeStory` (code/core/src/preview-api/modules/store/csf/normalizeStory.ts:15), signature judge: The skill's form (references/core-api.md:131) opens with `<R>`, without the bound the source writes in `<TRenderer extends Renderer>`. The rule covers the rename and no rule speaks of a type variable's bound, so `R` is read as `TRenderer` renamed consistently and the missing `extends Renderer` as a part the form does not write, which claims nothing: no mismatch; left open by: Type variables renamed consistently: `(a: T) -> T` against `(a: U) -> U`, but not `(a: T, b: U)` against `(a: U, b: U)`; the other reading gives: If a type variable's bound were compared, the unbounded `<R>` would differ from `<TRenderer extends Renderer>`: a Critical mismatch, with no difference tag
  - `spyOn` (code/core/src/test/spy.ts:62), signature judge: The source casts the const's own value, `export const spyOn = ((...args: unknown[]) => { ... }) as typeof vitestSpyOn;`, a shape the rule's two examples (a destructured cast value, an annotated const) do not name. The cast is read as the const's declared type, as the annotation is, so the parameter list is the one `@vitest/spy` writes, outside the source tree, and all three documented forms are left uncompared and count as matching; left open by: A declaration whose parameter list is written only in a package outside the source tree (a binding destructured from a value cast to `typeof domTestingLibrary`, or `const spyOn: typeof vitestSpyOn = (...args) => ...`) has its parameters, their optionality and its return left uncompared and counts as matching, as a component whose props type lives there does (Components); the other reading gives: Read against the arrow's own list, `(...args: unknown[])`, each of the three documented forms (`obj: T, methodName: M`; `obj: T, methodName: S, accessType: 'get'`; `obj: T, methodName: G, accessType: 'set'`) would be a Critical mismatch
- **Scoped Out by the Brief:** `A` (code/core/src/components/components/typography/elements/A.tsx:6), `AI_PROMPT_NUDGE` (code/core/src/core-events/index.ts:176), `AI_SETUP_ANALYTICS_REQUEST` (code/core/src/core-events/index.ts:171), `AI_SETUP_ANALYTICS_RESPONSE` (code/core/src/core-events/index.ts:170), `ANALOG_VITE_PLUGIN_ANGULAR_VERSION` (code/core/src/cli/angular/helpers.ts:20), `ANGULAR_JSON_PATH` (code/core/src/cli/angular/helpers.ts:17), `API_ActiveTabsType` (code/core/src/types/modules/api.ts:107), `API_BaseEntry` (code/core/src/types/modules/api-stories.ts:6), `API_ComponentEntry` (code/core/src/types/modules/api-stories.ts:28), `API_ComposedRef` (code/core/src/types/modules/api.ts:179), `API_ComposedRefUpdate` (code/core/src/types/modules/api.ts:193), `API_DocsEntry` (code/core/src/types/modules/api-stories.ts:35), `API_FilterFunction` (code/core/src/types/modules/api-stories.ts:142), `API_GroupEntry` (code/core/src/types/modules/api-stories.ts:22), `API_HashEntry` (code/core/src/types/modules/api-stories.ts:80), `API_IframeRenderer` (code/core/src/types/modules/api.ts:57), `API_IndexHash` (code/core/src/types/modules/api-stories.ts:93), `API_KeyCollection` (code/core/src/manager-api/modules/shortcuts.ts:101), `API_Layout` (code/core/src/types/modules/api.ts:68), `API_LayoutCustomisations` (code/core/src/types/modules/api.ts:94), `API_LeafEntry` (code/core/src/types/modules/api-stories.ts:69), `API_LoadedRefData` (code/core/src/types/modules/api.ts:166), `API_MatchOptions` (code/core/src/types/modules/api.ts:30), `API_Notification` (code/core/src/types/modules/api.ts:145), `API_OptionsData` (code/core/src/types/modules/api-stories.ts:110), `API_PanelPositions` (code/core/src/types/modules/api.ts:106), `API_PreparedIndexEntry` (code/core/src/types/modules/api-stories.ts:99), `API_PreparedStoryIndex` (code/core/src/types/modules/api-stories.ts:105), `API_Provider` (code/core/src/types/modules/api.ts:44), `API_ProviderData` (code/core/src/types/modules/api.ts:39), `API_RefId` (code/core/src/types/modules/api.ts:213), `API_RefStoryRuntimeData` (code/core/src/types/modules/api-stories.ts:76), `API_RefUrl` (code/core/src/types/modules/api.ts:214), `API_Refs` (code/core/src/types/modules/api.ts:212), `API_ReleaseNotes` (code/core/src/types/modules/api-stories.ts:114), `API_RenderOptions` (code/core/src/types/modules/api.ts:22), `API_RootEntry` (code/core/src/types/modules/api-stories.ts:16), `API_RouteOptions` (code/core/src/types/modules/api.ts:24), `API_SetRefData` (code/core/src/types/modules/api.ts:160), `API_Settings` (code/core/src/types/modules/api-stories.ts:120), `API_SidebarOptions` (code/core/src/types/modules/api.ts:109), `API_StateMerger` (code/core/src/types/modules/api.ts:37), `API_StoryEntry` (code/core/src/types/modules/api-stories.ts:47), `API_TestEntry` (code/core/src/types/modules/api-stories.ts:64), `API_UI` (code/core/src/types/modules/api.ts:100), `API_UnknownEntries` (code/core/src/types/modules/api-stories.ts:130), `API_Version` (code/core/src/types/modules/api-stories.ts:124), `API_Versions` (code/core/src/types/modules/api-stories.ts:136), `API_ViewMode` (code/core/src/types/modules/api.ts:20), `ARGTYPES_INFO_REQUEST` (code/core/src/core-events/index.ts:166), `ARGTYPES_INFO_RESPONSE` (code/core/src/core-events/index.ts:167), `AbstractToolbar` (code/core/src/components/components/Toolbar/Toolbar.tsx:16), `ActionBar` (code/core/src/components/components/ActionBar/ActionBar.tsx:91), `ActionItem` (code/core/src/components/components/ActionBar/ActionBar.tsx:73), `ActionList` (code/core/src/components/components/ActionList/ActionList.tsx:214), `ActionsTypes` (code/core/src/actions/types.ts:51), `Actor` (code/core/src/shared/universal-store/types.ts:11), `AddonPanel` (code/core/src/components/components/addon-panel/addon-panel.tsx:39), `AddonStore` (code/core/src/manager-api/lib/addons.ts:33), `AddonTypes` (code/core/src/csf/story.ts:191), `AddonVitestCompatibilityOptions` (code/core/src/cli/AddonVitestService.ts:26), `AddonVitestPostinstallConfigUpdateError` (code/core/src/server-errors.ts:1223), `AddonVitestPostinstallError` (code/core/src/server-errors.ts:1239), `AddonVitestPostinstallPrerequisiteCheckError` (code/core/src/server-errors.ts:1194), `AddonVitestPostinstallWorkspaceUpdateError` (code/core/src/server-errors.ts:1207), `AddonVitestService` (code/core/src/cli/AddonVitestService.ts:60), `Addon_AddStoryArgs` (code/core/src/types/modules/addons.ts:121), `Addon_Annotations` (code/core/src/types/modules/addons.ts:212), `Addon_ArgType` (code/core/src/types/modules/addons.ts:29), `Addon_ArgsStoryFn` (code/core/src/types/modules/addons.ts:94), `Addon_BaseAnnotations` (code/core/src/types/modules/addons.ts:166), `Addon_BaseDecorators` (code/core/src/types/modules/addons.ts:162), `Addon_BaseMeta` (code/core/src/types/modules/addons.ts:247), `Addon_BaseStoryFn` (code/core/src/types/modules/addons.ts:308), `Addon_BaseStoryObject` (code/core/src/types/modules/addons.ts:303), `Addon_BaseType` (code/core/src/types/modules/addons.ts:325), `Addon_ClientApiAddon` (code/core/src/types/modules/addons.ts:128), `Addon_ClientApiAddons` (code/core/src/types/modules/addons.ts:132), `Addon_ClientApiReturnFn` (code/core/src/types/modules/addons.ts:136), `Addon_ClientStoryApi` (code/core/src/types/modules/addons.ts:154), `Addon_Collection` (code/core/src/types/modules/addons.ts:457), `Addon_Comparator` (code/core/src/types/modules/addons.ts:40), `Addon_Config` (code/core/src/types/modules/addons.ts:466), `Addon_DecoratorFunction` (code/core/src/types/modules/addons.ts:101), `Addon_Elements` (code/core/src/types/modules/addons.ts:460), `Addon_LegacyStoryFn` (code/core/src/types/modules/addons.ts:91), `Addon_LoadFn` (code/core/src/types/modules/addons.ts:156), `Addon_Loadable` (code/core/src/types/modules/addons.ts:158), `Addon_Loader` (code/core/src/types/modules/addons.ts:452), `Addon_LoaderFunction` (code/core/src/types/modules/addons.ts:104), `Addon_Loaders` (code/core/src/types/modules/addons.ts:454), `Addon_MakeDecoratorResult` (code/core/src/types/modules/addons.ts:119), `Addon_OptionsParameter` (code/core/src/types/modules/addons.ts:63), `Addon_OptionsParameterV7` (code/core/src/types/modules/addons.ts:71), `Addon_PageType` (code/core/src/types/modules/addons.ts:378), `Addon_PartialStoryFn` (code/core/src/types/modules/addons.ts:88), `Addon_RenderOptions` (code/core/src/types/modules/addons.ts:316), `Addon_RequireContext` (code/core/src/types/modules/addons.ts:157), `Addon_StoryApi` (code/core/src/types/modules/addons.ts:140), `Addon_StoryContext` (code/core/src/types/modules/addons.ts:79), `Addon_StoryContextUpdate` (code/core/src/types/modules/addons.ts:81), `Addon_StoryFn` (code/core/src/types/modules/addons.ts:97), `Addon_StorySortComparator` (code/core/src/types/modules/addons.ts:53), `Addon_StorySortComparatorV7` (code/core/src/types/modules/addons.ts:55), `Addon_StorySortMethod` (code/core/src/types/modules/addons.ts:41), `Addon_StorySortObjectParameter` (code/core/src/types/modules/addons.ts:43), `Addon_StorySortOrder` (code/core/src/types/modules/addons.ts:42), `Addon_StorySortParameter` (code/core/src/types/modules/addons.ts:54), `Addon_StorySortParameterV7` (code/core/src/types/modules/addons.ts:56), `Addon_StoryWrapper` (code/core/src/types/modules/addons.ts:113), `Addon_TestProviderType` (code/core/src/types/modules/addons.ts:429), `Addon_ToolbarConfig` (code/core/src/types/modules/addons.ts:463), `Addon_Type` (code/core/src/types/modules/addons.ts:320), `Addon_Types` (code/core/src/types/modules/addons.ts:24), `Addon_TypesEnum` (code/core/src/types/modules/addons.ts:478), `Addon_TypesMapping` (code/core/src/types/modules/addons.ts:446), `Addon_WrapperSettings` (code/core/src/types/modules/addons.ts:106), `Addon_WrapperType` (code/core/src/types/modules/addons.ts:410), `Addons_ArgTypes` (code/core/src/types/modules/addons.ts:33), `AfterEach` (code/core/src/csf/story.ts:264), `AgentInfo` (code/core/src/telemetry/detect-agent.ts:3), `AllManifests` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:185), `AngularJSON` (code/core/src/cli/angular/helpers.ts:108), `AngularLegacyBuildOptionsError` (code/core/src/server-errors.ts:865), `AngularMissingStylePreprocessorError` (code/core/src/server-errors.ts:901), `AngularUnresolvedStyleError` (code/core/src/server-errors.ts:884), `AnnotatedStoryFn` (code/core/src/csf/story.ts:569), `AnyKey` (code/core/src/csf-tools/CsfObjectPath.ts:46), `AnyServiceDefinition` (code/core/src/shared/open-service/types.ts:472), `AnyToolsetDefinition` (code/core/src/shared/open-service/toolset-definition.ts:158), `AnyToolsetOutcome` (code/core/src/shared/open-service/toolset-definition.ts:82), `ArgChanges` (code/core/src/docs-tools/snippetTemplate.ts:111), `ArgTypesEnhancer` (code/core/src/csf/story.ts:235), `ArgTypesExtractor` (code/core/src/docs-tools/argTypes/docgen/types.ts:8), `ArgTypesRemovedFromStoryContextError` (code/core/src/preview-errors.ts:327), `ArgTypesRequestPayload` (code/core/src/core-events/data/argtypes-info.ts:3), `ArgTypesResponsePayload` (code/core/src/core-events/data/argtypes-info.ts:7), `Args` (code/core/src/csf/story.ts:149), `ArgsEnhancer` (code/core/src/csf/story.ts:232), `ArgsFromMeta` (code/core/src/csf/story.ts:579), `ArgsStoryFn` (code/core/src/csf/story.ts:314), `AttachUnavailableError` (code/core/src/cli/tools/sdk/errors.ts:20), `AttachUnavailableReason` (code/core/src/cli/tools/sdk/errors.ts:5), `AttachedTools` (code/core/src/cli/tools/sdk/types.ts:154), `AuthoredSource` (code/core/src/csf-tools/story-shape/authored-source.ts:8), `AutomigrateError` (code/core/src/server-errors.ts:1418), `BadMetaError` (code/core/src/csf-tools/CsfFile.ts:308), `Badge` (code/core/src/components/components/Badge/Badge.tsx:88), `Bar` (code/core/src/components/components/Bar/Bar.tsx:48), `BarProps` (code/core/src/components/components/Bar/Bar.tsx:5), `BarrelInfo` (code/core/src/oxc-parser/types.ts:43), `BaseAnnotations` (code/core/src/csf/story.ts:340), `BaseIndexEntry` (code/core/src/types/modules/indexer.ts:67), `BaseIndexInput` (code/core/src/types/modules/indexer.ts:115), `BaseLocationProvider` (code/core/src/router/router.tsx:152), `BaseStory` (code/core/src/types/modules/addons.ts:312), `BeforeAll` (code/core/src/csf/story.ts:258), `BeforeEach` (code/core/src/csf/story.ts:260), `Binding` (code/core/src/csf-tools/estree/scope.ts:13), `BlockedNetwork` (code/core/src/common/utils/blocked-network.ts:1), `Blockquote` (code/core/src/components/components/typography/elements/Blockquote.tsx:5), `BoundStory` (code/core/src/types/modules/story.ts:124), `BoxOptions` (code/core/src/node-logger/logger/logger.ts:164), `BuildIndexOptions` (code/core/src/core-server/build-index.ts:10), `BuildStaticStandaloneOptions` (code/core/src/core-server/build-static.ts:36), `Builder` (code/core/src/types/modules/core-common.ts:335), `BuilderDocgenFallback` (code/core/src/server-errors.ts:345), `BuilderDocgenPackages` (code/core/src/common/utils/builder-docgen-packages.ts:21), `BuilderDocgenPackagesMissingError` (code/core/src/server-errors.ts:496), `BuilderName` (code/core/src/types/modules/core-common.ts:45), `BuilderResult` (code/core/src/types/modules/core-common.ts:202), `BuilderStats` (code/core/src/types/modules/builder.ts:1), `Builder_EnvsRaw` (code/core/src/types/modules/builder.ts:12), `Builder_Unpromise` (code/core/src/types/modules/builder.ts:10), `Builder_WithRequiredProperty` (code/core/src/types/modules/builder.ts:6), `Button` (code/core/src/components/components/Button/Button.tsx:57), `ButtonProps` (code/core/src/components/components/Button/Button.tsx:13), `CHANGE_DETECTION_STATUS_TYPE_ID` (code/core/src/shared/status-store/index.ts:74), `CHANNEL_CREATED` (code/core/src/core-events/index.ts:114), `CHANNEL_WS_DISCONNECT` (code/core/src/core-events/index.ts:113), `CLIBaseOptions` (code/core/src/types/modules/core-common.ts:255), `CLIOptions` (code/core/src/types/modules/core-common.ts:264), `CLI_COLORS` (code/core/src/node-logger/logger/colors.ts:3), `COMPONENT_MANIFEST_PATH` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:39), `COMPONENT_TESTING_PANEL_ID` (code/core/src/component-testing/constants.ts:2), `CONFIG_ERROR` (code/core/src/core-events/index.ts:115), `CSFFile` (code/core/src/types/modules/story.ts:92), `CURRENT_STORY_WAS_SET` (code/core/src/core-events/index.ts:116), `CacheEntry` (code/core/src/telemetry/event-cache.ts:12), `Call` (code/core/src/instrumenter/types.ts:7), `CallArgumentsOptions` (code/core/src/csf-tools/ConfigFile.ts:54), `CallRef` (code/core/src/instrumenter/types.ts:37), `CallStates` (code/core/src/instrumenter/types.ts:30), `CalledExtractOnStoreError` (code/core/src/preview-errors.ts:89), `CalledPreviewMethodBeforeInitializationError` (code/core/src/preview-errors.ts:119), `Card` (code/core/src/components/components/Card/Card.tsx:163), `Category` (code/core/src/manager-errors.ts:12), `ChangeDetectionAdapter` (code/core/src/shared/open-service/services/module-graph/engine/adapters/types.ts:21), `ChangeDetectionFailureError` (code/core/src/core-server/change-detection/errors.ts:8), `ChangeDetectionService` (code/core/src/core-server/change-detection/change-detection-service.ts:102), `ChangeDetectionUnavailableError` (code/core/src/core-server/change-detection/errors.ts:1), `Channel` (code/core/src/channels/main.ts:22), `ChannelEvent` (code/core/src/channels/types.ts:18), `ChannelHandler` (code/core/src/channels/types.ts:11), `ChannelLike` (code/core/src/channels/types.ts:36), `ChannelTransport` (code/core/src/channels/types.ts:13), `ChannelWebSocket` (code/core/src/channels/websocket/index.ts:15), `CleanupCallback` (code/core/src/csf/story.ts:256), `ClipboardCode` (code/core/src/components/components/clipboard/ClipboardCode.tsx:24), `Code` (code/core/src/components/components/typography/elements/Code.tsx:41), `Collapsible` (code/core/src/components/components/Collapsible/Collapsible.tsx:31), `Command` (code/core/src/shared/open-service/types.ts:78), `CommandCtx` (code/core/src/shared/open-service/types.ts:322), `CommandDefinition` (code/core/src/shared/open-service/types.ts:387), `CommandSelf` (code/core/src/shared/open-service/types.ts:264), `CommonJsConfigNotSupportedError` (code/core/src/server-errors.ts:1401), `CompatibleString` (code/core/src/types/modules/core-common.ts:1047), `CompileOptions` (code/addons/docs/src/mdx-loader.ts:7), `ComponentAnnotations` (code/core/src/csf/story.ts:445), `ComponentArgTypesData` (code/core/src/core-server/utils/get-dummy-args-from-argtypes.ts:8), `ComponentId` (code/core/src/csf/story.ts:12), `ComponentImportRef` (code/core/src/csf-tools/story-shape/import-statements.ts:21), `ComponentManifest` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:180), `ComponentManifestEntry` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:170), `ComponentManifestMap` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:157), `ComponentManifestMapV0` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:97), `ComponentManifestMapV1` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:142), `ComponentManifestV0` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:88), `ComponentManifestV1` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:130), `ComponentMetaManager` (code/core/src/component-meta/ComponentMetaManager.ts:48), `ComponentMetaProjectBase` (code/core/src/component-meta/types.ts:76), `ComponentMetaProjectFactory` (code/core/src/component-meta/types.ts:98), `ComponentSubcomponentManifest` (code/core/src/types/modules/core-common.ts:485), `ComponentTitle` (code/core/src/csf/story.ts:13), `ComponentsManifest` (code/core/src/types/modules/core-common.ts:526), `ComposeStoryFn` (code/core/src/types/modules/composedStory.ts:78), `ComposedStoryFn` (code/core/src/types/modules/composedStory.ts:40), `CompositionDocsSourcesOptions` (code/core/src/shared/open-service/toolsets/docs/multi-source.ts:28), `Conditional` (code/core/src/csf/story.ts:54), `ConfigFile` (code/core/src/csf-tools/ConfigFile.ts:135), `ConfigGit` (code/core/src/common/utils/project-record/probe-config-git.ts:7), `ConflictingStaticDirConfigError` (code/core/src/server-errors.ts:126), `ConsoleLogger` (code/core/src/node-logger/logger/console.ts:340), `Context` (code/core/src/telemetry/types.ts:135), `ControlStates` (code/core/src/instrumenter/types.ts:51), `ControlsTypes` (code/core/src/controls/types.ts:55), `CoreCommon_AddonEntry` (code/core/src/types/modules/core-common.ts:1014), `CoreCommon_AddonInfo` (code/core/src/types/modules/core-common.ts:1015), `CoreCommon_OptionsEntry` (code/core/src/types/modules/core-common.ts:1013), `CoreCommon_ResolvedAddonPreset` (code/core/src/types/modules/core-common.ts:998), `CoreCommon_ResolvedAddonVirtual` (code/core/src/types/modules/core-common.ts:1005), `CoreCommon_StorybookInfo` (code/core/src/types/modules/core-common.ts:1017), `CoreConfig` (code/core/src/types/modules/core-common.ts:48), `CoreDocgenComponent` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/adapt-core-manifest.ts:18), `CoreTypes` (code/core/src/csf/core-annotations.ts:25), `CoreWebpackCompiler` (code/core/src/types/modules/webpack.ts:1), `CouldNotEvaluateFrameworkError` (code/core/src/server-errors.ts:109), `CreateDocsToolsetOptions` (code/core/src/shared/open-service/toolsets/docs/definition.ts:44), `CreateToolsDeps` (code/core/src/cli/tools/sdk/create-tools.ts:62), `CreateToolsOptions` (code/core/src/cli/tools/sdk/types.ts:26), `CriticalPresetLoadError` (code/core/src/server-errors.ts:925), `CsfComponentImport` (code/core/src/csf-tools/CsfFile.ts:346), `CsfEnricher` (code/core/src/types/modules/core-common.ts:549), `CsfFile` (code/core/src/csf-tools/CsfFile.ts:352), `CsfInspection` (code/core/src/csf-tools/CsfObject.ts:91), `CsfKeys` (code/core/src/csf-tools/ConfigKeys.ts:19), `CsfListInspection` (code/core/src/csf-tools/CsfObject.ts:101), `CsfMutationDiagnostic` (code/core/src/csf-tools/CsfObject.ts:74), `CsfMutationDiagnosticCode` (code/core/src/csf-tools/CsfObject.ts:57), `CsfMutationResult` (code/core/src/csf-tools/CsfObject.ts:110), `CsfMutationTarget` (code/core/src/csf-tools/CsfObject.ts:72), `CsfObject` (code/core/src/csf-tools/CsfObject.ts:126), `CsfObjectLookup` (code/core/src/csf-tools/CsfObject.ts:115), `CsfObjectOptions` (code/core/src/csf-tools/CsfObject.ts:340), `CsfObjectTarget` (code/core/src/csf-tools/CsfObject.ts:51), `CsfOptions` (code/core/src/csf-tools/CsfFile.ts:264), `CsfPath` (code/core/src/csf-tools/CsfObjectPath.ts:36), `CsfPattern` (code/core/src/csf-tools/CsfObjectPath.ts:51), `CsfSourceMap` (code/core/src/csf-tools/CsfFile.ts:1433), `CsfValue` (code/core/src/csf-tools/estree/values.ts:87), `DEEPLY_EQUAL` (code/core/src/router/utils.ts:46), `DEFAULT_FILES_PATTERN` (code/core/src/common/utils/normalize-stories.ts:15), `DL` (code/core/src/components/components/typography/elements/DL.tsx:5), `DOCS_MANIFEST_PATH` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:40), `DOCS_PREPARED` (code/core/src/core-events/index.ts:117), `DOCS_RENDERED` (code/core/src/core-events/index.ts:118), `DOCS_TOOLSET_INSTRUCTIONS` (code/core/src/shared/open-service/toolsets/docs/instructions.ts:12), `DeclarationDocs` (code/core/src/common/utils/declaration-docs.ts:14), `DeclaredSubcomponent` (code/core/src/common/utils/subcomponents.ts:6), `DecoratorApplicator` (code/core/src/csf/story.ts:329), `Dependency` (code/core/src/telemetry/types.ts:55), `Div` (code/core/src/components/components/typography/elements/Div.tsx:5), `Doc` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:183), `DocEntry` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:173), `DocV0` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:57), `DocV1` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:115), `Docblock` (code/core/src/csf-tools/jsdoc.ts:73), `DocgenDetail` (code/core/src/shared/open-service/services/docgen/types.ts:30), `DocgenError` (code/core/src/shared/open-service/services/docgen/types.ts:33), `DocgenFlowType` (code/core/src/docs-tools/argTypes/docgen/types.ts:23), `DocgenInfo` (code/core/src/docs-tools/argTypes/docgen/types.ts:42), `DocgenJsDocTags` (code/core/src/shared/open-service/services/docgen/types.ts:39), `DocgenMiddleware` (code/core/src/shared/open-service/services/docgen/types.ts:114), `DocgenPayload` (code/core/src/shared/open-service/services/docgen/types.ts:47), `DocgenProgramOptions` (code/core/src/component-meta/types.ts:49), `DocgenPropDefaultValue` (code/core/src/docs-tools/argTypes/docgen/types.ts:36), `DocgenPropType` (code/core/src/docs-tools/argTypes/docgen/types.ts:17), `DocgenProvider` (code/core/src/shared/open-service/services/docgen/types.ts:105), `DocgenProviderDescriptor` (code/core/src/shared/open-service/services/docgen/types.ts:125), `DocgenProviderInput` (code/core/src/shared/open-service/services/docgen/types.ts:16), `DocgenResult` (code/core/src/common/utils/lazy-docgen-middleware.ts:54), `DocgenService` (code/core/src/shared/open-service/services/docgen/definition.ts:196), `DocgenSubcomponent` (code/core/src/shared/open-service/services/docgen/types.ts:73), `DocgenType` (code/core/src/docs-tools/argTypes/docgen/types.ts:10), `DocgenTypeScriptOptions` (code/core/src/common/utils/typescript-for-docgen.ts:82), `DocgenTypeScriptType` (code/core/src/docs-tools/argTypes/docgen/types.ts:30), `DocgenWorkerModule` (code/core/src/shared/open-service/services/docgen/types.ts:143), `DocsAccess` (code/core/src/shared/open-service/toolsets/docs/access.ts:26), `DocsAnchor` (code/core/src/types/modules/indexer.ts:84), `DocsIndexEntry` (code/core/src/types/modules/indexer.ts:91), `DocsIndexInput` (code/core/src/types/modules/indexer.ts:166), `DocsListOutput` (code/core/src/shared/open-service/toolsets/docs/definition.ts:56), `DocsListedEntry` (code/core/src/shared/open-service/toolsets/docs/suggest.ts:5), `DocsManifestEntry` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:70), `DocsManifestMap` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:164), `DocsManifestMapV0` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:103), `DocsManifestMapV1` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:148), `DocsManifestRefEntry` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:57), `DocsOptions` (code/core/src/types/modules/core-common.ts:431), `DocsPreparedPayload` (code/core/src/types/modules/channelApi.ts:39), `DocsRenderFunction` (code/core/src/types/modules/docs.ts:125), `DocsShowOutput` (code/core/src/shared/open-service/toolsets/docs/definition.ts:64), `DocsShowStoryOutput` (code/core/src/shared/open-service/toolsets/docs/definition.ts:81), `DocsSource` (code/core/src/shared/open-service/toolsets/docs/multi-source.ts:23), `DocsToolset` (code/core/src/shared/open-service/toolsets/docs/definition.ts:679), `DocumentWrapper` (code/core/src/components/components/typography/DocumentWrapper.tsx:3), `ESTreeNode` (code/core/src/csf-tools/estree/ast.ts:10), `ElementA11yParameterError` (code/core/src/preview-errors.ts:451), `ElementRef` (code/core/src/instrumenter/types.ts:41), `EmptyIndexError` (code/core/src/preview-errors.ts:173), `EmptyTabContent` (code/core/src/components/components/Tabs/EmptyTabContent.tsx:47), `EnrichCsfOptions` (code/core/src/csf-tools/enrichCsf.ts:13), `Entry` (code/core/src/types/modules/core-common.ts:424), `EntryName` (code/core/src/shared/open-service/toolsets/docs/access.ts:37), `EnvironmentMismatchError` (code/core/src/cli/tools/sdk/errors.ts:57), `ErrorCollector` (code/core/src/telemetry/error-collector.ts:13), `ErrorFormatter` (code/core/src/components/components/ErrorFormatter/ErrorFormatter.tsx:25), `Event` (code/core/src/shared/universal-store/types.ts:58), `EventInfo` (code/core/src/shared/universal-store/types.ts:16), `EventType` (code/core/src/telemetry/types.ts:9), `ExecaCommandErrorData` (code/core/src/server-errors.ts:1431), `ExecaCommandFailedError` (code/core/src/server-errors.ts:1469), `ExecuteCommandOptions` (code/core/src/common/utils/command.ts:23), `Experimental_ChangeDetectionReadiness` (code/core/src/core-server/change-detection/readiness.ts:1), `ExportOrigin` (code/core/src/common/utils/follow-export.ts:8), `ExportReader` (code/core/src/common/utils/follow-export.ts:21), `ExtractProps` (code/core/src/docs-tools/argTypes/docgen/extractDocgenProps.ts:17), `ExtractedJsDoc` (code/core/src/docs-tools/argTypes/jsdocParser.ts:23), `ExtractedJsDocParam` (code/core/src/docs-tools/argTypes/jsdocParser.ts:12), `ExtractedJsDocReturns` (code/core/src/docs-tools/argTypes/jsdocParser.ts:18), `ExtractedProp` (code/core/src/docs-tools/argTypes/docgen/extractDocgenProps.ts:10), `FORCE_REMOUNT` (code/core/src/core-events/index.ts:120), `FORCE_RE_RENDER` (code/core/src/core-events/index.ts:119), `Feature` (code/core/src/types/modules/features.ts:1), `FileChange` (code/core/src/component-meta/types.ts:4), `FileChangeEvent` (code/core/src/shared/open-service/services/module-graph/engine/adapters/types.ts:16), `FileExtensionInfo` (code/core/src/component-meta/parse-tsconfig.ts:35), `FileLockOptions` (code/core/src/common/utils/file-lock.ts:22), `FileOptions` (code/core/src/common/utils/cli.ts:24), `FileSnapshotCache` (code/core/src/component-meta/ProjectFileTracker.ts:4), `FileSystemCache` (code/core/src/common/utils/file-cache.ts:29), `FilterFunction` (code/core/src/types/modules/api.ts:66), `FindPackageVersionsError` (code/core/src/server-errors.ts:1342), `Form` (code/core/src/components/components/Form/Form.tsx:11), `FormatCsfOptions` (code/core/src/csf-tools/CsfFile.ts:1437), `FoundStory` (code/core/src/shared/open-service/toolsets/stories/find-story-ids.ts:11), `FunctionNode` (code/core/src/csf-tools/story-shape/utils.ts:19), `GHOST_STORIES_REQUEST` (code/core/src/core-events/index.ts:168), `GHOST_STORIES_RESPONSE` (code/core/src/core-events/index.ts:169), `GLOBALS_UPDATED` (code/core/src/core-events/index.ts:121), `GenerateNewProjectOnInitError` (code/core/src/server-errors.ts:1131), `GeneratedMap` (code/core/src/csf-tools/estree/editor.ts:32), `GetStorybookData` (code/core/src/cli/getStorybookData.ts:104), `GlobalTypes` (code/core/src/csf/story.ts:164), `Globals` (code/core/src/csf/story.ts:161), `GlobalsUpdatedPayload` (code/core/src/types/modules/channelApi.ts:24), `GoogleFontsDownloadError` (code/core/src/server-errors.ts:970), `GoogleFontsLoadingError` (code/core/src/server-errors.ts:984), `H1` (code/core/src/components/components/typography/elements/H1.tsx:5), `H2` (code/core/src/components/components/typography/elements/H2.tsx:5), `H3` (code/core/src/components/components/typography/elements/H3.tsx:5), `H4` (code/core/src/components/components/typography/elements/H4.tsx:5), `H5` (code/core/src/components/components/typography/elements/H5.tsx:5), `H6` (code/core/src/components/components/typography/elements/H6.tsx:5), `HEARTBEAT_INTERVAL` (code/core/src/channels/websocket/index.ts:33), `HR` (code/core/src/components/components/typography/elements/HR.tsx:3), `HandledError` (code/core/src/common/utils/HandledError.ts:1), `HoleMarks` (code/core/src/docs-tools/snippetTemplate.ts:276), `HolePlace` (code/core/src/docs-tools/snippetTemplate.ts:29), `HoleRef` (code/core/src/docs-tools/snippetTemplate.ts:39), `HostValidationOptions` (code/core/src/core-server/utils/getHostValidationMiddleware.ts:12), `IErrorWithStdErrAndStdOut` (code/core/src/telemetry/sanitize.ts:6), `INSTALL_ERROR_TAIL_LINES` (code/core/src/common/js-package-manager/util.ts:363), `Img` (code/core/src/components/components/typography/elements/Img.tsx:3), `ImplicitActionsDuringRendering` (code/core/src/preview-errors.ts:69), `ImportBinding` (code/core/src/csf-tools/story-shape/imports.ts:3), `ImportBindings` (code/core/src/csf-tools/estree/imports.ts:19), `ImportParser` (code/core/src/shared/open-service/services/module-graph/engine/parser-registry/types.ts:31), `ImportParserContext` (code/core/src/shared/open-service/services/module-graph/engine/parser-registry/types.ts:18), `ImportRef` (code/core/src/csf-tools/story-shape/import-statements.ts:5), `IncludeExcludeOptions` (code/core/src/csf/export-story.ts:5), `IncompatiblePostCssConfigError` (code/core/src/server-errors.ts:1357), `IndexEntry` (code/core/src/types/modules/indexer.ts:98), `IndexEntryLegacy` (code/core/src/types/modules/addons.ts:52), `IndexInput` (code/core/src/types/modules/indexer.ts:172), `IndexInputStats` (code/core/src/types/modules/indexer.ts:100), `IndexedCSFFile` (code/core/src/types/modules/indexer.ts:38), `IndexedStory` (code/core/src/types/modules/indexer.ts:32), `Indexer` (code/core/src/types/modules/indexer.ts:56), `IndexerOptions` (code/core/src/types/modules/indexer.ts:28), `InferTypes` (code/core/src/csf/csf-factories.ts:48), `InitPayload` (code/core/src/telemetry/types.ts:170), `InputType` (code/core/src/csf/story.ts:107), `InstallationMetadata` (code/core/src/common/js-package-manager/types.ts:2), `InterPresetOptions` (code/core/src/common/presets.ts:26), `InvalidBasePathError` (code/core/src/server-errors.ts:749), `InvalidBlockOfPropError` (code/core/src/preview-errors.ts:398), `InvalidChannelPageError` (code/core/src/preview-errors.ts:41), `InvalidFrameworkNameError` (code/core/src/server-errors.ts:92), `InvalidStoriesEntryError` (code/core/src/server-errors.ts:144), `InvokedToolsetOutcome` (code/core/src/shared/open-service/toolset-definition.ts:257), `JSONEditPath` (code/core/src/cli/angular/helpers.ts:38), `JsDocParam` (code/core/src/docs-tools/argTypes/docgen/PropDef.ts:3), `JsDocParsingOptions` (code/core/src/docs-tools/argTypes/jsdocParser.ts:30), `JsDocParsingResult` (code/core/src/docs-tools/argTypes/jsdocParser.ts:34), `JsDocReturns` (code/core/src/docs-tools/argTypes/docgen/PropDef.ts:8), `JsDocTagMap` (code/core/src/csf-tools/jsdoc.ts:5), `JsDocTags` (code/core/src/docs-tools/argTypes/docgen/PropDef.ts:12), `JsPackageManager` (code/core/src/common/js-package-manager/JsPackageManager.ts:109), `JsPackageManagerFactory` (code/core/src/common/js-package-manager/JsPackageManagerFactory.ts:32), `JsonRef` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:13), `KeyboardEventLike` (code/core/src/manager-api/lib/shortcut.ts:14), `KnownToolsets` (code/core/src/shared/open-service/toolset-types.ts:12), `KnownVersion` (code/core/src/common/utils/project-record/project-record.ts:194), `LI` (code/core/src/components/components/typography/elements/LI.tsx:5), `LOCK_FILES` (code/core/src/common/js-package-manager/constants.ts:7), `LazyDocgenMiddlewareOptions` (code/core/src/common/utils/lazy-docgen-middleware.ts:51), `LegacyAnnotatedStoryFn` (code/core/src/csf/story.ts:559), `LegacyStoryAnnotationsOrFn` (code/core/src/csf/story.ts:565), `LegacyStoryFn` (code/core/src/csf/story.ts:309), `Link` (code/core/src/components/components/typography/link/link.tsx:196), `LinkProps` (code/core/src/router/types.ts:23), `Listener` (code/core/src/channels/types.ts:24), `LoadCtx` (code/core/src/shared/open-service/types.ts:304), `LoadOptions` (code/core/src/types/modules/core-common.ts:242), `LoadSelf` (code/core/src/shared/open-service/types.ts:248), `LoadStatus` (code/core/src/shared/open-service/types.ts:115), `LoadedPreset` (code/core/src/types/modules/core-common.ts:168), `LoaderFunction` (code/core/src/csf/story.ts:251), `LocalTools` (code/core/src/cli/tools/sdk/types.ts:149), `Located` (code/core/src/csf-tools/CsfFile.ts:191), `Location` (code/core/src/router/router.tsx:89), `LocationProvider` (code/core/src/router/router.tsx:151), `LogItem` (code/core/src/instrumenter/types.ts:60), `LogLevel` (code/core/src/node-logger/logger/logger.ts:46), `MANAGER_INERT_ATTRIBUTE_CHANGED` (code/core/src/core-events/index.ts:174), `MAX_DEFAULT_VALUE_SUMMARY_LENGTH` (code/core/src/docs-tools/argTypes/utils.ts:4), `MAX_STORIES_TO_SHOW` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/markdown.ts:29), `MAX_SUMMARY_LENGTH` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/extract-docs-summary.ts:4), `MAX_TYPE_SUMMARY_LENGTH` (code/core/src/docs-tools/argTypes/utils.ts:3), `MDX_SERVICE_ID` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:16), `MIN_SUPPORTED_NODE_DESCRIPTION` (code/core/src/common/node-version.ts:43), `MIN_SUPPORTED_NODE_VERSIONS` (code/core/src/common/node-version.ts:13), `MIN_SUPPORTED_TYPES_NODE_RANGE` (code/core/src/common/node-version.ts:38), `MainFileEvaluationError` (code/core/src/server-errors.ts:1062), `MainFileMissingError` (code/core/src/server-errors.ts:1032), `ManifestError` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:28), `ManifestFeatures` (code/core/src/cli/skills/manifest-status.ts:3), `ManifestGetError` (code/core/src/shared/open-service/toolsets/docs/sources.ts:87), `ManifestProvider` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:46), `ManifestStatus` (code/core/src/cli/skills/manifest-status.ts:15), `Manifests` (code/core/src/types/modules/core-common.ts:547), `Match` (code/core/src/router/router.tsx:149), `MdxCompileOptions` (code/addons/docs/src/mdx-loader.ts:5), `MdxDocPayload` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:30), `MdxError` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:19), `MdxFileWithNoCsfReferencesError` (code/core/src/preview-errors.ts:157), `MdxPayload` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:42), `MdxServiceContract` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:73), `MeasureTypes` (code/core/src/measure/types.ts:18), `MemoryRouter` (code/core/src/router/router.tsx:153), `MetaComponentResolution` (code/core/src/common/utils/resolve-meta-component.ts:44), `MetaComponentResolverOptions` (code/core/src/common/utils/resolve-meta-component.ts:61), `MetaInput` (code/core/src/csf/csf-factories.ts:138), `MetaTypes` (code/core/src/csf/csf-factories.ts:150), `Middleware` (code/core/src/types/modules/core-common.ts:312), `MinNodeVersion` (code/core/src/common/node-version.ts:3), `MinimumReleaseAgeHandledError` (code/core/src/server-errors.ts:1181), `MissingAngularJsonError` (code/core/src/server-errors.ts:847), `MissingBuilderError` (code/core/src/server-errors.ts:949), `MissingFrameworkFieldError` (code/core/src/server-errors.ts:76), `MissingRenderToCanvasError` (code/core/src/preview-errors.ts:103), `MissingStoryAfterHmrError` (code/core/src/preview-errors.ts:52), `MissingStoryFromCsfFileError` (code/core/src/preview-errors.ts:204), `MixedFactoryError` (code/core/src/csf-tools/CsfFile.ts:297), `MockCall` (code/core/src/mocking-utils/extract.ts:22), `MockRewriteSourceMap` (code/core/src/mocking-utils/extract.ts:49), `MockUniversalStore` (code/core/src/shared/universal-store/mock.ts:40), `Modal` (code/core/src/components/components/Modal/Modal.tsx:203), `ModalDecorator` (code/core/src/components/components/Modal/Modal.tsx:209), `ModuleExport` (code/core/src/types/modules/story.ts:32), `ModuleExports` (code/core/src/types/modules/story.ts:33), `ModuleGraphService` (code/core/src/shared/open-service/services/module-graph/definition.ts:296), `ModuleImportFn` (code/core/src/types/modules/story.ts:34), `ModuleMockerInterceptor` (code/core/src/mocking-utils/mocker-runtime.js:5), `ModuleResolver` (code/core/src/common/utils/module-resolver.ts:17), `ModuleResolverOptions` (code/core/src/common/utils/module-resolver.ts:7), `MountMustBeDestructuredError` (code/core/src/preview-errors.ts:238), `MultipleMetaError` (code/core/src/csf-tools/CsfFile.ts:286), `NAVIGATE_URL` (code/core/src/core-events/index.ts:122), `NON_AGGREGATED_STATUS_TYPE_IDS` (code/core/src/shared/status-store/index.ts:82), `NamedOrDefaultProjectAnnotations` (code/core/src/types/modules/story.ts:52), `NavigateFunction` (code/core/src/router/types.ts:14), `NavigateOptions` (code/core/src/router/types.ts:12), `NextJsSharpError` (code/core/src/preview-errors.ts:348), `NextjsRouterMocksNotAvailable` (code/core/src/preview-errors.ts:365), `NoFreePortError` (code/core/src/server-errors.ts:1101), `NoMatchingExportError` (code/core/src/server-errors.ts:1015), `NoMetaError` (code/core/src/csf-tools/CsfFile.ts:274), `NoRenderFunctionError` (code/core/src/preview-errors.ts:268), `NoStatsForViteDevError` (code/core/src/server-errors.ts:1317), `NoStoryMatchError` (code/core/src/preview-errors.ts:188), `NoStoryMountedError` (code/core/src/preview-errors.ts:281), `Node` (code/core/src/mocking-utils/esmWalker.ts:44), `NodeLinker` (code/core/src/telemetry/types.ts:145), `NormalizedComponentAnnotations` (code/core/src/types/modules/story.ts:66), `NormalizedProjectAnnotations` (code/core/src/types/modules/story.ts:55), `NormalizedStoriesSpecifier` (code/core/src/types/modules/indexer.ts:20), `NormalizedStoryAnnotations` (code/core/src/types/modules/story.ts:78), `NormalizedStoryDeclaration` (code/core/src/csf-tools/story-shape/normalize-story.ts:7), `NotFoundStory` (code/core/src/shared/open-service/toolsets/stories/find-story-ids.ts:17), `NpmOptions` (code/core/src/cli/NpmOptions.ts:3), `NuxtModuleAddFailedError` (code/core/src/server-errors.ts:1586), `NxProjectDetectedError` (code/core/src/server-errors.ts:62), `OL` (code/core/src/components/components/typography/elements/OL.tsx:15), `OPEN_IN_EDITOR_REQUEST` (code/core/src/core-events/index.ts:172), `OPEN_IN_EDITOR_RESPONSE` (code/core/src/core-events/index.ts:173), `OpenInEditorRequestPayload` (code/core/src/core-events/data/open-in-editor.ts:1), `OpenInEditorResponsePayload` (code/core/src/core-events/data/open-in-editor.ts:3), `OpenServiceAsyncRecipeError` (code/core/src/server-errors.ts:317), `OpenServiceAsyncSchemaError` (code/core/src/server-errors.ts:229), `OpenServiceCyclicStateError` (code/core/src/server-errors.ts:329), `OpenServiceDocgenMissingComponentError` (code/core/src/server-errors.ts:258), `OpenServiceDuplicateRegistrationError` (code/core/src/server-errors.ts:174), `OpenServiceDuplicateToolNameError` (code/core/src/server-errors.ts:728), `OpenServiceDuplicateToolsetError` (code/core/src/server-errors.ts:635), `OpenServiceGitRefError` (code/core/src/server-errors.ts:671), `OpenServiceInternalServiceError` (code/core/src/server-errors.ts:196), `OpenServiceInvalidStaticPathError` (code/core/src/server-errors.ts:218), `OpenServiceInvalidToolsetMethodIdError` (code/core/src/server-errors.ts:713), `OpenServiceLoadedDrainExceededError` (code/core/src/server-errors.ts:247), `OpenServiceMissingChannelError` (code/core/src/server-errors.ts:269), `OpenServiceMissingOriginError` (code/core/src/server-errors.ts:568), `OpenServiceMissingServiceError` (code/core/src/server-errors.ts:185), `OpenServiceMissingToolsetError` (code/core/src/server-errors.ts:624), `OpenServiceModuleGraphUnavailableError` (code/core/src/server-errors.ts:654), `OpenServiceOperationNameCollisionError` (code/core/src/server-errors.ts:557), `OpenServiceRemoteCommandConfigDriftError` (code/core/src/server-errors.ts:306), `OpenServiceRemoteCommandDisconnectedError` (code/core/src/server-errors.ts:282), `OpenServiceRemoteCommandUnhandledError` (code/core/src/server-errors.ts:293), `OpenServiceServicesAppliedTwiceError` (code/core/src/server-errors.ts:612), `OpenServiceStaticSnapshotInvalidError` (code/core/src/manager-errors.ts:94), `OpenServiceStaticSnapshotLoadError` (code/core/src/manager-errors.ts:71), `OpenServiceTestRunTimeoutError` (code/core/src/server-errors.ts:601), `OpenServiceToolsetOutputMismatchError` (code/core/src/server-errors.ts:693), `OpenServiceUnimplementedOperationError` (code/core/src/server-errors.ts:207), `OpenServiceUnknownStoryIdsError` (code/core/src/server-errors.ts:588), `OpenServiceValidationError` (code/core/src/server-errors.ts:161), `OpeningTag` (code/core/src/docs-tools/snippetLayout.ts:18), `OperationDescriptor` (code/core/src/shared/open-service/types.ts:281), `Other` (code/core/src/router/types.ts:7), `OutlineTypes` (code/core/src/outline/types.ts:18), `OverrideSource` (code/core/src/common/js-package-manager/overrides.ts:5), `Overrides` (code/core/src/common/js-package-manager/overrides.ts:2), `P` (code/core/src/components/components/typography/elements/P.tsx:5), `PLAY_FUNCTION_THREW_EXCEPTION` (code/core/src/core-events/index.ts:123), `PRELOAD_ENTRIES` (code/core/src/core-events/index.ts:125), `PREVIEW_BUILDER_PROGRESS` (code/core/src/core-events/index.ts:127), `PREVIEW_INITIALIZED` (code/core/src/core-events/index.ts:126), `PREVIEW_KEYDOWN` (code/core/src/core-events/index.ts:128), `PackageInstallDependencyConflictError` (code/core/src/server-errors.ts:1496), `PackageInstallFailedError` (code/core/src/server-errors.ts:1481), `PackageInstallMissingManifestError` (code/core/src/server-errors.ts:1511), `PackageJsonInfo` (code/core/src/common/js-package-manager/JsPackageManager.ts:103), `PackageJsonWithDepsAndDevDeps` (code/core/src/common/js-package-manager/PackageJson.ts:3), `PackageJsonWithMaybeDeps` (code/core/src/common/js-package-manager/PackageJson.ts:6), `PackageManagerBinaryNotFoundError` (code/core/src/server-errors.ts:1556), `PackageManagerName` (code/core/src/common/js-package-manager/JsPackageManager.ts:29), `PackageMetadata` (code/core/src/common/js-package-manager/types.ts:1), `Parameters` (code/core/src/csf/story.ts:28), `ParseFileArgs` (code/core/src/shared/open-service/services/module-graph/engine/parser-registry/types.ts:8), `ParseJsDoc` (code/core/src/docs-tools/argTypes/jsdocParser.ts:41), `ParsedDocgen` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/parse-react-docgen.ts:8), `ParsedModule` (code/core/src/oxc-parser/types.ts:49), `PartialArgsStoryFn` (code/core/src/types/modules/composedStory.ts:30), `PartialStoryFn` (code/core/src/csf/story.ts:304), `Path` (code/core/src/types/modules/csf.ts:98), `Payload` (code/core/src/telemetry/types.ts:127), `PayloadErrorHandler` (code/core/src/telemetry/index.ts:128), `PayloadFactory` (code/core/src/telemetry/types.ts:131), `PayloadInput` (code/core/src/telemetry/types.ts:133), `Placeholder` (code/core/src/components/components/placeholder/placeholder.tsx:22), `PlayFunction` (code/core/src/csf/story.ts:295), `PlaywrightInstallFailedError` (code/core/src/server-errors.ts:1571), `PnpmIgnoredBuildsError` (code/core/src/server-errors.ts:1526), `PnpmNoTtyModulesDirError` (code/core/src/server-errors.ts:1541), `PnpmNodeLinker` (code/core/src/telemetry/types.ts:141), `Popover` (code/core/src/components/components/Popover/Popover.tsx:101), `PopoverProps` (code/core/src/components/components/Popover/Popover.tsx:10), `PopoverProvider` (code/core/src/components/components/Popover/PopoverProvider.tsx:67), `PopoverProviderProps` (code/core/src/components/components/Popover/PopoverProvider.tsx:11), `PopperPlacement` (code/core/src/components/components/shared/overlayHelpers.tsx:25), `Positioned` (code/core/src/mocking-utils/esmWalker.ts:39), `PostMessageTransport` (code/core/src/channels/postmessage/index.ts:75), `Pre` (code/core/src/components/components/typography/elements/Pre.tsx:5), `PreloadEntriesPayload` (code/core/src/core-events/data/preload.ts:5), `PreloadSource` (code/core/src/core-events/data/preload.ts:3), `PreparedMeta` (code/core/src/types/modules/story.ts:117), `PreparedStory` (code/core/src/types/modules/story.ts:99), `Preset` (code/core/src/types/modules/core-common.ts:416), `PresetConfig` (code/core/src/types/modules/core-common.ts:174), `PresetProperty` (code/core/src/types/modules/core-common.ts:987), `PresetPropertyFn` (code/core/src/types/modules/core-common.ts:991), `PresetValue` (code/core/src/types/modules/core-common.ts:985), `Presets` (code/core/src/types/modules/core-common.ts:107), `PreviewAddon` (code/core/src/csf/csf-factories.ts:91), `PreviewAddonEntry` (code/core/src/csf/csf-factories.ts:46), `PreviewAnnotation` (code/core/src/types/modules/core-common.ts:1003), `PreviewStoriesOutput` (code/core/src/shared/open-service/toolsets/stories/definition.ts:53), `PrintHole` (code/core/src/docs-tools/snippetTemplate.ts:61), `ProcessInfo` (code/core/src/common/utils/process-ancestry.ts:4), `ProgramBackedProject` (code/core/src/component-meta/ProgramBackedProject.ts:39), `ProgramLike` (code/core/src/component-meta/ProgramBackedProject.ts:15), `ProgramProvider` (code/core/src/component-meta/ProgramBackedProject.ts:21), `ProgressSpinner` (code/core/src/components/components/ProgressSpinner/ProgressSpinner.tsx:66), `ProjectAnnotations` (code/core/src/csf/story.ts:414), `ProjectAnnotationsAlreadyAppliedError` (code/core/src/preview-errors.ts:429), `ProjectCommandLine` (code/core/src/component-meta/types.ts:20), `ProjectFileTracker` (code/core/src/component-meta/ProjectFileTracker.ts:13), `ProjectObservation` (code/core/src/core-server/utils/observe-project.ts:20), `ProjectRecord` (code/core/src/common/utils/project-record/project-record.ts:36), `ProjectRecordAnswer` (code/core/src/common/utils/project-record/project-record.ts:24), `ProjectRecordDecision` (code/core/src/common/utils/project-record/project-record.ts:26), `ProjectRecordReadResult` (code/core/src/common/utils/project-record/project-record.ts:56), `ProjectType` (code/core/src/cli/projectTypes.ts:1), `PromptCancelReason` (code/core/src/node-logger/prompts/prompt-provider-base.ts:42), `PropDef` (code/core/src/docs-tools/argTypes/docgen/PropDef.ts:25), `PropDefaultValue` (code/core/src/docs-tools/argTypes/docgen/PropDef.ts:23), `PropSummaryValue` (code/core/src/docs-tools/argTypes/docgen/PropDef.ts:17), `PropType` (code/core/src/docs-tools/argTypes/docgen/PropDef.ts:22), `PropsExtractor` (code/core/src/docs-tools/argTypes/docgen/types.ts:6), `ProviderDocsAccessOptions` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:52), `ProviderDoesNotExtendBaseProviderError` (code/core/src/manager-errors.ts:24), `Query` (code/core/src/shared/open-service/types.ts:194), `QueryCtx` (code/core/src/shared/open-service/types.ts:298), `QueryDefinition` (code/core/src/shared/open-service/types.ts:345), `QueryFunctions` (code/core/src/shared/open-service/types.ts:207), `QuerySelf` (code/core/src/shared/open-service/types.ts:236), `QueryState` (code/core/src/shared/open-service/types.ts:131), `QueryStatus` (code/core/src/shared/open-service/types.ts:105), `QueuedEvent` (code/core/src/telemetry/index.ts:53), `REACT_BUILDER_DOCGEN_PACKAGES` (code/renderers/react/src/builder-docgen.ts:17), `REACT_DOCGEN_FALLBACK_RANGE` (code/core/src/common/utils/typescript-7-react-docgen-fallback.ts:4), `REF_MANIFEST_FETCH_TIMEOUT_MS` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:103), `REGISTER_SUBSCRIPTION` (code/core/src/core-events/index.ts:129), `RENDERERS_WITH_TYPESCRIPT_DOCGEN` (code/core/src/common/utils/typescript-for-docgen.ts:31), `REQUEST_WHATS_NEW_DATA` (code/core/src/core-events/index.ts:159), `RERUN_OUTSIDE_SANDBOX` (code/core/src/common/utils/blocked-network.ts:48), `RESET_STORY_ARGS` (code/core/src/core-events/index.ts:130), `RESULT_WHATS_NEW_DATA` (code/core/src/core-events/index.ts:160), `REVIEW_EVENTS` (code/core/src/shared/review/events.ts:8), `REVIEW_NAMESPACE` (code/core/src/shared/review/events.ts:2), `REVIEW_STATUS_TYPE_ID` (code/core/src/shared/status-store/index.ts:75), `ReExportEntry` (code/core/src/oxc-parser/types.ts:31), `ReactBuilderDocgenPackage` (code/renderers/react/src/builder-docgen.ts:28), `ReactDocgenOptions` (code/renderers/react/src/docgen/docgen-worker.ts:28), `ReactNativeOnDevicePeerMismatchError` (code/core/src/server-errors.ts:1601), `RecordDate` (code/core/src/common/utils/project-record/project-record.ts:14), `Ref` (code/core/src/types/modules/core-common.ts:181), `ReferenceContext` (code/core/src/csf-tools/story-shape/resolve-members.ts:44), `ReferenceModule` (code/core/src/csf-tools/story-shape/resolve-members.ts:37), `RemoveAddonOptions` (code/core/src/common/utils/remove.ts:10), `RenderContext` (code/core/src/types/modules/story.ts:136), `RenderContextCallbacks` (code/core/src/types/modules/docs.ts:14), `RenderData` (code/core/src/router/types.ts:21), `RenderFunction` (code/core/src/csf-tools/story-shape/render.ts:13), `RenderPhase` (code/core/src/preview-api/modules/preview-web/render/StoryRender.ts:37), `RenderResolution` (code/core/src/csf-tools/story-shape/render.ts:26), `RenderToCanvas` (code/core/src/types/modules/story.ts:38), `Renderer` (code/core/src/csf/story.ts:198), `RendererName` (code/core/src/types/modules/core-common.ts:46), `RequestData` (code/core/src/core-events/data/request-response.ts:1), `RequestResponseError` (code/core/src/manager-api/lib/request-response.ts:4), `RequiresOwnMcpError` (code/core/src/shared/open-service/toolsets/docs/sources.ts:73), `RequiresOwnMcpNotice` (code/core/src/shared/open-service/toolsets/docs/sources.ts:24), `ResetWrapper` (code/core/src/components/components/typography/ResetWrapper.tsx:12), `ResolveImportOptions` (code/core/src/common/utils/interpret-files.ts:27), `ResolvedArgValue` (code/core/src/csf-tools/story-shape/resolve-arg-value.ts:26), `ResolvedDocsEntry` (code/core/src/shared/open-service/toolsets/docs/access.ts:22), `ResolvedMembers` (code/core/src/csf-tools/story-shape/resolve-members.ts:21), `ResolvedMetaComponent` (code/core/src/common/utils/resolve-meta-component.ts:22), `ResolvedModuleExport` (code/core/src/types/modules/docs.ts:47), `ResolvedModuleExportFromType` (code/core/src/types/modules/docs.ts:34), `ResolvedModuleExportType` (code/core/src/types/modules/docs.ts:24), `ResolvedStoryArgs` (code/core/src/csf-tools/story-shape/resolve-story-args.ts:19), `ResponseData` (code/core/src/core-events/data/request-response.ts:6), `ReviewCollection` (code/core/src/shared/review/review-state.ts:12), `ReviewState` (code/core/src/shared/review/review-state.ts:18), `RewriteSbMockImportCallsOptions` (code/core/src/mocking-utils/extract.ts:63), `Route` (code/core/src/router/router.tsx:149), `RouterData` (code/core/src/router/types.ts:16), `RunEnvironment` (code/core/src/telemetry/run-environment.ts:7), `RuntimeService` (code/core/src/shared/open-service/types.ts:521), `SAVE_STORY_REQUEST` (code/core/src/core-events/index.ts:164), `SAVE_STORY_RESPONSE` (code/core/src/core-events/index.ts:165), `SBArrayType` (code/core/src/csf/SBType.ts:10), `SBEnumType` (code/core/src/csf/SBType.ts:23), `SBIntersectionType` (code/core/src/csf/SBType.ts:28), `SBLiteralType` (code/core/src/csf/SBType.ts:36), `SBNodeType` (code/core/src/csf/SBType.ts:14), `SBObjectType` (code/core/src/csf/SBType.ts:19), `SBOtherType` (code/core/src/csf/SBType.ts:44), `SBScalarType` (code/core/src/csf/SBType.ts:6), `SBTupleType` (code/core/src/csf/SBType.ts:40), `SBType` (code/core/src/csf/SBType.ts:49), `SBUnionType` (code/core/src/csf/SBType.ts:32), `SCHEMA_VERSION` (code/core/src/common/utils/project-record/project-record.ts:33), `SELECT_STORY` (code/core/src/core-events/index.ts:131), `SERVER_CHANNEL_PATH` (code/core/src/channels/websocket/index.ts:34), `SESSION_TIMEOUT` (code/core/src/telemetry/session-id.ts:5), `SET_CONFIG` (code/core/src/core-events/index.ts:132), `SET_CURRENT_STORY` (code/core/src/core-events/index.ts:133), `SET_FILTER` (code/core/src/core-events/index.ts:134), `SET_GLOBALS` (code/core/src/core-events/index.ts:135), `SET_INDEX` (code/core/src/core-events/index.ts:136), `SET_STORIES` (code/core/src/core-events/index.ts:137), `SET_WHATS_NEW_CACHE` (code/core/src/core-events/index.ts:161), `SHARED_STATE_CHANGED` (code/core/src/core-events/index.ts:138), `SHARED_STATE_SET` (code/core/src/core-events/index.ts:139), `SHARE_ISOLATE_MODE` (code/core/src/core-events/index.ts:175), `SIDEBAR_FILTER_CHANGED` (code/core/src/core-events/index.ts:177), `SIDEBAR_OPEN_CONTEXT_MENU` (code/core/src/core-events/index.ts:142), `SKILLS` (code/core/src/cli/skills/content/skills.ts:16), `SKILL_IDS` (code/core/src/cli/skills/content/skills.ts:6), `SNIPPET_INDENT` (code/core/src/docs-tools/snippetLayout.ts:5), `SNIPPET_PRINT_WIDTH` (code/core/src/docs-tools/snippetLayout.ts:2), `SNIPPET_RENDERED` (code/core/src/docs-tools/shared.ts:8), `STORIES_COLLAPSE_ALL` (code/core/src/core-events/index.ts:140), `STORIES_EXPAND_ALL` (code/core/src/core-events/index.ts:141), `STORYBOOK_PACKAGE_NAMES` (code/core/src/common/js-package-manager/util.ts:16), `STORYBOOK_PACKAGE_PATTERNS` (code/core/src/common/js-package-manager/util.ts:22), `STORYBOOK_VERSION_SPECIFIER_ENV` (code/core/src/common/utils/resolve-storybook-version-specifier.ts:5), `STORY_ARGS_UPDATED` (code/core/src/core-events/index.ts:143), `STORY_CHANGED` (code/core/src/core-events/index.ts:144), `STORY_ERRORED` (code/core/src/core-events/index.ts:145), `STORY_FILE_TEST_REGEXP` (code/core/src/common/utils/select-component-entry.ts:15), `STORY_FINISHED` (code/core/src/core-events/index.ts:151), `STORY_HOT_UPDATED` (code/core/src/core-events/index.ts:155), `STORY_INDEX_INVALIDATED` (code/core/src/core-events/index.ts:146), `STORY_MISSING` (code/core/src/core-events/index.ts:147), `STORY_PREPARED` (code/core/src/core-events/index.ts:148), `STORY_RENDERED` (code/core/src/core-events/index.ts:150), `STORY_RENDER_PHASE_CHANGED` (code/core/src/core-events/index.ts:149), `STORY_SPECIFIED` (code/core/src/core-events/index.ts:152), `STORY_THREW_EXCEPTION` (code/core/src/core-events/index.ts:153), `STORY_UNCHANGED` (code/core/src/core-events/index.ts:154), `SUPPORTED_ESLINT_EXTENSIONS` (code/core/src/cli/eslintPlugin.ts:30), `SaveStoryRequestPayload` (code/core/src/core-events/data/save-story.ts:1), `SaveStoryResponsePayload` (code/core/src/core-events/data/save-story.ts:8), `SavingGlobalSettingsFileError` (code/core/src/server-errors.ts:1388), `SchemaDescriptor` (code/core/src/shared/open-service/types.ts:39), `ScopeInfo` (code/core/src/csf-tools/estree/scope.ts:67), `ScrollArea` (code/core/src/components/components/ScrollArea/ScrollArea.tsx:95), `SecurityConfig` (code/core/src/types/modules/core-common.ts:732), `Select` (code/core/src/components/components/Select/Select.tsx:204), `SelectStoryPayload` (code/core/src/types/modules/channelApi.ts:13), `SemVer` (code/core/src/common/utils/project-record/project-record.ts:11), `Separator` (code/core/src/components/components/Bar/Separator.tsx:9), `SeparatorOptions` (code/core/src/csf/csf-utils.ts:45), `ServerApp` (code/core/src/types/modules/core-common.ts:318), `ServerInstructionsInputs` (code/core/src/cli/skills/content/build-workflow-instructions.ts:5), `ServerServiceRegistration` (code/core/src/shared/open-service/types.ts:547), `ServiceDefinition` (code/core/src/shared/open-service/types.ts:443), `ServiceDescriptor` (code/core/src/shared/open-service/types.ts:290), `ServiceId` (code/core/src/shared/open-service/types.ts:10), `ServiceInstance` (code/core/src/shared/open-service/types.ts:475), `ServiceInstanceOf` (code/core/src/shared/open-service/types.ts:499), `ServiceRegistrationOptions` (code/core/src/shared/open-service/types.ts:534), `ServiceRegistryApi` (code/core/src/shared/open-service/types.ts:512), `ServiceState` (code/core/src/shared/open-service/types.ts:31), `ServiceSummary` (code/core/src/shared/open-service/types.ts:274), `SetGlobalsPayload` (code/core/src/types/modules/channelApi.ts:18), `Settings` (code/core/src/cli/globalSettings.ts:106), `SetupAddonInConfigOptions` (code/core/src/common/utils/setup-addon-in-config.ts:8), `SkillId` (code/core/src/cli/skills/content/skills.ts:14), `SkillsInstallResult` (code/core/src/cli/installSkills.ts:26), `SkillsSource` (code/core/src/cli/installSkills.ts:24), `SnippetTemplate` (code/core/src/docs-tools/snippetTemplate.ts:23), `SourceEditor` (code/core/src/csf-tools/estree/editor.ts:90), `SourceEdits` (code/core/src/csf-tools/estree/editor.ts:47), `SourceListing` (code/core/src/shared/open-service/toolsets/docs/sources.ts:33), `SourceLocation` (code/core/src/csf-tools/estree/ast.ts:13), `SourceSnippetRuntime` (code/core/src/docs-tools/storyDocsCodePanel.ts:20), `SourceType` (code/core/src/docs-tools/shared.ts:10), `Spaced` (code/core/src/components/components/spaced/Spaced.tsx:63), `Span` (code/core/src/components/components/typography/elements/Span.tsx:5), `SpawnFailedError` (code/core/src/cli/tools/sdk/errors.ts:70), `SpinnerInstance` (code/core/src/node-logger/prompts/prompt-provider-base.ts:53), `StatelessTab` (code/core/src/components/components/Tabs/StatelessTab.tsx:57), `StatelessTabList` (code/core/src/components/components/Tabs/StatelessTabList.tsx:66), `StatelessTabListProps` (code/core/src/components/components/Tabs/StatelessTabList.tsx:62), `StatelessTabPanel` (code/core/src/components/components/Tabs/StatelessTabPanel.tsx:30), `StatelessTabPanelProps` (code/core/src/components/components/Tabs/StatelessTabPanel.tsx:9), `StatelessTabProps` (code/core/src/components/components/Tabs/StatelessTab.tsx:7), `StatelessTabsView` (code/core/src/components/components/Tabs/StatelessTabsView.tsx:31), `StatelessTabsViewProps` (code/core/src/components/components/Tabs/StatelessTabsView.tsx:27), `StaticMeta` (code/core/src/csf-tools/CsfFile.ts:319), `StaticStore` (code/core/src/shared/open-service/types.ts:4), `StaticStory` (code/core/src/csf-tools/CsfFile.ts:326), `Stats` (code/core/src/types/modules/core-common.ts:198), `Status` (code/core/src/shared/status-store/index.ts:64), `StatusByTypeId` (code/core/src/shared/status-store/index.ts:61), `StatusStore` (code/core/src/shared/status-store/index.ts:114), `StatusStoreByTypeId` (code/core/src/shared/status-store/index.ts:130), `StatusTypeId` (code/core/src/shared/status-store/index.ts:60), `StatusTypeIdMismatchError` (code/core/src/manager-errors.ts:51), `StatusValue` (code/core/src/shared/status-store/index.ts:9), `StatusesByStoryIdAndTypeId` (code/core/src/shared/status-store/index.ts:62), `StepFunction` (code/core/src/csf/story.ts:290), `StepLabel` (code/core/src/csf/story.ts:288), `StepRunner` (code/core/src/csf/story.ts:334), `StoreOptions` (code/core/src/manager-api/store.ts:55), `Store_CSFExports` (code/core/src/types/modules/composedStory.ts:23), `StoriesEntry` (code/core/src/types/modules/indexer.ts:18), `StoriesSpecifier` (code/core/src/types/modules/indexer.ts:6), `StoriesWithPartialProps` (code/core/src/types/modules/composedStory.ts:60), `StoryAnnotations` (code/core/src/csf/story.ts:538), `StoryAnnotationsOrFn` (code/core/src/csf/story.ts:575), `StoryArgs` (code/core/src/shared/open-service/services/story-docs/live-snippet.ts:19), `StoryArgsResolver` (code/core/src/csf-tools/story-shape/resolve-story-args.ts:32), `StoryContextForEnhancers` (code/core/src/csf/story.ts:221), `StoryContextUpdate` (code/core/src/csf/story.ts:241), `StoryContextWithArgTypes` (code/core/src/types/modules/story.ts:132), `StoryData` (code/core/src/router/utils.ts:10), `StoryDoc` (code/core/src/shared/open-service/services/story-docs/types.ts:23), `StoryDocsById` (code/core/src/shared/open-service/services/story-docs/types.ts:47), `StoryDocsCodePanelParameters` (code/core/src/docs-tools/storyDocsCodePanel.ts:3), `StoryDocsError` (code/core/src/shared/open-service/services/story-docs/types.ts:17), `StoryDocsPayload` (code/core/src/shared/open-service/services/story-docs/types.ts:55), `StoryDocsProvider` (code/core/src/shared/open-service/services/story-docs/types.ts:76), `StoryDocsProviderInput` (code/core/src/shared/open-service/services/story-docs/types.ts:12), `StoryDocsProviderPreset` (code/core/src/shared/open-service/services/story-docs/types.ts:91), `StoryDocsService` (code/core/src/shared/open-service/services/story-docs/definition.ts:183), `StoryFilePatterns` (code/core/src/component-meta/types.ts:43), `StoryFinishedPayload` (code/core/src/core-events/data/phases.ts:3), `StoryId` (code/core/src/csf/story.ts:11), `StoryIdentifier` (code/core/src/csf/story.ts:18), `StoryIndex` (code/core/src/types/modules/indexer.ts:185), `StoryIndexAccess` (code/core/src/shared/open-service/toolsets/stories/definition.ts:146), `StoryIndexEntry` (code/core/src/types/modules/indexer.ts:74), `StoryIndexFetchError` (code/core/src/preview-errors.ts:137), `StoryIndexGenerator` (code/core/src/core-server/utils/StoryIndexGenerator.ts:139), `StoryIndexInput` (code/core/src/types/modules/indexer.ts:158), `StoryIndexV3` (code/core/src/types/modules/indexer.ts:180), `StoryInput` (code/core/src/shared/open-service/toolsets/stories/story-input.ts:69), `StoryName` (code/core/src/csf/story.ts:14), `StoryPreparedPayload` (code/core/src/types/modules/channelApi.ts:31), `StoryReferenceResolver` (code/core/src/csf-tools/story-shape/resolve-members.ts:59), `StoryReferenceResolverOptions` (code/core/src/csf-tools/story-shape/reference-context.ts:10), `StoryReferences` (code/core/src/csf-tools/story-shape/resolve-members.ts:62), `StoryRenderOptions` (code/core/src/types/modules/docs.ts:19), `StoryStoreAccessedBeforeInitializationError` (code/core/src/preview-errors.ts:223), `StoryTest` (code/core/src/csf-tools/CsfFile.ts:336), `StoryTestResult` (code/core/src/shared/utils/test-result-types.ts:1), `StoryTestResultHistory` (code/core/src/shared/utils/test-result-types.ts:19), `StoryTestResultHistoryEntry` (code/core/src/shared/utils/test-result-types.ts:15), `StorybookAddon` (code/core/src/telemetry/types.ts:60), `StorybookBuilderTarget` (code/core/src/cli/angular/helpers.ts:74), `StorybookConfigOptions` (code/core/src/types/modules/core-common.ts:300), `StorybookConfigRaw` (code/core/src/types/modules/core-common.ts:765), `StorybookCoverageReporterOptions` (code/addons/vitest/src/node/coverage-reporter.ts:7), `StorybookDevServerDisconnectedError` (code/core/src/server-errors.ts:1116), `StorybookError` (code/core/src/storybook-error.ts:25), `StorybookFeatures` (code/core/src/types/modules/core-common.ts:564), `StorybookIcon` (code/core/src/components/brand/StorybookIcon.tsx:3), `StorybookInstallContext` (code/core/src/common/js-package-manager/util.ts:12), `StorybookInternalParameters` (code/core/src/types/modules/csf.ts:93), `StorybookLogo` (code/core/src/components/brand/StorybookLogo.tsx:7), `StorybookMetadata` (code/core/src/telemetry/types.ts:64), `StorybookParameters` (code/core/src/types/modules/csf.ts:72), `StorybookTypes` (code/core/src/types/modules/csf.ts:89), `StrictArgTypes` (code/core/src/csf/story.ts:159), `StrictArgs` (code/core/src/csf/story.ts:153), `StrictInputType` (code/core/src/csf/story.ts:144), `StrictParameters` (code/core/src/csf/story.ts:32), `StyledConsoleLogger` (code/core/src/node-logger/logger/console.ts:340), `SubcomponentManifest` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:82), `SupportedBuilder` (code/core/src/types/modules/builders.ts:1), `SupportedFramework` (code/core/src/types/modules/frameworks.ts:2), `SupportedLanguage` (code/core/src/components/components/syntaxhighlighter/syntaxhighlighter-types.ts:31), `SupportedRenderer` (code/core/src/types/modules/renderers.ts:1), `SvelteViteWithSvelteKitError` (code/core/src/server-errors.ts:1000), `SyncPayload` (code/core/src/instrumenter/types.ts:66), `SyntaxHighlighter` (code/core/src/components/components/syntaxhighlighter/lazy-syntaxhighlighter.tsx:52), `SyntaxHighlighterFormatTypes` (code/core/src/components/components/syntaxhighlighter/syntaxhighlighter-types.ts:24), `SyntaxHighlighterProps` (code/core/src/components/components/syntaxhighlighter/syntaxhighlighter-types.ts:47), `SyntaxHighlighterRendererProps` (code/core/src/components/components/syntaxhighlighter/syntaxhighlighter-types.ts:5), `TELEMETRY_ERROR` (code/core/src/core-events/index.ts:163), `TOGGLE_WHATS_NEW_NOTIFICATIONS` (code/core/src/core-events/index.ts:162), `TT` (code/core/src/components/components/typography/elements/TT.tsx:5), `TabList` (code/core/src/components/components/Tabs/TabList.tsx:150), `TabListProps` (code/core/src/components/components/Tabs/TabList.tsx:146), `TabPanel` (code/core/src/components/components/Tabs/TabPanel.tsx:34), `TabPanelProps` (code/core/src/components/components/Tabs/TabPanel.tsx:12), `TabProps` (code/core/src/components/components/Tabs/TabsView.tsx:14), `Table` (code/core/src/components/components/typography/elements/Table.tsx:5), `TabsView` (code/core/src/components/components/Tabs/TabsView.tsx:105), `TabsViewProps` (code/core/src/components/components/Tabs/TabsView.tsx:63), `TagAttribute` (code/core/src/docs-tools/snippetLayout.ts:15), `TagOptions` (code/core/src/types/modules/core-common.ts:466), `TagPosition` (code/core/src/docs-tools/snippetLayout.ts:27), `TagsOptions` (code/core/src/types/modules/core-common.ts:483), `Task` (code/addons/vitest/src/vitest-plugin/setup-file.ts:22), `TaskLogInstance` (code/core/src/node-logger/prompts/prompt-provider-base.ts:61), `TeardownRenderToCanvas` (code/core/src/types/modules/story.ts:37), `TelemetryData` (code/core/src/telemetry/types.ts:158), `TelemetryEvent` (code/core/src/telemetry/types.ts:164), `TemplateHole` (code/core/src/docs-tools/snippetTemplate.ts:43), `TemplateParts` (code/core/src/csf-tools/story-shape/utils.ts:21), `TestBuildConfig` (code/core/src/types/modules/core-common.ts:460), `TestBuildFlags` (code/core/src/types/modules/core-common.ts:438), `TestFunction` (code/core/src/csf/story.ts:299), `TestProviderId` (code/core/src/shared/test-provider-store/index.ts:16), `TestProviderState` (code/core/src/shared/test-provider-store/index.ts:11), `TestProviderStateByProviderId` (code/core/src/shared/test-provider-store/index.ts:17), `TestProviderStoreById` (code/core/src/shared/test-provider-store/index.ts:199), `TestTypes` (code/core/src/test/preview.ts:156), `ToggleButton` (code/core/src/components/components/ToggleButton/ToggleButton.tsx:16), `ToolAvailability` (code/core/src/cli/skills/availability.ts:8), `Toolbar` (code/core/src/components/components/Toolbar/Toolbar.tsx:37), `Tools` (code/core/src/cli/tools/sdk/types.ts:158), `ToolsAttachGateReason` (code/core/src/cli/tools/sdk/errors.ts:134), `ToolsCallOptions` (code/core/src/cli/tools/sdk/types.ts:99), `ToolsClientInfo` (code/core/src/cli/tools/sdk/types.ts:19), `ToolsDescribeOptions` (code/core/src/cli/tools/sdk/types.ts:94), `ToolsHostKind` (code/core/src/cli/tools/sdk/types.ts:16), `ToolsMode` (code/core/src/cli/tools/sdk/types.ts:14), `ToolsRuntime` (code/core/src/cli/tools/sdk/local-runtime.ts:30), `ToolsRuntimeError` (code/core/src/cli/tools/sdk/errors.ts:99), `ToolsRuntimeErrorReason` (code/core/src/cli/tools/sdk/errors.ts:83), `ToolsSiblingInstance` (code/core/src/cli/tools/sdk/types.ts:41), `ToolsStorybookInfo` (code/core/src/cli/tools/sdk/types.ts:50), `ToolsetCatalog` (code/core/src/cli/tools/sdk/types.ts:89), `ToolsetCatalogEntry` (code/core/src/cli/tools/sdk/types.ts:82), `ToolsetCatalogMethod` (code/core/src/cli/tools/sdk/types.ts:69), `ToolsetCtx` (code/core/src/shared/open-service/toolset-definition.ts:18), `ToolsetDefinition` (code/core/src/shared/open-service/toolset-definition.ts:149), `ToolsetGetService` (code/core/src/shared/open-service/toolset-definition.ts:14), `ToolsetJsonSchema` (code/core/src/cli/tools/sdk/json-schema.ts:6), `ToolsetMethod` (code/core/src/shared/open-service/toolset-definition.ts:104), `ToolsetMethodDescription` (code/core/src/shared/open-service/toolset-definition.ts:44), `ToolsetMethodId` (code/core/src/shared/open-service/toolset-names.ts:5), `ToolsetMethodReport` (code/core/src/shared/open-service/toolset-definition.ts:249), `ToolsetObjectOutputSchema` (code/core/src/shared/open-service/toolset-definition.ts:85), `ToolsetOutcome` (code/core/src/shared/open-service/toolset-definition.ts:62), `ToolsetTelemetryReport` (code/core/src/shared/open-service/toolset-definition.ts:34), `ToolsetTransport` (code/core/src/shared/open-service/toolset-definition.ts:8), `Tooltip` (code/core/src/components/components/tooltip/Tooltip.tsx:7), `TooltipNote` (code/core/src/components/components/tooltip/TooltipNote.tsx:42), `TooltipNoteProps` (code/core/src/components/components/tooltip/TooltipNote.tsx:33), `TooltipProps` (code/core/src/components/components/tooltip/Tooltip.tsx:5), `TooltipProvider` (code/core/src/components/components/tooltip/TooltipProvider.tsx:180), `TooltipProviderProps` (code/core/src/components/components/tooltip/TooltipProvider.tsx:11), `TsconfigParserModule` (code/core/src/component-meta/parse-tsconfig.ts:9), `TypeScriptDocgenApi` (code/core/src/common/utils/typescript-for-docgen.ts:38), `TypeScriptMissingForDocgenError` (code/core/src/server-errors.ts:451), `TypeScriptPackageForDocgen` (code/core/src/common/utils/typescript-for-docgen.ts:124), `TypeScriptSpecifierForDocgen` (code/core/src/common/utils/typescript-for-docgen.ts:77), `TypeScriptWithoutCompilerApiError` (code/core/src/server-errors.ts:474), `TypeSystem` (code/core/src/docs-tools/argTypes/docgen/types.ts:51), `TypedMetaArgKeys` (code/core/src/csf/csf-factories.ts:167), `TypescriptOptions` (code/core/src/types/modules/core-common.ts:370), `UL` (code/core/src/components/components/typography/elements/UL.tsx:15), `UNHANDLED_ERRORS_WHILE_PLAYING` (code/core/src/core-events/index.ts:124), `UPDATE_GLOBALS` (code/core/src/core-events/index.ts:156), `UPDATE_QUERY_PARAMS` (code/core/src/core-events/index.ts:157), `UPDATE_STORY_ARGS` (code/core/src/core-events/index.ts:158), `UncaughtManagerError` (code/core/src/manager-errors.ts:35), `UniversalStore` (code/core/src/shared/universal-store/index.ts:82), `UnknownArgTypesError` (code/core/src/preview-errors.ts:378), `UnprintableArgError` (code/core/src/docs-tools/snippetTemplate.ts:81), `UnsupportedViewportDimensionError` (code/core/src/preview-errors.ts:409), `UpgradeStorybookConfigDirNotFoundError` (code/core/src/server-errors.ts:1288), `UpgradeStorybookToLowerVersionError` (code/core/src/server-errors.ts:1252), `UpgradeStorybookUnknownCurrentVersionError` (code/core/src/server-errors.ts:1273), `UseCopyButtonOptions` (code/core/src/shared/useCopyButton.ts:13), `UseCopyButtonResult` (code/core/src/shared/useCopyButton.ts:30), `UseStatusStore` (code/core/src/shared/status-store/index.ts:136), `UseTestProviderStore` (code/core/src/shared/test-provider-store/index.ts:330), `V3CompatIndexEntry` (code/core/src/types/modules/indexer.ts:174), `VersionCheck` (code/core/src/types/modules/core-common.ts:190), `ViewMode` (code/core/src/csf/story.ts:249), `ViteModuleGraphSubscriptionError` (code/core/src/server-errors.ts:1331), `WebRenderer` (code/core/src/types/modules/story.ts:28), `WebpackCompilationError` (code/core/src/server-errors.ts:800), `WebpackInvocationError` (code/core/src/server-errors.ts:781), `WebpackMissingPreviewTemplateError` (code/core/src/server-errors.ts:832), `WebpackMissingStatsError` (code/core/src/server-errors.ts:764), `WebsocketTransport` (code/core/src/channels/websocket/index.ts:38), `WhatsNewCache` (code/core/src/core-events/data/whats-new.ts:1), `WhatsNewData` (code/core/src/core-events/data/whats-new.ts:6), `WithRenderArgs` (code/core/src/csf/csf-factories.ts:176), `WorkerGatedStoryDocsProviderOptions` (code/core/src/shared/open-service/services/story-docs/provider.ts:15), `WrittenTag` (code/core/src/docs-tools/snippetLayout.ts:84), `YarnNodeLinker` (code/core/src/telemetry/types.ts:139), `YarnPnpNotSupportedError` (code/core/src/server-errors.ts:1301), `Zoom` (code/core/src/components/components/Zoom/Zoom.tsx:4), `__STORYBOOK_GLOBAL_THIS_ACCESSOR__` (code/core/src/mocking-utils/automock.ts:13), `_clearGlobalSettings` (code/core/src/cli/globalSettings.ts:98), `adaptCoreComponent` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/adapt-core-manifest.ts:47), `adaptCoreDoc` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/adapt-core-manifest.ts:42), `adaptCoreStories` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/adapt-core-manifest.ts:31), `addExtensionsToRelativeImports` (code/core/src/bin/loader.ts:113), `addReactDocgenFallback` (code/core/src/common/utils/typescript-7-react-docgen-fallback.ts:10), `addToDevDependenciesIfNotPresent` (code/core/src/cli/helpers.ts:51), `addToGlobalContext` (code/core/src/telemetry/telemetry.ts:20), `adjustTemplate` (code/core/src/cli/helpers.ts:177), `analyzeMdx` (code/core/src/core-server/utils/analyze-mdx.ts:292), `analyzeTestResults` (code/core/src/shared/utils/analyze-test-results.ts:124), `anyKey` (code/core/src/csf-tools/CsfObjectPath.ts:42), `appendStatement` (code/core/src/csf-tools/estree/editor.ts:1559), `appendToList` (code/core/src/csf-tools/estree/editor.ts:1187), `applyDecorators` (code/renderers/react/src/docs/applyDecorators.ts:7), `argChanges` (code/core/src/docs-tools/snippetTemplate.ts:120), `argTypesEnhancers` (code/renderers/react/src/entry-preview-argtypes.ts:14), `argumentList` (code/core/src/csf-tools/estree/editor.ts:770), `arrayList` (code/core/src/csf-tools/estree/editor.ts:750), `attachGateReasonFromError` (code/core/src/cli/tools/sdk/errors.ts:139), `authoredSource` (code/core/src/csf-tools/story-shape/authored-source.ts:22), `beforeAll` (code/renderers/react/src/entry-preview.tsx:52), `buildArgsParam` (code/core/src/router/utils.ts:189), `buildDevStandalone` (code/core/src/core-server/build-dev.ts:75), `buildImportStatements` (code/core/src/csf-tools/story-shape/import-statements.ts:236), `buildIndex` (code/core/src/core-server/build-index.ts:12), `buildIndexStandalone` (code/core/src/core-server/build-index.ts:42), `buildServerInstructions` (code/core/src/cli/skills/content/build-workflow-instructions.ts:106), `buildStaticStandalone` (code/core/src/core-server/build-static.ts:40), `builderPackages` (code/core/src/common/utils/framework.ts:232), `builderRegistry` (code/core/src/common/utils/framework.ts:58), `cache` (code/core/src/common/utils/cache.ts:4), `canInstallLatestVitest` (code/core/src/cli/AddonVitestService.ts:41), `canUpdateVitestConfigFile` (code/core/src/cli/vitest-config.ts:150), `checkAddonOrder` (code/core/src/common/utils/check-addon-order.ts:39), `checkBuilderDocgenPackages` (code/core/src/common/utils/typescript-for-docgen.ts:347), `checkRef` (code/core/src/common/utils/get-storybook-refs.ts:51), `checkRefs` (code/core/src/common/utils/get-storybook-refs.ts:125), `cleanPaths` (code/core/src/telemetry/sanitize.ts:28), `clearChannel` (code/core/src/channels/channel-slot.ts:60), `clearDirectoryCache` (code/core/src/bin/loader.ts:39), `clearToolsetRegistry` (code/core/src/shared/open-service/toolset-registry.ts:124), `cliStoriesTargetPath` (code/core/src/cli/helpers.ts:107), `codeCommon` (code/core/src/components/components/typography/lib/common.tsx:22), `collectImportBindings` (code/core/src/csf-tools/story-shape/imports.ts:20), `colors` (code/core/src/node-logger/index.ts:45), `combineTags` (code/core/src/csf/csf-utils.ts:98), `commonGlobOptions` (code/core/src/common/utils/common-glob-options.ts:4), `compilerPackages` (code/core/src/common/utils/get-storybook-info.ts:28), `componentPathFromStory` (code/core/src/common/utils/component-path-from-story.ts:14), `componentTransform` (code/core/src/csf-tools/vitest-plugin/component-transformer.ts:214), `components` (code/core/src/components/index.ts:125), `computeStorybookMetadata` (code/core/src/telemetry/storybook-metadata.ts:113), `configureEslintPlugin` (code/core/src/cli/eslintPlugin.ts:389), `configureFlatConfig` (code/core/src/cli/eslintPlugin.ts:244), `controlOrMetaKey` (code/core/src/manager-api/lib/shortcut.ts:7), `controlOrMetaSymbol` (code/core/src/manager-api/lib/shortcut.ts:6), `convertToFilePath` (code/addons/vitest/src/vitest-plugin/test-utils.ts:23), `convertToReactAriaPlacement` (code/core/src/components/components/shared/overlayHelpers.tsx:27), `copyTemplate` (code/core/src/cli/helpers.ts:67), `copyTemplateFiles` (code/core/src/cli/helpers.ts:114), `core` (code/frameworks/react-vite/src/preset.ts:10), `createBrowserChannel` (code/core/src/channels/index.ts:38), `createComponentNodeResolver` (code/core/src/common/utils/resolve-meta-component.ts:113), `createCompositionDocsSources` (code/core/src/shared/open-service/toolsets/docs/multi-source.ts:53), `createCopyToClipboardFunction` (code/core/src/components/components/syntaxhighlighter/clipboard.ts:24), `createDocgenProvider` (code/renderers/react/src/docgen/docgen-worker.ts:36), `createDocsModuleResolver` (code/core/src/common/utils/declaration-docs.ts:28), `createDocsToolset` (code/core/src/shared/open-service/toolsets/docs/definition.ts:423), `createFileSystemCache` (code/core/src/common/utils/file-cache.ts:160), `createFirstSeenRecord` (code/core/src/common/utils/project-record/project-record.ts:230), `createHoleMarks` (code/core/src/docs-tools/snippetTemplate.ts:301), `createHyperlink` (code/core/src/node-logger/wrap-utils.ts:151), `createLazyDocgenMiddleware` (code/core/src/common/utils/lazy-docgen-middleware.ts:99), `createLocalDocsAccess` (code/core/src/shared/open-service/toolsets/docs/access-local.ts:28), `createLogStream` (code/core/src/common/utils/cli.ts:114), `createManifestDocsAccess` (code/core/src/shared/open-service/toolsets/docs/access-manifest.ts:76), `createMetaComponentResolver` (code/core/src/common/utils/resolve-meta-component.ts:239), `createModuleResolver` (code/core/src/common/utils/module-resolver.ts:33), `createProviderDocsAccess` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:442), `createServiceDocsAccess` (code/core/src/shared/open-service/toolsets/docs/access-service.ts:79), `createStoriesToolset` (code/core/src/shared/open-service/toolsets/stories/definition.ts:298), `createStoryArgsResolver` (code/core/src/csf-tools/story-shape/resolve-story-args.ts:44), `createStoryReferenceResolver` (code/core/src/csf-tools/story-shape/reference-context.ts:35), `createSummaryValue` (code/core/src/docs-tools/argTypes/utils.ts:14), `createTools` (code/core/src/cli/tools/sdk/create-tools.ts:99), `createWorkerGatedStoryDocsProvider` (code/core/src/shared/open-service/services/story-docs/provider.ts:34), `csfFactoryReceiver` (code/core/src/csf-tools/estree/nodes.ts:142), `declaratorList` (code/core/src/csf-tools/estree/editor.ts:781), `deepDiff` (code/core/src/router/utils.ts:47), `deepMerge` (code/core/src/common/utils/deep-merge.ts:8), `defaultResolveConditionNames` (code/core/src/common/utils/module-resolver.ts:31), `definePreviewAddon` (code/core/src/csf/csf-factories.ts:95), `defineService` (code/core/src/shared/open-service/service-definition.ts:94), `defineToolset` (code/core/src/shared/open-service/toolset-definition.ts:216), `deprecate` (code/core/src/client-logger/index.ts:69), `describeService` (code/core/src/shared/open-service/service-registry.ts:396), `describeUnknownStoryIds` (code/core/src/server-errors.ts:583), `detachedTextOf` (code/core/src/csf-tools/estree/editor.ts:934), `detectAgent` (code/core/src/telemetry/detect-agent.ts:14), `detectBlockedNetwork` (code/core/src/common/utils/blocked-network.ts:16), `detectIncompatiblePackageVersions` (code/core/src/cli/detectLanguage.ts:44), `detectLanguage` (code/core/src/cli/detectLanguage.ts:14), `detectRunEnvironment` (code/core/src/telemetry/run-environment.ts:18), `disposeOxcParsePool` (code/core/src/oxc-parser/worker-pool.ts:260), `doTelemetry` (code/core/src/core-server/utils/doTelemetry.ts:12), `docs` (code/addons/docs/src/preset.ts:256), `doesVariableOrFunctionDeclarationExist` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:19), `editJsonText` (code/core/src/cli/angular/helpers.ts:70), `emptyManifests` (code/core/src/shared/open-service/toolsets/docs/access.ts:69), `enhanceArgTypes` (code/core/src/docs-tools/argTypes/enhanceArgTypes.ts:5), `enrichCsf` (code/core/src/csf-tools/enrichCsf.ts:99), `enrichCsfMeta` (code/core/src/csf-tools/enrichCsf.ts:78), `enrichCsfStory` (code/core/src/csf-tools/enrichCsf.ts:19), `ensureChannel` (code/core/src/channels/channel-slot.ts:75), `ensureNamedImport` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:178), `esmWalker` (code/core/src/mocking-utils/esmWalker.ts:71), `estimateTokens` (code/core/src/shared/open-service/toolsets/estimate-tokens.ts:37), `eventMatchesShortcut` (code/core/src/manager-api/lib/shortcut.ts:124), `eventToShortcut` (code/core/src/manager-api/lib/shortcut.ts:21), `executeCommand` (code/core/src/common/utils/command.ts:77), `executeCommandSync` (code/core/src/common/utils/command.ts:95), `executeNodeCommand` (code/core/src/common/utils/command.ts:112), `experimental_MockUniversalStore` (code/core/src/shared/universal-store/mock.ts:40), `experimental_defineService` (code/core/src/shared/open-service/service-definition.ts:94), `experimental_docgenProvider` (code/renderers/react/src/docgen/preset.ts:20), `experimental_enrichCsf` (code/renderers/react/src/preset.ts:39), `experimental_getChangeDetectionReadiness` (code/core/src/core-server/change-detection/readiness.ts:39), `experimental_getStatusStore` (code/core/src/core-server/stores/status.ts:27), `experimental_getTestProviderStore` (code/core/src/core-server/stores/test-provider.ts:27), `experimental_loadStorybook` (code/core/src/core-server/load.ts:26), `experimental_manifests` (code/addons/docs/src/manifest.ts:184), `experimental_registerService` (code/core/src/shared/open-service/server.ts:45), `experimental_requestResponse` (code/core/src/manager-api/lib/request-response.ts:13), `experimental_resetChangeDetectionReadiness` (code/core/src/core-server/change-detection/readiness.ts:65), `experimental_resetServicesPresetOnce` (code/core/src/core-server/utils/apply-services-preset-once.ts:19), `experimental_serverChannel` (code/addons/vitest/src/preset.ts:85), `experimental_setChangeDetectionHost` (code/core/src/core-server/change-detection/readiness.ts:34), `experimental_storyDocsProvider` (code/renderers/react/src/docgen/story-docs-preset.ts:20), `experimental_useStatusStore` (code/core/src/manager-api/stores/status.ts:15), `experimental_useTestProviderStore` (code/core/src/manager-api/stores/test-provider.ts:17), `extractComponentDescription` (code/core/src/csf-tools/jsdoc.ts:243), `extractComponentProps` (code/core/src/docs-tools/argTypes/docgen/extractDocgenProps.ts:70), `extractComponentSectionArray` (code/core/src/docs-tools/argTypes/docgen/extractDocgenProps.ts:35), `extractComponentSectionObject` (code/core/src/docs-tools/argTypes/docgen/extractDocgenProps.ts:54), `extractDeclarationJSDocInfo` (code/core/src/csf-tools/jsdoc.ts:218), `extractDeclaredSubcomponents` (code/core/src/common/utils/subcomponents.ts:17), `extractDescription` (code/core/src/csf-tools/enrichCsf.ts:133), `extractDocsSummary` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/extract-docs-summary.ts:17), `extractEslintInfo` (code/core/src/cli/eslintPlugin.ts:338), `extractFrameworkPackageName` (code/core/src/common/utils/get-framework-name.ts:36), `extractJSDocInfo` (code/core/src/csf-tools/jsdoc.ts:41), `extractMockCalls` (code/core/src/mocking-utils/extract.ts:115), `extractPackageManagerErrorCode` (code/core/src/common/js-package-manager/util.ts:382), `extractRenderer` (code/core/src/common/utils/get-renderer-name.ts:37), `extractSource` (code/core/src/csf-tools/enrichCsf.ts:108), `extractStoryJSDocInfo` (code/core/src/csf-tools/story-shape/jsdoc.ts:23), `extractSubcomponents` (code/core/src/common/utils/subcomponents.ts:26), `features` (code/core/src/core-server/presets/common-override-preset.ts:5), `fetchManifests` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:146), `fillTemplate` (code/core/src/docs-tools/snippetTemplate.ts:150), `filterPresetsConfig` (code/core/src/common/presets.ts:37), `filterSourceFilePaths` (code/core/src/component-meta/ProjectFileTracker.ts:9), `findConfigFile` (code/core/src/common/utils/get-storybook-info.ts:60), `findEslintFile` (code/core/src/cli/eslintPlugin.ts:33), `findExportDefault` (code/core/src/cli/vitest-config.ts:141), `findFilesUp` (code/core/src/common/utils/paths.ts:64), `findInstallationsInDependencyTree` (code/core/src/common/js-package-manager/util.ts:73), `findPackageManagerForInstallHint` (code/core/src/common/utils/builder-docgen-packages.ts:95), `findStoryIds` (code/core/src/shared/open-service/toolsets/stories/find-story-ids.ts:139), `findStorybookPackageRoot` (code/core/src/common/utils/find-storybook-package-root.ts:16), `findTsconfigPath` (code/core/src/common/utils/tsconfig.ts:43), `findTsconfigPathForFile` (code/core/src/common/utils/tsconfig.ts:64), `findTsconfigPathForPath` (code/core/src/common/utils/tsconfig.ts:85), `fitsOnLine` (code/core/src/docs-tools/snippetLayout.ts:8), `followBinding` (code/core/src/common/utils/follow-export.ts:133), `followExport` (code/core/src/common/utils/follow-export.ts:34), `formatBlockedNetwork` (code/core/src/common/utils/blocked-network.ts:41), `formatComponentManifest` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/markdown.ts:364), `formatConfig` (code/core/src/csf-tools/ConfigFile.ts:1136), `formatCsf` (code/core/src/csf-tools/CsfFile.ts:1449), `formatDocsManifest` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/markdown.ts:479), `formatExecaCommand` (code/core/src/server-errors.ts:1440), `formatExecaFailureDetails` (code/core/src/server-errors.ts:1444), `formatExistingFile` (code/core/src/common/utils/formatter.ts:111), `formatFileContent` (code/core/src/common/utils/formatter.ts:67), `formatManifestsToLists` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/markdown.ts:493), `formatMinVersion` (code/core/src/common/node-version.ts:23), `formatMultiInstanceNotice` (code/core/src/cli/tools/sdk/attach-messages.ts:99), `formatRecordDate` (code/core/src/common/utils/project-record/project-record.ts:154), `formatRequiresOwnMcpNotice` (code/core/src/shared/open-service/toolsets/docs/sources.ts:50), `formatStoryDocumentation` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/markdown.ts:597), `formatTemplate` (code/core/src/docs-tools/snippetTemplate.ts:254), `framework` (code/core/src/core-server/presets/common-override-preset.ts:8), `frameworkPackages` (code/core/src/common/utils/framework.ts:222), `frameworkRegistry` (code/core/src/common/utils/framework.ts:70), `frameworkToBuilder` (code/core/src/common/utils/framework.ts:218), `frameworkToRenderer` (code/core/src/common/utils/framework.ts:205), `generateUid` (code/core/src/csf-tools/estree/scope.ts:885), `getAbsolutePathCall` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:53), `getAbsolutePathWrapperDeclaration` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:136), `getAbsolutePathWrapperName` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:34), `getAddDevDependenciesCommand` (code/core/src/common/utils/builder-docgen-packages.ts:139), `getAddonNames` (code/core/src/common/utils/get-addon-names.ts:39), `getAgeInMinutes` (code/core/src/common/js-package-manager/util.ts:238), `getArbitraryModuleIdentifier` (code/core/src/mocking-utils/esmWalker.ts:341), `getAutoRefs` (code/core/src/common/utils/get-storybook-refs.ts:11), `getAutomockCode` (code/core/src/mocking-utils/automock.ts:16), `getBabelPresetEnvMajor` (code/core/src/common/utils/babel.ts:23), `getBuilderOptions` (code/core/src/common/utils/get-builder-options.ts:7), `getBuilders` (code/core/src/core-server/utils/get-builders.ts:27), `getBundledVersion` (code/core/src/common/js-package-manager/PackageJson.ts:16), `getChannel` (code/core/src/channels/channel-slot.ts:26), `getComponentCandidates` (code/core/src/core-server/utils/ghost-stories/get-candidates.ts:103), `getComponentIdFromEntry` (code/core/src/common/utils/component-id.ts:11), `getConfigInfo` (code/core/src/common/utils/get-storybook-info.ts:66), `getConfigObjectFromMergeArg` (code/core/src/cli/vitest-config.ts:69), `getCoreAnnotations` (code/core/src/csf/core-annotations.ts:71), `getDirectoryFromWorkingDir` (code/core/src/common/utils/normalize-stories.ts:25), `getDocgenDescription` (code/core/src/docs-tools/argTypes/docgen/utils/docgenInfo.ts:18), `getDocgenSection` (code/core/src/docs-tools/argTypes/docgen/utils/docgenInfo.ts:14), `getDocgenTypeScriptOptions` (code/core/src/common/utils/typescript-for-docgen.ts:86), `getEffectiveMergeConfigCall` (code/core/src/cli/vitest-config.ts:87), `getEffectiveToolAvailability` (code/core/src/cli/skills/availability.ts:38), `getEnvConfig` (code/core/src/common/utils/cli.ts:69), `getErrorHash` (code/core/src/telemetry/sanitize.ts:123), `getErrorLevel` (code/core/src/core-server/withTelemetry.ts:51), `getErrorLogs` (code/core/src/common/js-package-manager/util.ts:332), `getFieldsForGetAbsolutePathWrapper` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:110), `getFrameworkAndBuilder` (code/addons/vitest/src/postinstall.ts:77), `getFrameworkName` (code/core/src/common/utils/get-framework-name.ts:11), `getFrameworkPackageName` (code/core/src/common/utils/get-framework-name.ts:46), `getInstallErrorTail` (code/core/src/common/js-package-manager/util.ts:371), `getInterpretedFile` (code/core/src/common/utils/interpret-files.ts:16), `getIsExternal` (code/core/src/mocking-utils/resolve.ts:38), `getLastEvents` (code/core/src/telemetry/event-cache.ts:41), `getLatestStableVersionAdheringToMinimumAgeGate` (code/core/src/common/js-package-manager/util.ts:242), `getManifestStatus` (code/core/src/cli/skills/manifest-status.ts:27), `getMatch` (code/core/src/router/utils.ts:236), `getMockerRuntime` (code/core/src/mocking-utils/runtime.ts:8), `getMswInitCommand` (code/core/src/common/js-package-manager/util.ts:307), `getPackageDetails` (code/core/src/common/js-package-manager/JsPackageManager.ts:78), `getPkgPrNewPackageSpecifier` (code/core/src/common/utils/get-pkg-pr-new-package-specifier.ts:27), `getPrecedingUpgrade` (code/core/src/telemetry/event-cache.ts:68), `getPresets` (code/core/src/common/presets.ts:347), `getPrettier` (code/core/src/common/utils/formatter.ts:29), `getPrettyPackageManagerName` (code/core/src/common/js-package-manager/JsPackageManager.ts:63), `getPrintHole` (code/core/src/docs-tools/snippetTemplate.ts:77), `getProcessAncestry` (code/core/src/common/utils/process-ancestry.ts:87), `getProjectRoot` (code/core/src/common/utils/paths.ts:11), `getReactBuilderDocgenPackages` (code/renderers/react/src/builder-docgen.ts:37), `getRealPath` (code/core/src/mocking-utils/resolve.ts:104), `getRefsFromConfig` (code/core/src/core-server/utils/get-refs-from-config.ts:19), `getRegisteredToolsets` (code/core/src/shared/open-service/toolset-registry.ts:119), `getRemotePackageRunnerArgs` (code/core/src/common/js-package-manager/util.ts:277), `getRendererDir` (code/core/src/cli/dirs.ts:69), `getRendererName` (code/core/src/common/utils/get-renderer-name.ts:11), `getResolvedPackageVersion` (code/core/src/common/utils/builder-docgen-packages.ts:31), `getServerChannel` (code/core/src/core-server/utils/get-server-channel.ts:180), `getServerPort` (code/core/src/core-server/utils/server-address.ts:117), `getService` (code/core/src/shared/open-service/server.ts:34), `getServiceSubcomponentArgTypes` (code/core/src/docs-tools/argTypes/docgenServiceArgTypes.ts:59), `getSessionId` (code/core/src/telemetry/session-id.ts:19), `getSkillCommand` (code/core/src/shared/open-service/toolset-names.ts:87), `getSourceMcpEndpoint` (code/core/src/shared/open-service/toolsets/docs/sources.ts:40), `getSourceSnippetRuntime` (code/core/src/docs-tools/storyDocsCodePanel.ts:23), `getStoriesPathsFromConfig` (code/core/src/core-server/utils/get-stories-paths-from-config.ts:19), `getStoryChildren` (code/core/src/csf/csf-factories.ts:379), `getStoryHref` (code/core/src/components/components/utils/getStoryHref.ts:15), `getStoryImportPathFromEntry` (code/core/src/common/utils/select-component-entry.ts:40), `getStoryTitle` (code/core/src/common/utils/get-story-id.ts:50), `getStorybookConfiguration` (code/core/src/common/utils/get-storybook-configuration.ts:7), `getStorybookData` (code/core/src/cli/getStorybookData.ts:23), `getStorybookInfo` (code/core/src/common/utils/get-storybook-info.ts:94), `getStorybookMetadata` (code/core/src/telemetry/storybook-metadata.ts:364), `getStorybookRerunCommand` (code/core/src/common/js-package-manager/util.ts:311), `getStorybookRerunInstruction` (code/core/src/common/js-package-manager/util.ts:326), `getTargetConfigObject` (code/core/src/cli/vitest-config.ts:109), `getTemplateConfigDir` (code/addons/vitest/src/postinstall.ts:60), `getTemplatePackageName` (code/core/src/cli/dirs.ts:59), `getToolAvailability` (code/core/src/cli/skills/availability.ts:80), `getToolName` (code/core/src/shared/open-service/toolset-names.ts:65), `getToolset` (code/core/src/shared/open-service/toolset-registry.ts:106), `getTsconfigPathsBaseDir` (code/core/src/common/utils/tsconfig.ts:94), `getTypeScriptDocgenApi` (code/core/src/common/utils/typescript-for-docgen.ts:61), `getTypeScriptForDocgenError` (code/core/src/common/utils/typescript-for-docgen.ts:166), `getTypeScriptUpgradeForDocgen` (code/core/src/common/utils/typescript-for-docgen.ts:56), `getUncheckedRefs` (code/core/src/common/utils/get-storybook-refs.ts:94), `getVersionSafe` (code/core/src/cli/helpers.ts:91), `getVitestStorybookRunCommand` (code/core/src/common/js-package-manager/util.ts:299), `getWorkingDir` (code/core/src/cli/getStorybookData.ts:14), `globToRegexp` (code/core/src/common/utils/glob-to-regexp.ts:3), `globalPackages` (code/core/src/manager/globals/globals.ts:28), `globalSettings` (code/core/src/cli/globalSettings.ts:66), `globalsNameReferenceMap` (code/core/src/manager/globals/globals.ts:2), `groupBy` (code/core/src/common/utils/utils.ts:2), `hasAddonVitest` (code/core/src/cli/skills/addon-vitest.ts:30), `hasCoreAnnotations` (code/core/src/csf/core-annotations.ts:63), `hasDocgen` (code/core/src/docs-tools/argTypes/docgen/utils/docgenInfo.ts:4), `hasStorybookDependencies` (code/core/src/cli/helpers.ts:189), `hasStorybookMinimumAgeExclusionNames` (code/core/src/common/js-package-manager/util.ts:41), `hasStorybookMinimumAgeExclusions` (code/core/src/common/js-package-manager/util.ts:32), `hasStorybookSkills` (code/core/src/cli/installSkills.ts:100), `importMetaResolve` (code/core/src/shared/utils/module.ts:18), `importModule` (code/core/src/shared/utils/module.ts:100), `importedName` (code/core/src/csf-tools/story-shape/imports.ts:16), `includeConditionalArg` (code/core/src/csf/includeConditionalArg.ts:31), `initTransport` (code/addons/vitest/src/vitest-plugin/setup-file.ts:28), `insertAfterImports` (code/core/src/csf-tools/estree/editor.ts:1445), `installNoopChannel` (code/core/src/channels/channel-slot.ts:65), `installSkills` (code/core/src/cli/installSkills.ts:113), `instrument` (code/core/src/instrumenter/instrumenter.ts:752), `interleaveSeparators` (code/core/src/components/components/Bar/Separator.tsx:29), `internal_UniversalStore` (code/core/src/shared/universal-store/index.ts:82), `internal_checklistStore` (code/core/src/manager-api/stores/checklist.ts:14), `internal_fullStatusStore` (code/core/src/core-server/stores/status.ts:37), `internal_fullTestProviderStore` (code/core/src/core-server/stores/test-provider.ts:30), `internal_getArgTypesData` (code/renderers/react/src/preset.ts:140), `internal_universalChecklistStore` (code/core/src/manager-api/stores/checklist.ts:9), `internal_universalStatusStore` (code/core/src/core-server/stores/status.ts:48), `internal_universalTestProviderStore` (code/core/src/core-server/stores/test-provider.ts:41), `internal_useUniversalStore` (code/core/src/shared/universal-store/use-universal-store-manager.ts:18), `interpolate` (code/core/src/common/utils/interpolate.ts:10), `invalidateProjectRootCache` (code/core/src/common/utils/paths.ts:59), `invariant` (code/core/src/common/utils/utils.ts:18), `invokeToolsetMethod` (code/core/src/shared/open-service/toolset-definition.ts:264), `isAddonA11yEnabled` (code/addons/a11y/src/preset.ts:3), `isAddonVitestEnabled` (code/addons/vitest/src/preset.ts:34), `isAttachGateError` (code/core/src/cli/tools/sdk/errors.ts:125), `isCI` (code/core/src/common/utils/envs.ts:79), `isCanonicalCsf2BindCall` (code/core/src/csf-tools/estree/nodes.ts:110), `isConfigAlreadySetup` (code/addons/vitest/src/postinstall.ts:386), `isCorePackage` (code/core/src/common/utils/cli.ts:141), `isCsfFactoryCall` (code/core/src/csf-tools/estree/nodes.ts:133), `isCsfFactoryPreview` (code/core/src/csf-tools/ConfigFile.ts:1165), `isDefaultValueBlacklisted` (code/core/src/docs-tools/argTypes/docgen/utils/defaultValue.ts:3), `isDocgenProviderEnabled` (code/renderers/react/src/preset.ts:47), `isDocgenServerDisabledInMainConfig` (code/core/src/common/utils/typescript-for-docgen.ts:242), `isDocsShowError` (code/core/src/shared/open-service/toolsets/docs/definition.ts:189), `isDocsShowStoryError` (code/core/src/shared/open-service/toolsets/docs/definition.ts:195), `isEligibleStoryEntry` (code/core/src/common/utils/select-component-entry.ts:28), `isExampleStoryId` (code/core/src/telemetry/index.ts:44), `isExportStory` (code/core/src/csf/export-story.ts:21), `isExternal` (code/core/src/mocking-utils/resolve.ts:92), `isFileInDir` (code/core/src/component-meta/ComponentMetaManager.ts:796), `isFunction` (code/core/src/csf-tools/estree/nodes.ts:40), `isFunctionNode` (code/core/src/mocking-utils/esmWalker.ts:320), `isGetAbsolutePathWrapperNecessary` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:64), `isIdentifier` (code/core/src/csf-tools/estree/nodes.ts:32), `isInDestructuringAssignment` (code/core/src/mocking-utils/esmWalker.ts:333), `isInNodeModules` (code/core/src/shared/utils/paths.ts:13), `isMacLike` (code/core/src/manager-api/lib/platform.ts:3), `isManifestEntry` (code/core/src/common/utils/select-component-entry.ts:32), `isMeta` (code/core/src/csf/csf-factories.ts:206), `isModuleDirectory` (code/core/src/mocking-utils/extract.ts:17), `isModuleGraphSupported` (code/core/src/cli/skills/availability.ts:61), `isModuleMock` (code/core/src/csf-tools/CsfFile.ts:202), `isModuleNotFoundError` (code/core/src/common/utils/builder-docgen-packages.ts:74), `isNodeInPattern` (code/core/src/mocking-utils/esmWalker.ts:66), `isNodeVersionSupported` (code/core/src/common/node-version.ts:53), `isNpmPeerResolutionError` (code/core/src/common/js-package-manager/util.ts:396), `isPackageInstalledInRange` (code/core/src/common/utils/builder-docgen-packages.ts:61), `isPkgPrNewVersionSpecifier` (code/core/src/common/utils/get-pkg-pr-new-package-specifier.ts:24), `isPnpmWorkspaceRoot` (code/core/src/common/utils/builder-docgen-packages.ts:123), `isPreservingSymlinks` (code/core/src/shared/utils/symlinks.ts:2), `isPreview` (code/core/src/csf/csf-factories.ts:101), `isReactBuilderDocgenPackageInstalled` (code/renderers/react/src/builder-docgen.ts:56), `isSatelliteAddon` (code/core/src/common/utils/cli.ts:143), `isSelfContained` (code/core/src/csf-tools/story-shape/resolve-arg-value.ts:83), `isShortcutTaken` (code/core/src/manager-api/lib/shortcut.ts:10), `isSkillId` (code/core/src/cli/skills/content/skills.ts:37), `isSnippetTemplate` (code/core/src/docs-tools/snippetTemplate.ts:236), `isStaticProperty` (code/core/src/mocking-utils/esmWalker.ts:311), `isStaticPropertyKey` (code/core/src/mocking-utils/esmWalker.ts:315), `isStory` (code/core/src/csf/csf-factories.ts:268), `isStoryCreatedByAISetup` (code/core/src/telemetry/ai-setup-utils.ts:8), `isStorybookTarget` (code/core/src/cli/angular/helpers.ts:91), `isStringLiteral` (code/core/src/csf-tools/estree/nodes.ts:12), `isTSWrapper` (code/core/src/csf-tools/estree/nodes.ts:54), `isTelemetryModuleEnabled` (code/core/src/telemetry/index.ts:112), `isTelemetryStateResolved` (code/core/src/telemetry/index.ts:117), `isTooLongForDefaultValueSummary` (code/core/src/docs-tools/argTypes/utils.ts:10), `isTooLongForTypeSummary` (code/core/src/docs-tools/argTypes/utils.ts:6), `isTypeScript71Stable` (code/core/src/common/utils/typescript-7-1-stable.ts:1), `isTypeScriptReadyForDocgen` (code/core/src/common/utils/typescript-for-docgen.ts:259), `isTypeScriptUsableForDocgen` (code/core/src/common/utils/typescript-for-docgen.ts:69), `isTypeSpecifier` (code/core/src/csf-tools/story-shape/imports.ts:11), `isValidDocgenSection` (code/core/src/docs-tools/argTypes/docgen/utils/docgenInfo.ts:10), `isValidHost` (code/core/src/core-server/utils/getHostValidationMiddleware.ts:65), `isValidPreviewPath` (code/core/src/csf/csf-utils.ts:13), `isWithinInitialSession` (code/core/src/telemetry/event-cache.ts:91), `itemText` (code/core/src/csf-tools/estree/editor.ts:979), `jsDocTagsForNode` (code/core/src/csf-tools/story-shape/jsdoc.ts:12), `jsTsSourceExtensions` (code/core/src/shared/constants/extensions.ts:11), `keyToSymbol` (code/core/src/manager-api/lib/shortcut.ts:137), `layOutWrittenTag` (code/core/src/docs-tools/snippetLayout.ts:100), `leadingDocblocks` (code/core/src/csf-tools/enrichCsf.ts:119), `lineIndent` (code/core/src/csf-tools/estree/editor.ts:798), `listServices` (code/core/src/shared/open-service/service-registry.ts:389), `listSources` (code/core/src/shared/open-service/toolsets/docs/multi-source.ts:75), `load` (code/core/src/bin/loader.ts:139), `loadAllPresets` (code/core/src/common/presets.ts:359), `loadConfig` (code/core/src/csf-tools/ConfigFile.ts:1134), `loadCsf` (code/core/src/csf-tools/CsfFile.ts:1427), `loadEnvs` (code/core/src/common/utils/envs.ts:9), `loadMainConfig` (code/core/src/common/utils/load-main-config.ts:14), `loadManagerOrAddonsFile` (code/core/src/common/utils/load-manager-or-addons-file.ts:9), `loadManifests` (code/core/src/core-server/utils/manifests/manifests.ts:150), `loadPreset` (code/core/src/common/presets.ts:187), `loadPreviewOrConfigFile` (code/core/src/common/utils/load-preview-or-config-file.ts:7), `loadTypeScriptCompilerApi` (code/core/src/common/utils/typescript-for-docgen.ts:317), `locationOf` (code/core/src/csf-tools/estree/ast.ts:236), `logConfig` (code/core/src/common/utils/log-config.ts:3), `logTracker` (code/core/src/node-logger/logger/log-tracker.ts:110), `logger` (code/core/src/client-logger/index.ts:17), `mapStaticDir` (code/core/src/core-server/utils/server-statics.ts:198), `markAsComposedWithCoreAnnotations` (code/core/src/csf/core-annotations.ts:51), `mdxManifestRef` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:102), `mdxQueryStaticPath` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:82), `mdxStaticStorePath` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:87), `merge` (code/core/src/manager-api/lib/merge.ts), `mergeServiceArgTypes` (code/core/src/docs-tools/argTypes/docgenServiceArgTypes.ts:26), `metaFrameworks` (code/core/src/telemetry/storybook-metadata.ts:40), `metaObject` (code/core/src/csf-tools/story-shape/utils.ts:134), `modifyErrorMessage` (code/addons/vitest/src/vitest-plugin/setup-file.ts:53), `module.exports` (code/addons/vitest/src/node/coverage-reporter.ts:48), `moduleGraphServiceDef` (code/core/src/shared/open-service/services/module-graph/definition.ts:87), `mount` (code/renderers/react/src/mount.ts:5), `nameSpaceClassNames` (code/core/src/components/components/typography/DocumentFormatting.tsx:1), `noSnippetWarning` (code/core/src/csf-tools/story-shape/resolve-story-args.ts:109), `nodePathsToArray` (code/core/src/common/utils/paths.ts:73), `normalizeAddonName` (code/core/src/common/utils/get-addon-names.ts:11), `normalizeBasePath` (code/core/src/common/utils/base-path.ts:3), `normalizeErrorMessage` (code/core/src/telemetry/sanitize.ts:110), `normalizeExtends` (code/core/src/cli/eslintPlugin.ts:371), `normalizeLineEndings` (code/core/src/csf-tools/estree/ast.ts:134), `normalizeNewlines` (code/core/src/docs-tools/argTypes/utils.ts:21), `normalizeStories` (code/core/src/common/utils/normalize-stories.ts:108), `normalizeStoriesEntry` (code/core/src/common/utils/normalize-stories.ts:38), `normalizeStoryDeclaration` (code/core/src/csf-tools/story-shape/normalize-story.ts:38), `normalizeStoryPath` (code/core/src/common/utils/paths.ts:82), `objectList` (code/core/src/csf-tools/estree/editor.ts:733), `objectProperty` (code/core/src/csf-tools/estree/nodes.ts:97), `observeProject` (code/core/src/core-server/utils/observe-project.ts:112), `onPayloadError` (code/core/src/telemetry/index.ts:145), `once` (code/core/src/client-logger/index.ts:51), `oneLineTextOf` (code/core/src/csf-tools/story-shape/resolve-members.ts:68), `oneWayHash` (code/core/src/telemetry/one-way-hash.ts:4), `optimizeViteDeps` (code/addons/a11y/src/preset.ts:6), `optionOrAltSymbol` (code/core/src/manager-api/lib/shortcut.ts:8), `optionalEnvToBoolean` (code/core/src/common/utils/envs.ts:60), `outerSpan` (code/core/src/csf-tools/estree/ast.ts:372), `parseBarrelInfo` (code/core/src/oxc-parser/index.ts:58), `parseDefaultImports` (code/core/src/oxc-parser/index.ts:147), `parseExpression` (code/core/src/csf-tools/estree/ast.ts:468), `parseJsDoc` (code/core/src/docs-tools/argTypes/jsdocParser.ts:75), `parseJsonText` (code/core/src/cli/angular/helpers.ts:59), `parseKind` (code/core/src/csf/csf-utils.ts:51), `parseList` (code/core/src/common/utils/cli.ts:62), `parseLocalBindings` (code/core/src/oxc-parser/index.ts:103), `parseManifestRef` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:213), `parseModule` (code/core/src/csf-tools/estree/ast.ts:159), `parseModuleWithOxc` (code/core/src/oxc-parser/index.ts:20), `parsePackageData` (code/core/src/common/js-package-manager/util.ts:103), `parsePackageTimeMap` (code/core/src/common/js-package-manager/util.ts:221), `parsePath` (code/core/src/router/utils.ts:18), `parsePositiveIntegerConfigValue` (code/core/src/common/js-package-manager/util.ts:116), `parseReExports` (code/core/src/oxc-parser/index.ts:176), `parseReactComponentMeta` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/parse-react-docgen.ts:226), `parseReactDocgen` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/parse-react-docgen.ts:146), `parseReactDocgenTypescript` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/parse-react-docgen.ts:223), `parseReferenceModule` (code/core/src/csf-tools/story-shape/reference-context.ts:66), `parseReleaseTime` (code/core/src/common/js-package-manager/util.ts:203), `parseToolsetMethodId` (code/core/src/shared/open-service/toolset-names.ts:14), `parseTsconfigCommandLine` (code/core/src/component-meta/parse-tsconfig.ts:49), `parseWithOxc` (code/core/src/oxc-parser/index.ts:40), `parseYarnMinimalAgeGateMinutes` (code/core/src/common/js-package-manager/util.ts:145), `placeableTextOf` (code/core/src/csf-tools/estree/ast.ts:443), `posix` (code/core/src/common/utils/posix.ts:4), `prepareHeadlessUniversalStores` (code/core/src/core-server/utils/get-server-channel.ts:203), `prepareReactBuilderDocgen` (code/renderers/react/src/builder-docgen.ts:70), `prependImportToSnippet` (code/core/src/shared/open-service/services/story-docs/snippet.ts:10), `prependStatement` (code/core/src/csf-tools/estree/editor.ts:1469), `prependToList` (code/core/src/csf-tools/estree/editor.ts:1198), `prependToTemplate` (code/core/src/docs-tools/snippetTemplate.ts:225), `pretty` (code/core/src/client-logger/index.ts:71), `previewAnnotations` (code/renderers/react/src/preset.ts:66), `printConfig` (code/core/src/csf-tools/ConfigFile.ts:1144), `printCsf` (code/core/src/csf-tools/CsfFile.ts:1482), `printCsfPath` (code/core/src/csf-tools/CsfObjectPath.ts:58), `printMembers` (code/core/src/csf-tools/estree/editor.ts:552), `printOpeningTag` (code/core/src/docs-tools/snippetLayout.ts:49), `printString` (code/core/src/csf-tools/estree/editor.ts:529), `printValue` (code/core/src/docs-tools/snippetValues.ts:11), `probeConfigGit` (code/core/src/common/utils/project-record/probe-config-git.ts:45), `prompt` (code/core/src/node-logger/prompts/index.ts:5), `propertyValue` (code/core/src/csf-tools/story-shape/utils.ts:51), `protectUrls` (code/core/src/node-logger/wrap-utils.ts:66), `queryFromLocation` (code/core/src/router/utils.ts:225), `readConfig` (code/core/src/csf-tools/ConfigFile.ts:1149), `readCsf` (code/core/src/csf-tools/CsfFile.ts:1487), `readDeclarationDocs` (code/core/src/common/utils/declaration-docs.ts:100), `readDependencyManifest` (code/core/src/common/utils/read-dependency-manifest.ts:32), `readFileAsJson` (code/core/src/cli/helpers.ts:24), `readKnownVersion` (code/core/src/common/utils/project-record/project-record.ts:202), `readPackageVersions` (code/core/src/common/js-package-manager/util.ts:187), `readProjectRecord` (code/core/src/common/utils/project-record/project-record.ts:158), `readTemplate` (code/core/src/common/utils/readTemplate.ts:3), `readTypeScriptPackageForDocgen` (code/core/src/common/utils/typescript-for-docgen.ts:131), `recommendedTypeScriptDocgenApis` (code/core/src/common/utils/typescript-for-docgen.ts:48), `refreshAgentInstructions` (code/core/src/cli/installSkills.ts:250), `registerIndexJsonRoute` (code/core/src/core-server/utils/index-json.ts:26), `registerPrintHole` (code/core/src/docs-tools/snippetTemplate.ts:73), `registerService` (code/core/src/shared/open-service/server.ts:45), `registerToolset` (code/core/src/shared/open-service/toolset-registry.ts:88), `reindent` (code/core/src/csf-tools/estree/editor.ts:907), `removeAddon` (code/core/src/common/utils/remove.ts:25), `removeAnsiEscapeCodes` (code/core/src/telemetry/sanitize.ts:19), `removeFromList` (code/core/src/csf-tools/estree/editor.ts:1227), `removeStatement` (code/core/src/csf-tools/estree/editor.ts:1674), `removeStatements` (code/core/src/csf-tools/estree/editor.ts:1706), `render` (code/renderers/react/src/render.tsx:7), `renderToCanvas` (code/renderers/react/src/renderToCanvas.tsx:67), `rendererPackages` (code/core/src/common/utils/framework.ts:226), `rendererRegistry` (code/core/src/common/utils/framework.ts:7), `requireChannel` (code/core/src/channels/channel-slot.ts:42), `resetComponents` (code/core/src/components/index.ts:133), `resetMousePositionBeforeTests` (code/addons/vitest/src/vitest-plugin/setup-file.browser.4.ts:18), `resolveAddonName` (code/core/src/common/presets.ts:78), `resolveArgValue` (code/core/src/csf-tools/story-shape/resolve-arg-value.ts:43), `resolveArgsRecord` (code/core/src/csf-tools/story-shape/resolve-members.ts:96), `resolveBindingMembers` (code/core/src/csf-tools/story-shape/resolve-members.ts:146), `resolveChangeDetectionAdapter` (code/core/src/shared/open-service/services/module-graph/server.ts:48), `resolveComponentEntry` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:317), `resolveComponentImport` (code/core/src/csf-tools/story-shape/import-statements.ts:35), `resolveComponentStories` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:394), `resolveDocEntry` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:420), `resolveEffectiveRender` (code/core/src/csf-tools/story-shape/render.ts:80), `resolveExpression` (code/core/src/cli/vitest-config.ts:11), `resolveExternalModule` (code/core/src/mocking-utils/resolve.ts:30), `resolveFileOrUndefined` (code/core/src/common/utils/follow-export.ts:164), `resolveIdentifierInit` (code/core/src/csf-tools/story-shape/utils.ts:104), `resolveImport` (code/core/src/common/utils/interpret-files.ts:31), `resolveMock` (code/core/src/mocking-utils/resolve.ts:54), `resolveObjectMembers` (code/core/src/csf-tools/story-shape/resolve-members.ts:85), `resolveOnboardingInitialPath` (code/core/src/core-server/build-dev.ts:57), `resolvePackageDir` (code/core/src/shared/utils/module.ts:31), `resolvePathInStorybookCache` (code/core/src/common/utils/resolve-path-in-sb-cache.ts:20), `resolveReferencedValue` (code/core/src/csf-tools/story-shape/resolve-members.ts:162), `resolveRenderFunction` (code/core/src/csf-tools/story-shape/render.ts:58), `resolveReturnedObjectExpression` (code/core/src/csf-tools/story-shape/utils.ts:88), `resolveStorybookVersionSpecifier` (code/core/src/common/utils/resolve-storybook-version-specifier.ts:8), `resolveToolsetDescription` (code/core/src/shared/open-service/toolset-definition.ts:237), `resolveWithExtension` (code/core/src/bin/loader.ts:60), `resolveWithExtensions` (code/core/src/mocking-utils/resolve.ts:120), `resolvedReact` (code/addons/docs/src/preset.ts:217), `restoreDefaultChannel` (code/addons/vitest/src/vitest-plugin/setup-file.ts:42), `restoreLineEndings` (code/core/src/csf-tools/estree/ast.ts:140), `returnedExpression` (code/core/src/csf-tools/story-shape/utils.ts:67), `reviewToolset` (code/core/src/shared/open-service/toolsets/review/definition.ts:140), `rewriteSbMockImportCalls` (code/core/src/mocking-utils/extract.ts:72), `runChildHost` (code/core/src/cli/tools/sdk/child-host.ts:14), `runStoryTests` (code/core/src/core-server/utils/ghost-stories/run-story-tests.ts:18), `runStorybookInstallPrecheck` (code/core/src/common/js-package-manager/util.ts:49), `safeResolveModule` (code/core/src/shared/utils/module.ts:162), `sanitize` (code/core/src/csf/csf-utils.ts:19), `sanitizeAddonName` (code/core/src/telemetry/storybook-metadata.ts:58), `sanitizeError` (code/core/src/telemetry/sanitize.ts:68), `scanAndTransformFiles` (code/core/src/common/utils/scan-and-transform-files.ts:13), `seedQueryState` (code/core/src/shared/open-service/query-state.ts:69), `selectComponentEntriesByComponentId` (code/core/src/common/utils/select-component-entry.ts:88), `selectLiveSnippetForStory` (code/core/src/shared/open-service/services/story-docs/live-snippet.ts:85), `selectManifestStoriesByComponentId` (code/core/src/common/utils/select-component-entry.ts:66), `selectReportedManifests` (code/core/src/shared/open-service/toolsets/docs/definition.ts:101), `selectSnippetForStory` (code/core/src/shared/open-service/services/story-docs/snippet.ts:23), `selectStoryDoc` (code/core/src/shared/open-service/services/story-docs/snippet.ts:15), `selectWarningForStory` (code/core/src/shared/open-service/services/story-docs/snippet.ts:35), `sendTelemetryError` (code/core/src/core-server/withTelemetry.ts:102), `serverRequire` (code/core/src/common/utils/interpret-require.ts:17), `services` (code/addons/docs/src/preset.ts:223), `setChannel` (code/core/src/channels/channel-slot.ts:54), `setCompodocJson` (code/addons/docs/src/angular/index.ts:6), `setImportSpecifiers` (code/core/src/csf-tools/estree/editor.ts:1727), `setIsNodeInPattern` (code/core/src/mocking-utils/esmWalker.ts:63), `setJSONDoc` (code/addons/docs/src/ember/index.ts:1), `setTelemetryEnabled` (code/core/src/telemetry/index.ts:86), `setup` (code/addons/vitest/src/vitest-plugin/global-setup.ts:71), `setupAddonInConfig` (code/core/src/common/utils/setup-addon-in-config.ts:21), `shortcutMatchesShortcut` (code/core/src/manager-api/lib/shortcut.ts:102), `shortcutToAriaKeyshortcuts` (code/core/src/manager-api/lib/shortcut.ts:177), `shortcutToHumanString` (code/core/src/manager-api/lib/shortcut.ts:172), `shouldSkipStoryDocsEmit` (code/core/src/docs-tools/storyDocsCodePanel.ts:36), `shouldWaitForServiceSnippet` (code/core/src/docs-tools/storyDocsCodePanel.ts:60), `skipsSkillsInCI` (code/core/src/cli/installSkills.ts:77), `slash` (code/core/src/shared/utils/paths.ts:8), `sortTSConfigs` (code/core/src/component-meta/ComponentMetaManager.ts:772), `specifierList` (code/core/src/csf-tools/estree/editor.ts:715), `statementSpan` (code/core/src/csf-tools/estree/editor.ts:1632), `staticDirs` (code/addons/vitest/src/preset.ts:192), `staticKey` (code/core/src/csf-tools/estree/nodes.ts:73), `stories` (code/core/src/core-server/presets/common-override-preset.ts:21), `storyInputArraySchema` (code/core/src/shared/open-service/toolsets/stories/story-input.ts:67), `storyNameFromExport` (code/core/src/csf/export-story.ts:18), `storyShapeError` (code/core/src/csf-tools/story-shape/normalize-story.ts:20), `storybookPeerDependencies` (code/core/src/common/peer-dependencies.ts), `str` (code/core/src/docs-tools/argTypes/docgen/utils/string.ts:1), `stringifyEnvs` (code/core/src/common/utils/envs.ts:46), `stringifyProcessEnvs` (code/core/src/common/utils/envs.ts:52), `stringifyQuery` (code/core/src/router/utils.ts:229), `stripHoles` (code/core/src/docs-tools/snippetTemplate.ts:104), `suggestESLintPlugin` (code/core/src/cli/eslintPlugin.ts:458), `supportedExtensions` (code/core/src/bin/loader.ts:19), `supportsAiSetup` (code/core/src/cli/installSkills.ts:57), `supportsSkills` (code/core/src/cli/installSkills.ts:36), `syncPreviewAddonsWithMainConfig` (code/core/src/common/utils/sync-main-preview-addons.ts:31), `syncStorybookAddons` (code/core/src/common/utils/sync-main-preview-addons.ts:16), `teardown` (code/addons/vitest/src/vitest-plugin/global-setup.ts:77), `telemetry` (code/core/src/telemetry/index.ts:216), `templateParts` (code/core/src/csf-tools/story-shape/utils.ts:26), `temporaryDirectory` (code/core/src/common/utils/cli.ts:18), `temporaryFile` (code/core/src/common/utils/cli.ts:47), `testStory` (code/addons/vitest/src/vitest-plugin/test-utils.ts:35), `textOf` (code/core/src/csf-tools/estree/ast.ts:436), `titleToPath` (code/core/src/csf/csf-utils.ts:69), `toDevkitVersion` (code/core/src/cli/angular/helpers.ts:22), `toId` (code/core/src/csf/csf-utils.ts:38), `toMcpToolName` (code/core/src/shared/open-service/toolset-names.ts:53), `toOverrides` (code/core/src/common/js-package-manager/overrides.ts:18), `toStoryTestResult` (code/core/src/shared/utils/to-story-test-result.ts:61), `toTestId` (code/core/src/csf/csf-utils.ts:42), `toTitle` (code/core/src/common/utils/get-storybook-refs.ts:84), `transformImports` (code/core/src/common/utils/transform-imports.ts:5), `typeScriptPackageForDocgen` (code/core/src/common/utils/typescript-for-docgen.ts:52), `typescript` (code/core/src/core-server/presets/common-override-preset.ts:28), `typescriptExtensionAlias` (code/core/src/common/utils/resolve-meta-component.ts:90), `unknownHoleKind` (code/core/src/docs-tools/snippetTemplate.ts:94), `unresolvedWarning` (code/core/src/csf-tools/story-shape/resolve-story-args.ts:101), `unwrapExpression` (code/core/src/csf-tools/estree/nodes.ts:57), `unwrapNpmInfoField` (code/core/src/common/js-package-manager/util.ts:218), `updateProjectRecord` (code/core/src/common/utils/project-record/project-record.ts:256), `useCopyButton` (code/core/src/shared/useCopyButton.ts:40), `useNavigate` (code/core/src/router/router.tsx:43), `useServiceCommand` (code/core/src/shared/open-service/use-service-command.ts:37), `useServiceQuery` (code/core/src/shared/open-service/use-service-query.ts:41), `useStatics` (code/core/src/core-server/utils/server-statics.ts:74), `useTabsState` (code/core/src/components/components/Tabs/TabsView.tsx:29), `usesRegisterHooks` (code/core/src/shared/utils/module.ts:53), `validateConfigurationFiles` (code/core/src/common/utils/validate-configuration-files.ts:11), `validateFrameworkName` (code/core/src/common/utils/validate-config.ts:17), `versions` (code/core/src/common/versions.ts), `viteCorePlugins` (code/builders/builder-vite/src/preset.ts:16), `viteFinal` (code/addons/docs/src/preset.ts:156), `vitestTransform` (code/core/src/csf-tools/vitest-plugin/transformer.ts:101), `walk` (code/core/src/csf-tools/estree/ast.ts:288), `warnOnYarn1` (code/core/src/common/js-package-manager/warnOnYarn1.ts:11), `webpack` (code/addons/docs/src/preset.ts:256), `withFileLock` (code/core/src/common/utils/file-lock.ts:167), `withHoleSpace` (code/core/src/docs-tools/snippetTemplate.ts:192), `withReset` (code/core/src/components/components/typography/lib/common.tsx:36), `withTelemetry` (code/core/src/core-server/withTelemetry.ts:219), `withoutTypeCalls` (code/core/src/csf-tools/estree/nodes.ts:124), `wrapExpression` (code/core/src/csf-tools/estree/editor.ts:1814), `wrapValuesWithGetAbsolutePathWrapper` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:156), `writeConfig` (code/core/src/csf-tools/ConfigFile.ts:1154), `writeCsf` (code/core/src/csf-tools/CsfFile.ts:1492), `writeFileAsJson` (code/core/src/cli/helpers.ts:41)
- **Extraction Gaps:** `BaseProjectAnnotations` (not located), `ImportEdge` (not located), `LogMessageOptions` (not located), `ModuleResolveConfig` (not located), `PackageJson` (not located), `buildQueries` (code/core/src/test/testing-library.ts:49), `configure` (code/core/src/test/testing-library.ts:50), `createEvent` (code/core/src/test/testing-library.ts:51), `findAllByAltText` (code/core/src/test/testing-library.ts:53), `findAllByDisplayValue` (code/core/src/test/testing-library.ts:54), `findAllByLabelText` (code/core/src/test/testing-library.ts:55), `findAllByPlaceholderText` (code/core/src/test/testing-library.ts:56), `findAllByRole` (code/core/src/test/testing-library.ts:57), `findAllByTestId` (code/core/src/test/testing-library.ts:58), `findAllByText` (code/core/src/test/testing-library.ts:59), `findAllByTitle` (code/core/src/test/testing-library.ts:60), `findByAltText` (code/core/src/test/testing-library.ts:61), `findByDisplayValue` (code/core/src/test/testing-library.ts:62), `findByLabelText` (code/core/src/test/testing-library.ts:63), `findByPlaceholderText` (code/core/src/test/testing-library.ts:64), `findByRole` (code/core/src/test/testing-library.ts:65), `findByTestId` (code/core/src/test/testing-library.ts:66), `findByText` (code/core/src/test/testing-library.ts:67), `findByTitle` (code/core/src/test/testing-library.ts:68), `findMockRedirect` (not located), `fireEvent` (code/core/src/test/testing-library.ts:52), `getAllByAltText` (code/core/src/test/testing-library.ts:69), `getAllByDisplayValue` (code/core/src/test/testing-library.ts:70), `getAllByLabelText` (code/core/src/test/testing-library.ts:71), `getAllByPlaceholderText` (code/core/src/test/testing-library.ts:72), `getAllByRole` (code/core/src/test/testing-library.ts:73), `getAllByTestId` (code/core/src/test/testing-library.ts:74), `getAllByText` (code/core/src/test/testing-library.ts:75), `getAllByTitle` (code/core/src/test/testing-library.ts:76), `getByAltText` (code/core/src/test/testing-library.ts:77), `getByDisplayValue` (code/core/src/test/testing-library.ts:78), `getByLabelText` (code/core/src/test/testing-library.ts:79), `getByPlaceholderText` (code/core/src/test/testing-library.ts:80), `getByRole` (code/core/src/test/testing-library.ts:81), `getByTestId` (code/core/src/test/testing-library.ts:82), `getByText` (code/core/src/test/testing-library.ts:83), `getByTitle` (code/core/src/test/testing-library.ts:84), `getConfig` (code/core/src/test/testing-library.ts:85), `getDefaultNormalizer` (code/core/src/test/testing-library.ts:86), `getElementError` (code/core/src/test/testing-library.ts:87), `getNodeText` (code/core/src/test/testing-library.ts:88), `getPreviewBodyTemplate` (not located), `getPreviewHeadTemplate` (not located), `getQueriesForElement` (code/core/src/test/testing-library.ts:89), `getRoles` (code/core/src/test/testing-library.ts:90), `getSuggestedQuery` (code/core/src/test/testing-library.ts:91), `isInaccessible` (code/core/src/test/testing-library.ts:92), `isWebContainer` (not located), `logDOM` (code/core/src/test/testing-library.ts:93), `logRoles` (code/core/src/test/testing-library.ts:94), `prettyDOM` (code/core/src/test/testing-library.ts:95), `prettyFormat` (code/core/src/test/testing-library.ts:120), `queries` (code/core/src/test/testing-library.ts:96), `queryAllByAltText` (code/core/src/test/testing-library.ts:97), `queryAllByAttribute` (code/core/src/test/testing-library.ts:98), `queryAllByDisplayValue` (code/core/src/test/testing-library.ts:99), `queryAllByLabelText` (code/core/src/test/testing-library.ts:100), `queryAllByPlaceholderText` (code/core/src/test/testing-library.ts:101), `queryAllByRole` (code/core/src/test/testing-library.ts:102), `queryAllByTestId` (code/core/src/test/testing-library.ts:103), `queryAllByText` (code/core/src/test/testing-library.ts:104), `queryAllByTitle` (code/core/src/test/testing-library.ts:105), `queryByAltText` (code/core/src/test/testing-library.ts:106), `queryByAttribute` (code/core/src/test/testing-library.ts:107), `queryByDisplayValue` (code/core/src/test/testing-library.ts:108), `queryByLabelText` (code/core/src/test/testing-library.ts:109), `queryByPlaceholderText` (code/core/src/test/testing-library.ts:110), `queryByRole` (code/core/src/test/testing-library.ts:111), `queryByTestId` (code/core/src/test/testing-library.ts:112), `queryByText` (code/core/src/test/testing-library.ts:113), `queryByTitle` (code/core/src/test/testing-library.ts:114), `queryHelpers` (code/core/src/test/testing-library.ts:115), `screen` (code/core/src/test/testing-library.ts:116), `userEvent` (code/core/src/test/testing-library.ts:132), `waitFor` (code/core/src/test/testing-library.ts:117), `waitForElementToBeRemoved` (code/core/src/test/testing-library.ts:118), `within` (code/core/src/test/testing-library.ts:119)

### Category Scores

| Category | Score |
|----------|-------|
| Export Coverage | 100% |
| Signature Accuracy | 100% |
| Type Coverage | 100% |

**Notes:**

- **Read by eye:** `code/core/src/test/spy.ts`, which the recipe run could not read whole. Its exports were read from the file at the pinned commit; `isMockFunction` (line 20) is the one name that reading added to the surface, which is why the `tier_a_include` set holds 378 names against the stored 377. No file was left unread.
- **Unresolved star re-exports** (an `export *` from another package gives no name): `code/core/src/test/spy.ts` 18: `export type * from '@vitest/spy'`; `code/addons/docs/src/mdx-react-shim.ts`: `export * from '@mdx-js/react'`; `code/core/src/mocking-utils/esmWalker.ts`: `export * from 'estree'`; `code/frameworks/react-vite/src/index.ts`: `export * from '@storybook/react'`.
- **Documented forms left unbound for want of a place:** none. The inventory passed its schema, spot and floor checks at the first attempt (661 entries, 510 of 510 floor names).
- **Split-body cross-check:** no mismatch between SKILL.md and the reference files, or between two reference files.
- **Signatures counted as matching but not compared:** the 67 documented forms of `code/core/src/test/testing-library.ts` (declared in `@testing-library/dom`), `isMockFunction` and the three forms of `spyOn` (declared in `@vitest/spy`), the props of `Markdown` (inferred from `markdown-to-jsx`) and `Canvas.getByRole` and `Canvas.getByText`. The source tree does not hold those packages, and signature-comparison-rules.md counts such a declaration as matching, so Signature Accuracy says nothing about these forms.
- **Readings two judges took as settled by the rules:** the documented members of `StoryContext` were found through bases wrapped in `Omit<...>` and `Required<...>`, and those of `StorybookConfig` through intersected types, each read as "a base in the source tree". Read otherwise, each would be an Info `Not checked by script` observation.
- **Provenance line check:** 818 of 818 entries checked; 4 lines are not a definition (`MaybeMocked`, `MaybeMockedDeep`, `MaybePartiallyMocked` and `MaybePartiallyMockedDeep`, each at `code/core/src/test/spy.ts:18`, the `export type *` line).

## Coherence Analysis

**Mode:** Naive (structural validation only)
**Coherence category:** Not scored (weight redistributed)
**Migration Section:** Section 4b verification skipped: evidence-report.md pins no `t2_future_count`. For a skill create-skill made, re-run create-skill to regenerate the report with the field (create-stack-skill does not write it).

### Structural Findings

| # | Type | Severity | Detail | Line |
|---|------|----------|--------|------|

**Structural Issues:** 0

**Borderline Calls:**

- `storybookTest` (references/addons.md:252, call at references/addons.md:234), async/sync consistency (coherence-naive.md §2.5): the skill writes it as `async (options?: UserOptions) => Promise<Plugin[]>` and says in the same sentence that the caller does not await it, since Vite resolves a promise in `plugins` itself. Read as no async claim, so its unawaited call raises no finding: the rule's async is "the caller must await what it returns (a promise, a coroutine or a future), as its signature or its description says", and the description says the caller must not. The source bears it out: `code/addons/vitest/src/vitest-plugin/index.ts:201` returns `Promise<Plugin[]>`, and Storybook's own `code/addons/vitest/templates/vitest.config.4.template.ts:18` passes the call to `plugins` unawaited. Left open by: the same sentence, whose "as its signature or its description says" does not say which decides when the two point different ways. The other reading gives: a High `structural` gap, "`storybookTest` described as async but example lacks `await`", which would block the hard gate.

### Reference Consistency (split-body)

| # | Reference File | Export | Issue | Other Side | Reference Line | Contradicted Side |
|---|---------------|--------|-------|------------|---------------|-------------------|

**Exports Cross-Checked:** 165
**Mismatches Found:** 0

## External Validation

### SKF Skill Check
- **Validated:** yes
- **Quality Score:** 100/100
- **Errors:** 0
- **Warnings:** 0
- **Diagnostics:** none

### Tessl Review
- **Result:** off: set tessl_review_workspace in preferences.yaml to enable

### Combined External Score
- **External Validation Score:** 100.0%
- **Tools used:** SKF Skill Check

## Completeness Score

### Score Breakdown

| Category | Score | Weight | Weighted |
|----------|-------|--------|----------|
| Export Coverage | 100% | 45% | 45% |
| Signature Accuracy | 100% | 25% | 25% |
| Type Coverage | 100% | 20% | 20% |
| Coherence | N/A | 0% | 0% |
| External Validation | 100% | 10% | 10% |
| **Total** | | **100%** | **100%** |

### Result

**Score:** 100%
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

**Total Gaps:** 68
**Blocking (Critical + High):** 0
**Non-blocking (Medium + Low + Info):** 68

### Remediation Summary

| Severity | Count | Estimated Effort |
|----------|-------|------------------|
| Critical | 0 | None |
| High | 0 | None |
| Medium | 52 | missing-export (1): document each export from its definition in the source; stale-documentation (50): check each name against the source and the brief's scope, then update or remove its documentation or fix the scope (Update Skill does not repair it); metadata-drift (1): re-run Create Skill or edit the brief's scope, as each remediation says (counts that differ only by `Type::method` entries need no fix, and a hand edit of the counts does not hold) |
| Low | 4 | provenance-line (4): point each provenance entry at the file and line that define its export, and move its citations there |
| Info | 12 | observation (11): apply each only when you agree, as its remediation says, since it is advisory (a documented extra needs no change); multi-denominator (1): none, since the barrel and the documented surface measure different sets by design |
| **Total** | **68** | |

### GAP-001: Missing export: hideArgTypes

**Severity:** Medium
**Category:** Coverage (missing-export)
**Source:** code/core/src/preview-api/modules/store/csf/hideArgTypes.ts:12
**Export:** hideArgTypes

**Issue:** `hideArgTypes` is on the source API surface, and SKILL.md and references/ do not document it

**Remediation:** Document `hideArgTypes` in SKILL.md: read its definition at `code/core/src/preview-api/modules/store/csf/hideArgTypes.ts:12` and add its signature, its purpose and a usage example.

### GAP-002: Stale documentation: API_KeyCollection

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/story-types.md:274
**Export:** API_KeyCollection

**Issue:** `references/story-types.md:274` documents `API_KeyCollection`, which the entry point `code/core/src/manager-api/index.ts` exports and `code/core/src/manager-api/modules/shortcuts.ts:101` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `API_KeyCollection` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/manager-api/modules/shortcuts.ts:101`, where it is defined, since no `scope.include` glob covers that file. To keep its documentation, widen `scope.include` to cover that file; else remove the documentation of `API_KeyCollection` at references/story-types.md:274.

### GAP-003: Stale documentation: Args

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:417
**Export:** Args

**Issue:** `references/core-api.md:417` documents `Args`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:149` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `Args` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:149`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `Args` at references/core-api.md:417.

### GAP-004: Stale documentation: COMPONENT_TESTING_PANEL_ID

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/addons.md:195
**Export:** COMPONENT_TESTING_PANEL_ID

**Issue:** `references/addons.md:195` documents `COMPONENT_TESTING_PANEL_ID`, which the entry point `code/addons/vitest/src/constants.ts` exports and `code/core/src/component-testing/constants.ts:2` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `COMPONENT_TESTING_PANEL_ID` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/component-testing/constants.ts:2`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/component-testing/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/component-testing/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `COMPONENT_TESTING_PANEL_ID` at references/addons.md:195.

### GAP-005: Stale documentation: CSFFile

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:434
**Export:** CSFFile

**Issue:** `references/core-api.md:434` documents `CSFFile`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:92` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `CSFFile` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:92`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `CSFFile` at references/core-api.md:434.

### GAP-006: Stale documentation: Channel

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:107
**Export:** Channel

**Issue:** `references/core-api.md:107` documents `Channel`, which the entry point `code/core/src/channels/index.ts` exports and `code/core/src/channels/main.ts:22` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `Channel` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/channels/main.ts:22`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/channels/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/channels/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `Channel` at references/core-api.md:107.

### GAP-009: Stale documentation: ComponentAnnotations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:410
**Export:** ComponentAnnotations

**Issue:** `references/core-api.md:410` documents `ComponentAnnotations`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:445` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `ComponentAnnotations` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:445`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `ComponentAnnotations` at references/core-api.md:410.

### GAP-010: Stale documentation: Globals

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:422
**Export:** Globals

**Issue:** `references/core-api.md:422` documents `Globals`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:161` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `Globals` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:161`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `Globals` at references/core-api.md:422.

### GAP-011: Stale documentation: IncludeExcludeOptions

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:452
**Export:** IncludeExcludeOptions

**Issue:** `references/core-api.md:452` documents `IncludeExcludeOptions`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/export-story.ts:5` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `IncludeExcludeOptions` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/export-story.ts:5`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `IncludeExcludeOptions` at references/core-api.md:452.

### GAP-012: Stale documentation: LoaderFunction

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:414
**Export:** LoaderFunction

**Issue:** `references/core-api.md:414` documents `LoaderFunction`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:251` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `LoaderFunction` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:251`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `LoaderFunction` at references/core-api.md:414.

### GAP-018: Stale documentation: NormalizedComponentAnnotations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:436
**Export:** NormalizedComponentAnnotations

**Issue:** `references/core-api.md:436` documents `NormalizedComponentAnnotations`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:66` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `NormalizedComponentAnnotations` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:66`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `NormalizedComponentAnnotations` at references/core-api.md:436.

### GAP-019: Stale documentation: NormalizedProjectAnnotations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:436
**Export:** NormalizedProjectAnnotations

**Issue:** `references/core-api.md:436` documents `NormalizedProjectAnnotations`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:55` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `NormalizedProjectAnnotations` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:55`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `NormalizedProjectAnnotations` at references/core-api.md:436.

### GAP-020: Stale documentation: NormalizedStoryAnnotations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:436
**Export:** NormalizedStoryAnnotations

**Issue:** `references/core-api.md:436` documents `NormalizedStoryAnnotations`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:78` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `NormalizedStoryAnnotations` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:78`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `NormalizedStoryAnnotations` at references/core-api.md:436.

### GAP-021: Stale documentation: Parameters

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:415
**Export:** Parameters

**Issue:** `references/core-api.md:415` documents `Parameters`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:28` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `Parameters` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:28`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `Parameters` at references/core-api.md:415.

### GAP-022: Stale documentation: PlayFunction

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:419
**Export:** PlayFunction

**Issue:** `references/core-api.md:419` documents `PlayFunction`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:295` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `PlayFunction` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:295`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `PlayFunction` at references/core-api.md:419.

### GAP-023: Stale documentation: PreparedStory

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:435
**Export:** PreparedStory

**Issue:** `references/core-api.md:435` documents `PreparedStory`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:99` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `PreparedStory` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:99`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `PreparedStory` at references/core-api.md:435.

### GAP-024: Stale documentation: ProjectAnnotations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** SKILL.md:225
**Export:** ProjectAnnotations

**Issue:** `SKILL.md:225` documents `ProjectAnnotations`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:414` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `ProjectAnnotations` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:414`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `ProjectAnnotations` at SKILL.md:225.

### GAP-026: Stale documentation: RenderContext

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:437
**Export:** RenderContext

**Issue:** `references/core-api.md:437` documents `RenderContext`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:136` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `RenderContext` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:136`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `RenderContext` at references/core-api.md:437.

### GAP-027: Stale documentation: RenderToCanvas

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:433
**Export:** RenderToCanvas

**Issue:** `references/core-api.md:433` documents `RenderToCanvas`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:38` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `RenderToCanvas` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:38`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `RenderToCanvas` at references/core-api.md:433.

### GAP-029: Stale documentation: SeparatorOptions

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:453
**Export:** SeparatorOptions

**Issue:** `references/core-api.md:453` documents `SeparatorOptions`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/csf-utils.ts:45` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `SeparatorOptions` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-utils.ts:45`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `SeparatorOptions` at references/core-api.md:453.

### GAP-030: Stale documentation: StoreOptions

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/story-types.md:269
**Export:** StoreOptions

**Issue:** `references/story-types.md:269` documents `StoreOptions`, which the entry point `code/core/src/manager-api/index.ts` exports and `code/core/src/manager-api/store.ts:55` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `StoreOptions` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/manager-api/store.ts:55`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/manager-api/store.ts` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/manager-api/store.ts` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `StoreOptions` at references/story-types.md:269.

### GAP-031: Stale documentation: StoryAnnotations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:411
**Export:** StoryAnnotations

**Issue:** `references/core-api.md:411` documents `StoryAnnotations`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:538` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `StoryAnnotations` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:538`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `StoryAnnotations` at references/core-api.md:411.

### GAP-032: Stale documentation: StorybookParameters

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:431
**Export:** StorybookParameters

**Issue:** `references/core-api.md:431` documents `StorybookParameters`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/csf.ts:72` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `StorybookParameters` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/csf.ts:72`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `StorybookParameters` at references/core-api.md:431.

### GAP-033: Stale documentation: StrictArgs

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/story-types.md:190
**Export:** StrictArgs

**Issue:** `references/story-types.md:190` documents `StrictArgs`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:153` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `StrictArgs` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:153`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `StrictArgs` at references/story-types.md:190.

### GAP-036: Stale documentation: ViewMode

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:430
**Export:** ViewMode

**Issue:** `references/core-api.md:430` documents `ViewMode`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:249` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `ViewMode` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:249`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `ViewMode` at references/core-api.md:430.

### GAP-037: Stale documentation: WebRenderer

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:432
**Export:** WebRenderer

**Issue:** `references/core-api.md:432` documents `WebRenderer`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:28` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `WebRenderer` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:28`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `WebRenderer` at references/core-api.md:432.

### GAP-038: Stale documentation: clearChannel

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:107
**Export:** clearChannel

**Issue:** `references/core-api.md:107` documents `clearChannel`, which the entry point `code/core/src/channels/index.ts` exports and `code/core/src/channels/channel-slot.ts:60` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `clearChannel` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/channels/channel-slot.ts:60`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/channels/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/channels/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `clearChannel` at references/core-api.md:107.

### GAP-039: Stale documentation: combineTags

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:450
**Export:** combineTags

**Issue:** `references/core-api.md:450` documents `combineTags`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/csf-utils.ts:98` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `combineTags` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-utils.ts:98`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `combineTags` at references/core-api.md:450.

### GAP-040: Stale documentation: core

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/framework-config.md:114
**Export:** core

**Issue:** `references/framework-config.md:114` documents `core`, which the entry point `code/frameworks/react-vite/src/preset.ts` exports and `code/frameworks/react-vite/src/preset.ts:10` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `core` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/frameworks/react-vite/src/preset.ts:10`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/frameworks/react-vite/src/preset.ts` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/frameworks/react-vite/src/preset.ts` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `core` at references/framework-config.md:114.

### GAP-041: Stale documentation: definePreviewAddon

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/addons.md:183
**Export:** definePreviewAddon

**Issue:** `references/addons.md:183` documents `definePreviewAddon`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/csf-factories.ts:95` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `definePreviewAddon` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-factories.ts:95`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `definePreviewAddon` at references/addons.md:183.

### GAP-042: Stale documentation: ensureChannel

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:107
**Export:** ensureChannel

**Issue:** `references/core-api.md:107` documents `ensureChannel`, which the entry point `code/core/src/channels/index.ts` exports and `code/core/src/channels/channel-slot.ts:75` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `ensureChannel` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/channels/channel-slot.ts:75`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/channels/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/channels/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `ensureChannel` at references/core-api.md:107.

### GAP-043: Stale documentation: experimental_MockUniversalStore

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:246
**Export:** experimental_MockUniversalStore

**Issue:** `references/core-api.md:246` documents `experimental_MockUniversalStore`, which the entry point `code/core/src/core-server/index.ts` exports and `code/core/src/shared/universal-store/mock.ts:40` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `experimental_MockUniversalStore` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/shared/universal-store/mock.ts:40`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/shared/universal-store/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/shared/universal-store/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `experimental_MockUniversalStore` at references/core-api.md:246.

### GAP-044: Stale documentation: experimental_getStatusStore

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:247
**Export:** experimental_getStatusStore

**Issue:** `references/core-api.md:247` documents `experimental_getStatusStore`, which the entry point `code/core/src/core-server/index.ts` exports and `code/core/src/core-server/stores/status.ts:27` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `experimental_getStatusStore` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/core-server/stores/status.ts:27`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/core-server/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/core-server/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `experimental_getStatusStore` at references/core-api.md:247.

### GAP-045: Stale documentation: experimental_getTestProviderStore

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:248
**Export:** experimental_getTestProviderStore

**Issue:** `references/core-api.md:248` documents `experimental_getTestProviderStore`, which the entry point `code/core/src/core-server/index.ts` exports and `code/core/src/core-server/stores/test-provider.ts:27` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `experimental_getTestProviderStore` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/core-server/stores/test-provider.ts:27`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/core-server/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/core-server/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `experimental_getTestProviderStore` at references/core-api.md:248.

### GAP-046: Stale documentation: experimental_useStatusStore

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:247
**Export:** experimental_useStatusStore

**Issue:** `references/core-api.md:247` documents `experimental_useStatusStore`, which the entry point `code/core/src/manager-api/index.ts` exports and `code/core/src/manager-api/stores/status.ts:15` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `experimental_useStatusStore` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/manager-api/stores/status.ts:15`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/manager-api/stores/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/manager-api/stores/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `experimental_useStatusStore` at references/core-api.md:247.

### GAP-047: Stale documentation: experimental_useTestProviderStore

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:248
**Export:** experimental_useTestProviderStore

**Issue:** `references/core-api.md:248` documents `experimental_useTestProviderStore`, which the entry point `code/core/src/manager-api/index.ts` exports and `code/core/src/manager-api/stores/test-provider.ts:17` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `experimental_useTestProviderStore` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/manager-api/stores/test-provider.ts:17`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/manager-api/stores/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/manager-api/stores/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `experimental_useTestProviderStore` at references/core-api.md:248.

### GAP-048: Stale documentation: getChannel

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:107
**Export:** getChannel

**Issue:** `references/core-api.md:107` documents `getChannel`, which the entry point `code/core/src/channels/index.ts` exports and `code/core/src/channels/channel-slot.ts:26` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `getChannel` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/channels/channel-slot.ts:26`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/channels/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/channels/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `getChannel` at references/core-api.md:107.

### GAP-049: Stale documentation: installNoopChannel

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:107
**Export:** installNoopChannel

**Issue:** `references/core-api.md:107` documents `installNoopChannel`, which the entry point `code/core/src/channels/index.ts` exports and `code/core/src/channels/channel-slot.ts:65` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `installNoopChannel` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/channels/channel-slot.ts:65`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/channels/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/channels/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `installNoopChannel` at references/core-api.md:107.

### GAP-050: Stale documentation: internal_UniversalStore

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:244
**Export:** internal_UniversalStore

**Issue:** `references/core-api.md:244` documents `internal_UniversalStore`, which the entry point `code/core/src/core-server/index.ts` exports and `code/core/src/shared/universal-store/index.ts:82` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `internal_UniversalStore` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/shared/universal-store/index.ts:82`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/shared/universal-store/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/shared/universal-store/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `internal_UniversalStore` at references/core-api.md:244.

### GAP-051: Stale documentation: internal_useUniversalStore

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:245
**Export:** internal_useUniversalStore

**Issue:** `references/core-api.md:245` documents `internal_useUniversalStore`, which the entry point `code/core/src/manager-api/index.ts` exports and `code/core/src/shared/universal-store/use-universal-store-manager.ts:18` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `internal_useUniversalStore` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/shared/universal-store/use-universal-store-manager.ts:18`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/shared/universal-store/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/shared/universal-store/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `internal_useUniversalStore` at references/core-api.md:245.

### GAP-052: Stale documentation: isExportStory

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:448
**Export:** isExportStory

**Issue:** `references/core-api.md:448` documents `isExportStory`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/export-story.ts:21` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `isExportStory` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/export-story.ts:21`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `isExportStory` at references/core-api.md:448.

### GAP-053: Stale documentation: isMeta

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:148
**Export:** isMeta

**Issue:** `references/core-api.md:148` documents `isMeta`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/csf-factories.ts:206` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `isMeta` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-factories.ts:206`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `isMeta` at references/core-api.md:148.

### GAP-054: Stale documentation: isStory

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:148
**Export:** isStory

**Issue:** `references/core-api.md:148` documents `isStory`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/csf-factories.ts:268` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `isStory` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-factories.ts:268`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `isStory` at references/core-api.md:148.

### GAP-055: Stale documentation: merge

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:262
**Export:** merge

**Issue:** `references/core-api.md:262` documents `merge`, which the entry point `code/core/src/manager-api/index.ts` exports and `code/core/src/manager-api/lib/merge.ts` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `merge` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/manager-api/lib/merge.ts`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/manager-api/lib/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/manager-api/lib/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `merge` at references/core-api.md:262.

### GAP-056: Stale documentation: parseKind

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:449
**Export:** parseKind

**Issue:** `references/core-api.md:449` documents `parseKind`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/csf-utils.ts:51` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `parseKind` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-utils.ts:51`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `parseKind` at references/core-api.md:449.

### GAP-057: Stale documentation: sanitize

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:451
**Export:** sanitize

**Issue:** `references/core-api.md:451` documents `sanitize`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/csf-utils.ts:19` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `sanitize` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-utils.ts:19`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `sanitize` at references/core-api.md:451.

### GAP-058: Stale documentation: setChannel

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:107
**Export:** setChannel

**Issue:** `references/core-api.md:107` documents `setChannel`, which the entry point `code/core/src/channels/index.ts` exports and `code/core/src/channels/channel-slot.ts:54` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `setChannel` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/channels/channel-slot.ts:54`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/channels/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/channels/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `setChannel` at references/core-api.md:107.

### GAP-059: Stale documentation: storyNameFromExport

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:447
**Export:** storyNameFromExport

**Issue:** `references/core-api.md:447` documents `storyNameFromExport`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/export-story.ts:18` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `storyNameFromExport` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/export-story.ts:18`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `storyNameFromExport` at references/core-api.md:447.

### GAP-060: Stale documentation: toId

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:445
**Export:** toId

**Issue:** `references/core-api.md:445` documents `toId`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/csf-utils.ts:38` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `toId` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-utils.ts:38`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `toId` at references/core-api.md:445.

### GAP-061: Stale documentation: toTestId

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:446
**Export:** toTestId

**Issue:** `references/core-api.md:446` documents `toTestId`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/csf-utils.ts:42` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `toTestId` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-utils.ts:42`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `toTestId` at references/core-api.md:446.

### GAP-062: Stale documentation: viteFinal

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/framework-config.md:118
**Export:** viteFinal

**Issue:** `references/framework-config.md:118` documents `viteFinal`, which the entry point `code/addons/docs/src/preset.ts` exports and `code/addons/docs/src/preset.ts:156` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `viteFinal` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/addons/docs/src/preset.ts:156`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/addons/docs/src/preset.ts` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/addons/docs/src/preset.ts` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `viteFinal` at references/framework-config.md:118.

### GAP-063: metadata drift: barrel export counts diverge

**Severity:** Medium
**Category:** Coverage (metadata-drift)
**Source:** skills/oms-storybook-react-vite/11.0.7/oms-storybook-react-vite/metadata.json

**Issue:** stats.exports_public_api=2167, exports[].length=421 → 81% drift

**Remediation:** Re-run Create Skill, which rebuilds `exports[]` and `stats.exports_public_api` in `skills/oms-storybook-react-vite/11.0.7/oms-storybook-react-vite/metadata.json` from the source. Update Skill does not repair this drift: each time it writes the skill it recounts `stats.exports_public_api` from the source and keeps `exports[]`, adding or dropping only the names its provenance map changes, so a metadata patch does not hold.

### GAP-065: Provenance line is not the definition of MaybeMocked

**Severity:** Low
**Category:** Coverage (provenance-line)
**Source:** code/core/src/test/spy.ts:18
**Export:** MaybeMocked

**Issue:** the provenance map records `MaybeMocked` at `code/core/src/test/spy.ts:18`, which is not the line that defines it; the lines that define it are 3.

**Remediation:** Set the provenance `source_line` of `MaybeMocked` in `code/core/src/test/spy.ts` to its definition line (3) and move its citations to that line; update-skill `--from-test-report` applies this when the file defines it on one line.

### GAP-066: Provenance line is not the definition of MaybeMockedDeep

**Severity:** Low
**Category:** Coverage (provenance-line)
**Source:** code/core/src/test/spy.ts:18
**Export:** MaybeMockedDeep

**Issue:** the provenance map records `MaybeMockedDeep` at `code/core/src/test/spy.ts:18`, which is not the line that defines it; the lines that define it are 4.

**Remediation:** Set the provenance `source_line` of `MaybeMockedDeep` in `code/core/src/test/spy.ts` to its definition line (4) and move its citations to that line; update-skill `--from-test-report` applies this when the file defines it on one line.

### GAP-067: Provenance line is not the definition of MaybePartiallyMocked

**Severity:** Low
**Category:** Coverage (provenance-line)
**Source:** code/core/src/test/spy.ts:18
**Export:** MaybePartiallyMocked

**Issue:** the provenance map records `MaybePartiallyMocked` at `code/core/src/test/spy.ts:18`, which is not the line that defines it; the lines that define it are 5.

**Remediation:** Set the provenance `source_line` of `MaybePartiallyMocked` in `code/core/src/test/spy.ts` to its definition line (5) and move its citations to that line; update-skill `--from-test-report` applies this when the file defines it on one line.

### GAP-068: Provenance line is not the definition of MaybePartiallyMockedDeep

**Severity:** Low
**Category:** Coverage (provenance-line)
**Source:** code/core/src/test/spy.ts:18
**Export:** MaybePartiallyMockedDeep

**Issue:** the provenance map records `MaybePartiallyMockedDeep` at `code/core/src/test/spy.ts:18`, which is not the line that defines it; the lines that define it are 6.

**Remediation:** Set the provenance `source_line` of `MaybePartiallyMockedDeep` in `code/core/src/test/spy.ts` to its definition line (6) and move its citations to that line; update-skill `--from-test-report` applies this when the file defines it on one line.

### GAP-007: Documented extra: CheckboxControl

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/options/Checkbox.tsx:57
**Export:** CheckboxControl

**Issue:** `references/doc-blocks.md:286` documents `CheckboxControl`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CheckboxControl` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/options/Checkbox.tsx:57` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-008: Documented extra: ColorControlProps

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/Color.tsx:366
**Export:** ColorControlProps

**Issue:** `references/doc-blocks.md:264` documents `ColorControlProps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ColorControlProps` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/Color.tsx:366` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-013: Not checked by script: MaybeMocked (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:71
**Export:** MaybeMocked

**Issue:** `references/core-api.md:71` documents `MaybeMocked`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy'` (`code/core/src/test/spy.ts:18`), which no script resolves

**Remediation:** No change unless the other package does not export `MaybeMocked`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy'` (`code/core/src/test/spy.ts:18`), and no script reads them, so check by hand that the package exports `MaybeMocked`.

### GAP-014: Not checked by script: MaybeMockedDeep (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:72
**Export:** MaybeMockedDeep

**Issue:** `references/core-api.md:72` documents `MaybeMockedDeep`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy'` (`code/core/src/test/spy.ts:18`), which no script resolves

**Remediation:** No change unless the other package does not export `MaybeMockedDeep`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy'` (`code/core/src/test/spy.ts:18`), and no script reads them, so check by hand that the package exports `MaybeMockedDeep`.

### GAP-015: Not checked by script: MaybePartiallyMocked (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:73
**Export:** MaybePartiallyMocked

**Issue:** `references/core-api.md:73` documents `MaybePartiallyMocked`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy'` (`code/core/src/test/spy.ts:18`), which no script resolves

**Remediation:** No change unless the other package does not export `MaybePartiallyMocked`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy'` (`code/core/src/test/spy.ts:18`), and no script reads them, so check by hand that the package exports `MaybePartiallyMocked`.

### GAP-016: Not checked by script: MaybePartiallyMockedDeep (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:74
**Export:** MaybePartiallyMockedDeep

**Issue:** `references/core-api.md:74` documents `MaybePartiallyMockedDeep`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy'` (`code/core/src/test/spy.ts:18`), which no script resolves

**Remediation:** No change unless the other package does not export `MaybePartiallyMockedDeep`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy'` (`code/core/src/test/spy.ts:18`), and no script reads them, so check by hand that the package exports `MaybePartiallyMockedDeep`.

### GAP-017: Not checked by script: MockInstance (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:70
**Export:** MockInstance

**Issue:** `references/core-api.md:70` documents `MockInstance`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy'` (`code/core/src/test/spy.ts:18`), which no script resolves

**Remediation:** No change unless the other package does not export `MockInstance`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy'` (`code/core/src/test/spy.ts:18`), and no script reads them, so check by hand that the package exports `MockInstance`.

### GAP-025: Documented extra: RadioControl

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/options/Radio.tsx:57
**Export:** RadioControl

**Issue:** `references/doc-blocks.md:287` documents `RadioControl`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RadioControl` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/options/Radio.tsx:57` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-028: Documented extra: SelectControl

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/options/Select.tsx:194
**Export:** SelectControl

**Issue:** `references/doc-blocks.md:288` documents `SelectControl`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SelectControl` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/options/Select.tsx:194` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-034: Documented extra: ThemeAddonState

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/themes/src/types.ts:1
**Export:** ThemeAddonState

**Issue:** `references/addons.md:114` documents `ThemeAddonState`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ThemeAddonState` is a documented extra, a name the source still declares at `code/addons/themes/src/types.ts:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-035: Documented extra: ThemesParameters

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/themes/src/types.ts:6
**Export:** ThemesParameters

**Issue:** `references/addons.md:115` documents `ThemesParameters`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ThemesParameters` is a documented extra, a name the source still declares at `code/addons/themes/src/types.ts:6` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-064: multi-denominator reporting: barrel vs documented surface

**Severity:** Info
**Category:** Coverage (multi-denominator)
**Source:** skills/oms-storybook-react-vite/11.0.7/oms-storybook-react-vite/metadata.json

**Issue:** barrel=2167, documented=818

**Remediation:** No action required: the barrel and the documented surface measure different sets by design, and the report records both counts.

### Discovery Quality

**Discovery Test:** PASS (3/3)

| # | Prompt | Selected Skill | Result |
|---|--------|----------------|--------|
| 1 | hey can you write up the different states of this dropdown component (open, disabled, error) so my designer can flip through each one on its own in the browser, and make one of them press it and check the callback got called | oms-storybook-react-vite (high confidence) | PASS |
| 2 | we bumped our component workshop to the new major version and now none of the mocking and fake-user helpers resolve anymore, where are we supposed to pull those in from? | oms-storybook-react-vite (low confidence: "the skill excludes upgrade migration, so the fit is partial") | PASS |
| 3 | i want a light/dark switcher in the top bar of our component gallery so every example gets the right class on its wrapper, what do i put in the setup file | oms-storybook-react-vite (medium confidence) | PASS |

The prompts were synthesized, since SKILL.md holds no prompt in a user's own words, and routed over the 4 skills of `skills/` by three isolated subagents with no file or shell tools.

## Claim Checks (advisory)

Deterministic checks of the package against itself: no model ran and nothing was fetched. They are advice: no finding here changes the score, the verdict, the hard gate or the exit code, and none is in the Gap Report.

- **Checked:** package disagrees with itself (tier count, item total, T2 annotations, list count, corrected count); doc provenance not pinned (moving branch in doc_sources, moving branch in a citation, unversioned docs page); history stated as present (older version stated as current, contradicted by a later note)
- **Findings:** package disagrees with itself 0, doc provenance not pinned 2, history stated as present 0

| # | Where | Shape | Finding |
|---|---|---|---|
| 1 | `SKILL.md:40` | doc provenance not pinned | [EXT:https://storybook.js.org/docs/get-started/frameworks/react-vite/] (3 citations) cites a docs page whose URL names no version, and no doc_sources entry records it with a content hash and fetch date: the claim cannot be re-checked at v11.0.7 |
| 2 | `references/framework-config.md:248` | doc provenance not pinned | [EXT:https://storybook.js.org/docs/api] cites a docs page whose URL names no version, and no doc_sources entry records it with a content hash and fetch date: the claim cannot be re-checked at v11.0.7 |
