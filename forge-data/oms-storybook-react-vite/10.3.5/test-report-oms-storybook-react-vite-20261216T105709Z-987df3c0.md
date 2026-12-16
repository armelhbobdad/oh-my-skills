---
workflowType: 'test-skill'
skillName: 'oms-storybook-react-vite'
skillDir: '/home/armel/Projects/OSS/oms-wt-w6/skills/oms-storybook-react-vite/10.3.5/oms-storybook-react-vite'
runId: '20261216T105709Z-987df3c0'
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
testDate: '2026-12-16T10:57:09Z'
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
-->

## Test Summary

**Skill:** oms-storybook-react-vite
**Test Mode:** naive
**Forge Tier:** Deep

**Mode Rationale:** metadata.json sets `skill_type: "single"`, an individual skill, so the single deterministic lookup selects naive mode (API-surface coverage; coherence is structural only and has no coherence category in scoring).

**Analysis Plan:**
- Coverage Check: the documented exports of SKILL.md and its references/ against the public API surface of the storybook source pinned at e486d38 (v10.3.5); at Deep tier, AST-backed extraction (ast-grep) with signature and type comparison.
- Coherence Check: naive structural checks only: every reference the skill names resolves, and SKILL.md and references/ agree with each other; no coherence category is scored.

## Coverage Analysis

**Tier:** Deep
**Source Access:** full
**Source Path:** /home/armel/.skf/workspace/repos/github.com/storybookjs/storybook
**Workspace Layout:** npm-workspaces
**Denominator:** Stratified scope, denominator: effective_denominator (124 files define its names, 370 exports union)
**Denominator Candidates** (stratified-scope audit trail):
- `stats.effective_denominator`: 370 ← chosen
- `scope.tier_a_include` union: 370
- `scope.include` union: 1157
- exports-map subpath union: 1424
- root barrel: 63 (secondary candidate: root-barrel-vs-subpath-union audit)

**Files Analyzed:** 304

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
| `ActionDisplay` | interface | yes | - | code/core/src/actions/models/ActionDisplay.ts:3 | PASS |
| `ActionOptions` | type | yes | - | code/core/src/actions/models/ActionOptions.ts:11 | PASS |
| `ActionsFunction` | interface | yes | - | code/core/src/actions/models/ActionsFunction.ts:4 | PASS |
| `ActionsMap` | type | yes | - | code/core/src/actions/models/ActionsMap.ts:3 | PASS |
| `AddContext` | function | yes | yes | code/addons/docs/src/blocks/blocks/mdx.tsx:27 | PASS |
| `AddMocks` | type | yes | - | code/renderers/react/src/public-types.ts:69 | PASS |
| `Anchor` | function | yes | yes | code/addons/docs/src/blocks/blocks/Anchor.tsx:10 | PASS |
| `AnchorMdx` | function | yes | yes | code/addons/docs/src/blocks/blocks/mdx.tsx:98 | PASS |
| `AnchorProps` | interface | yes | - | code/addons/docs/src/blocks/blocks/Anchor.tsx:6 | PASS |
| `Animation` | type | yes | - | code/core/src/theming/types.ts:60 | PASS |
| `ArgTypes` | const | yes | yes | code/addons/docs/src/blocks/blocks/ArgTypes.tsx:108 | PASS |
| `Background` | type | yes | - | code/core/src/theming/types.ts:58 | PASS |
| `BooleanConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:14 | PASS |
| `BooleanControl` | function | yes | - | code/addons/docs/src/blocks/controls/Boolean.tsx:117 | PASS |
| `BooleanProps` | type | yes | - | code/addons/docs/src/blocks/controls/Boolean.tsx:104 | PASS |
| `BooleanValue` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:13 | PASS |
| `Brand` | interface | yes | - | code/core/src/theming/types.ts:64 | PASS |
| `BuilderOptions` | type | yes | - | code/builders/builder-vite/src/types.ts:21 | PASS |
| `CLEAR_ID` | const | yes | - | code/core/src/actions/constants.ts:5 | PASS |
| `CYCLIC_KEY` | const | yes | - | code/core/src/actions/constants.ts:6 | PASS |
| `Canvas` | const | yes | yes | code/addons/docs/src/blocks/blocks/Canvas.tsx:100 | PASS |
| `CheckboxControl` | - | yes | - | - | WARN |
| `ClassNameStrategyConfiguration` | interface | yes | - | code/addons/themes/src/decorators/class-name.decorator.tsx:8 | PASS |
| `ClickEventDetails` | interface | yes | - | code/core/src/highlight/types.ts:60 | PASS |
| `CodeOrSourceMdx` | function | yes | yes | code/addons/docs/src/blocks/blocks/mdx.tsx:39 | PASS |
| `Color` | type | yes | - | code/core/src/theming/types.ts:57 | PASS |
| `ColorConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:18 | PASS |
| `ColorControl` | function | yes | yes | code/addons/docs/src/blocks/controls/index.tsx:14 | PASS |
| `ColorControlProps` | - | yes | - | - | WARN |
| `ColorItem` | function | yes | yes | code/addons/docs/src/blocks/components/ColorPalette.tsx:182 | PASS |
| `ColorPalette` | function | yes | yes | code/addons/docs/src/blocks/components/ColorPalette.tsx:202 | PASS |
| `ColorProps` | type | yes | - | code/addons/docs/src/blocks/controls/index.tsx:10 | PASS |
| `ColorValue` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:16 | PASS |
| `Component` | type | yes | - | code/addons/docs/src/blocks/blocks/types.ts:7 | PASS |
| `ContextObjectWithoutNode` | type | yes | - | code/addons/a11y/src/params.ts:6 | PASS |
| `ContextSpecWithoutNode` | type | yes | - | code/addons/a11y/src/params.ts:16 | PASS |
| `Control` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:82 | PASS |
| `ControlProps` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:3 | PASS |
| `ControlType` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:71 | PASS |
| `Controls` | const | yes | yes | code/addons/docs/src/blocks/blocks/Controls.tsx:109 | PASS |
| `DEFAULT_VIEWPORT` | const | yes | - | code/core/src/viewport/defaults.ts:232 | PASS |
| `DataAttributeStrategyConfiguration` | interface | yes | - | code/addons/themes/src/decorators/data-attribute.decorator.tsx:8 | PASS |
| `DateConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:29 | PASS |
| `DateControl` | function | yes | - | code/addons/docs/src/blocks/controls/Date.tsx:69 | PASS |
| `DateProps` | type | yes | - | code/addons/docs/src/blocks/controls/Date.tsx:68 | PASS |
| `DateValue` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:28 | PASS |
| `Decorator` | type | yes | - | code/renderers/react/src/public-types.ts:77 | PASS |
| `DecoratorFunction` | type | yes | - | code/core/src/actions/models/DecoratorFunction.ts:1 | PASS |
| `Description` | const | yes | yes | code/addons/docs/src/blocks/blocks/Description.tsx:74 | PASS |
| `DescriptionType` | enum | yes | - | code/addons/docs/src/blocks/blocks/Description.tsx:9 | PASS |
| `Docs` | function | yes | yes | code/addons/docs/src/blocks/blocks/Docs.tsx:17 | PASS |
| `DocsContainer` | function | yes | yes | code/addons/docs/src/blocks/blocks/DocsContainer.tsx:23 | PASS |
| `DocsContainerProps` | interface | yes | - | code/addons/docs/src/blocks/blocks/DocsContainer.tsx:18 | PASS |
| `DocsContext` | const | yes | - | code/addons/docs/src/blocks/blocks/DocsContext.ts:18 | PASS |
| `DocsPage` | function | yes | - | code/addons/docs/src/blocks/blocks/DocsPage.tsx:12 | PASS |
| `DocsProps` | type | yes | - | code/addons/docs/src/blocks/blocks/Docs.tsx:12 | PASS |
| `DocsRenderer` | class | yes | - | code/addons/docs/src/DocsRenderer.tsx:48 | PASS |
| `DocsStory` | const | yes | yes | code/addons/docs/src/blocks/blocks/DocsStory.tsx:42 | PASS |
| `DocsStoryProps` | type | yes | - | code/addons/docs/src/blocks/blocks/types.ts:9 | PASS |
| `DocsTypes` | interface | yes | - | code/addons/docs/src/types.ts:254 | PASS |
| `EVENT_ID` | const | yes | - | code/core/src/actions/constants.ts:4 | PASS |
| `Easing` | type | yes | - | code/core/src/theming/types.ts:61 | PASS |
| `ExternalDocs` | function | yes | yes | code/addons/docs/src/blocks/blocks/external/ExternalDocs.tsx:26 | PASS |
| `ExternalDocsContainer` | function | yes | yes | code/addons/docs/src/blocks/blocks/external/ExternalDocsContainer.tsx:12 | PASS |
| `ExternalDocsProps` | type | yes | - | code/addons/docs/src/blocks/blocks/external/ExternalDocs.tsx:11 | PASS |
| `FilesControl` | function | yes | - | code/addons/docs/src/blocks/controls/Files.tsx:40 | PASS |
| `FilesControlProps` | interface | yes | - | code/addons/docs/src/blocks/controls/Files.tsx:11 | PASS |
| `FrameworkOptions` | type | yes | - | code/frameworks/react-vite/src/types.ts:14 | PASS |
| `FunctionInterpolation` | type | yes | - | code/core/src/theming/index.ts:23 | PASS |
| `GlobalState` | type | yes | - | code/core/src/viewport/types.ts:16 | PASS |
| `GlobalStateUpdate` | type | yes | - | code/core/src/viewport/types.ts:31 | PASS |
| `HIGHLIGHT` | const | yes | - | code/core/src/highlight/constants.ts:3 | PASS |
| `HandlerFunction` | type | yes | - | code/core/src/actions/models/HandlerFunction.ts:1 | PASS |
| `HeaderMdx` | function | yes | yes | code/addons/docs/src/blocks/blocks/mdx.tsx:215 | PASS |
| `HeadersMdx` | const | yes | - | code/addons/docs/src/blocks/blocks/mdx.tsx:232 | PASS |
| `Heading` | const | yes | yes | code/addons/docs/src/blocks/blocks/Heading.tsx:33 | PASS |
| `HeadingProps` | interface | yes | - | code/addons/docs/src/blocks/blocks/Heading.tsx:11 | PASS |
| `HighlightMenuItem` | interface | yes | - | code/core/src/highlight/types.ts:24 | PASS |
| `HighlightOptions` | interface | yes | - | code/core/src/highlight/types.ts:41 | PASS |
| `HighlightParameters` | - | yes | - | - | WARN |
| `HighlightTypes` | interface | yes | - | code/core/src/highlight/types.ts:3 | PASS |
| `HooksContext` | class | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:36 | PASS |
| `INITIAL_VIEWPORTS` | const | yes | - | code/core/src/viewport/defaults.ts:3 | PASS |
| `INTERNAL_DEFAULT_PROJECT_ANNOTATIONS` | const | yes | - | code/renderers/react/src/portable-stories.tsx:58 | PASS |
| `IconGallery` | function | yes | yes | code/addons/docs/src/blocks/components/IconGallery.tsx:74 | PASS |
| `IconItem` | function | yes | yes | code/addons/docs/src/blocks/components/IconGallery.tsx:62 | PASS |
| `InitialViewportKeys` | type | yes | - | code/core/src/viewport/defaults.ts:230 | PASS |
| `Interpolation` | type | yes | - | code/core/src/theming/index.ts:24 | PASS |
| `Loader` | type | yes | - | code/renderers/react/src/public-types.ts:78 | PASS |
| `MINIMAL_VIEWPORTS` | const | yes | - | code/core/src/viewport/defaults.ts:234 | PASS |
| `Markdown` | const | yes | - | code/addons/docs/src/blocks/blocks/Markdown.tsx:55 | PASS |
| `MaybeMocked` | - | yes | - | - | WARN |
| `MaybeMockedDeep` | - | yes | - | - | WARN |
| `MaybePartiallyMocked` | - | yes | - | - | WARN |
| `MaybePartiallyMockedDeep` | - | yes | - | - | WARN |
| `Meta` | function | yes | - | code/addons/docs/src/blocks/blocks/Meta.tsx:15 | PASS |
| `Mock` | - | yes | - | - | WARN |
| `MockInstance` | - | yes | - | - | WARN |
| `NormalizedOptionsConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:62 | PASS |
| `NumberConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:32 | PASS |
| `NumberControl` | function | yes | - | code/addons/docs/src/blocks/controls/Number.tsx:28 | PASS |
| `NumberValue` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:31 | PASS |
| `ObjectConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:41 | PASS |
| `ObjectControl` | function | yes | - | code/addons/docs/src/blocks/controls/Object.tsx:166 | PASS |
| `ObjectProps` | type | yes | - | code/addons/docs/src/blocks/controls/Object.tsx:164 | PASS |
| `ObjectValue` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:40 | PASS |
| `Of` | type | yes | - | code/addons/docs/src/blocks/blocks/useOf.ts:11 | PASS |
| `Options` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:48 | PASS |
| `OptionsArray` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:46 | PASS |
| `OptionsConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:57 | PASS |
| `OptionsControl` | function | yes | - | code/addons/docs/src/blocks/controls/options/Options.tsx:41 | PASS |
| `OptionsControlType` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:49 | PASS |
| `OptionsMultiSelection` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:44 | PASS |
| `OptionsObject` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:47 | PASS |
| `OptionsProps` | type | yes | - | code/addons/docs/src/blocks/controls/options/Options.tsx:40 | PASS |
| `OptionsSelection` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:45 | PASS |
| `OptionsSingleSelection` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:43 | PASS |
| `PANEL_ID` | const | yes | - | code/core/src/actions/constants.ts:3 | PASS |
| `PARAM_KEY` | const | yes | - | code/addons/a11y/src/constants.ts:3 | PASS |
| `PRIMARY_STORY` | const | yes | - | code/addons/docs/src/blocks/blocks/types.ts:3 | PASS |
| `PresetColor` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:17 | PASS |
| `Preview` | interface | yes | - | code/core/src/csf/csf-factories.ts:26 | PASS |
| `PreviewWeb` | class | yes | - | code/core/src/preview-api/modules/preview-web/PreviewWeb.tsx:11 | PASS |
| `PreviewWithSelection` | class | yes | - | code/core/src/preview-api/modules/preview-web/PreviewWithSelection.tsx:77 | PASS |
| `Primary` | const | yes | yes | code/addons/docs/src/blocks/blocks/Primary.tsx:16 | PASS |
| `PropDescriptor` | type | yes | - | code/core/src/preview-api/modules/store/filterArgTypes.ts:5 | PASS |
| `ProviderStrategyConfiguration` | interface | yes | - | code/addons/themes/src/decorators/provider.decorator.tsx:13 | PASS |
| `PureArgsTable` | function | yes | - | code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:320 | PASS |
| `REMOVE_HIGHLIGHT` | const | yes | - | code/core/src/highlight/constants.ts:4 | PASS |
| `RESET_HIGHLIGHT` | const | yes | - | code/core/src/highlight/constants.ts:5 | PASS |
| `RadioControl` | - | yes | - | - | WARN |
| `RangeConfig` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:38 | PASS |
| `RangeControl` | function | yes | - | code/addons/docs/src/blocks/controls/Range.tsx:178 | PASS |
| `ReactMeta` | interface | yes | - | code/renderers/react/src/preview.tsx:147 | PASS |
| `ReactPreview` | interface | yes | - | code/renderers/react/src/preview.tsx:102 | PASS |
| `ReactRenderer` | interface | yes | - | code/renderers/react/src/types.ts:8 | PASS |
| `ReactStory` | interface | yes | - | code/renderers/react/src/preview.tsx:249 | PASS |
| `ReactTypes` | interface | yes | - | code/renderers/react/src/types.ts:33 | PASS |
| `Report` | interface | yes | - | code/core/src/preview-api/modules/store/reporter-api.ts:1 | PASS |
| `ReporterAPI` | class | yes | - | code/core/src/preview-api/modules/store/reporter-api.ts:8 | PASS |
| `SCROLL_INTO_VIEW` | const | yes | - | code/core/src/highlight/constants.ts:6 | PASS |
| `SelectControl` | - | yes | - | - | WARN |
| `Selection` | - | yes | - | - | WARN |
| `SelectionSpecifier` | - | yes | - | - | WARN |
| `SelectionStore` | interface | yes | - | code/core/src/preview-api/modules/preview-web/SelectionStore.ts:17 | PASS |
| `SelectorWithoutNode` | type | yes | - | code/addons/a11y/src/params.ts:3 | PASS |
| `SortType` | type | yes | - | code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:186 | PASS |
| `Source` | const | yes | yes | code/addons/docs/src/blocks/blocks/Source.tsx:181 | PASS |
| `SourceContainer` | function | yes | yes | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:38 | PASS |
| `SourceContext` | const | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:27 | PASS |
| `SourceContextProps` | interface | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:22 | PASS |
| `SourceItem` | interface | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:15 | PASS |
| `SourceParameters` | type | yes | - | code/addons/docs/src/blocks/blocks/Source.tsx:16 | PASS |
| `SourceProps` | type | yes | - | code/addons/docs/src/blocks/blocks/Source.tsx:28 | PASS |
| `Stories` | const | yes | yes | code/addons/docs/src/blocks/blocks/Stories.tsx:74 | PASS |
| `Story` | const | yes | yes (Info) | code/addons/docs/src/blocks/blocks/Story.tsx:134 | WARN |
| `StoryContext` | interface | yes | - | code/core/src/csf/story.ts:268 | PASS |
| `StoryFn` | type | yes | - | code/core/src/csf/story.ts:327 | PASS |
| `StoryObj` | type | yes | - | code/renderers/react/src/public-types.ts:47 | PASS |
| `StoryProps` | type | yes | - | code/addons/docs/src/blocks/blocks/Story.tsx:60 | PASS |
| `StorySources` | type | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:20 | PASS |
| `StoryStore` | class | yes | - | code/core/src/preview-api/modules/store/StoryStore.ts:51 | PASS |
| `StorybookConfig` | interface | yes | - | code/core/src/types/modules/core-common.ts:576 | PASS |
| `StorybookConfigVite` | type | yes | - | code/builders/builder-vite/src/types.ts:17 | PASS |
| `StorybookTheme` | interface | yes | - | code/core/src/theming/types.ts:71 | PASS |
| `Subheading` | const | yes | yes | code/addons/docs/src/blocks/blocks/Subheading.tsx:23 | PASS |
| `Subtitle` | const | yes | yes | code/addons/docs/src/blocks/blocks/Subtitle.tsx:55 | PASS |
| `TOOL_ID` | const | yes | - | code/core/src/viewport/constants.ts:4 | PASS |
| `TableOfContents` | function | yes | - | code/addons/docs/src/blocks/components/TableOfContents.tsx:158 | PASS |
| `Tag` | type | yes | - | code/core/src/csf/story.ts:16 | PASS |
| `TextConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:67 | PASS |
| `TextControl` | function | yes | - | code/addons/docs/src/blocks/controls/Text.tsx:23 | PASS |
| `TextProps` | type | yes | - | code/addons/docs/src/blocks/controls/Text.tsx:11 | PASS |
| `TextSize` | type | yes | - | code/core/src/theming/types.ts:63 | PASS |
| `TextValue` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:66 | PASS |
| `ThemeAddonState` | - | yes | - | - | WARN |
| `ThemeVars` | interface | yes | - | code/core/src/theming/types.ts:4 | PASS |
| `ThemeVarsColors` | interface | yes | - | code/core/src/theming/types.ts:12 | PASS |
| `ThemeVarsPartial` | interface | yes | - | code/core/src/theming/types.ts:6 | PASS |
| `ThemesGlobals` | interface | yes | - | code/addons/themes/src/types.ts:20 | PASS |
| `ThemesParameters` | - | yes | - | - | WARN |
| `ThemesTypes` | interface | yes | - | code/addons/themes/src/types.ts:25 | PASS |
| `Title` | const | yes | yes | code/addons/docs/src/blocks/blocks/Title.tsx:55 | PASS |
| `Typeset` | function | yes | yes | code/addons/docs/src/blocks/components/Typeset.tsx:50 | PASS |
| `Typography` | type | yes | - | code/core/src/theming/types.ts:59 | PASS |
| `UNKNOWN_ARGS_HASH` | const | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:36 | PASS |
| `Unstyled` | const | yes | - | code/addons/docs/src/blocks/blocks/Unstyled.tsx:9 | PASS |
| `UrlStore` | class | yes | - | code/core/src/preview-api/modules/preview-web/UrlStore.ts:94 | PASS |
| `UserEvent` | interface | yes | - | code/core/src/test/testing-library.ts:119 | PASS |
| `UserEventObject` | type | yes | - | code/core/src/test/index.ts:15 | PASS |
| `View` | interface | yes | - | code/core/src/preview-api/modules/preview-web/View.ts:3 | PASS |
| `Viewport` | interface | yes | - | code/core/src/viewport/types.ts:1 | PASS |
| `ViewportGlobals` | interface | yes | - | code/core/src/viewport/types.ts:56 | PASS |
| `ViewportMap` | type | yes | - | code/core/src/viewport/types.ts:14 | PASS |
| `ViewportParameters` | interface | yes | - | code/core/src/viewport/types.ts:33 | PASS |
| `ViewportStyles` | interface | yes | - | code/core/src/viewport/types.ts:9 | PASS |
| `ViewportType` | type | yes | - | code/core/src/viewport/types.ts:7 | PASS |
| `ViewportTypes` | interface | yes | - | code/core/src/viewport/types.ts:65 | PASS |
| `ViteBuilder` | type | yes | - | code/builders/builder-vite/src/types.ts:10 | PASS |
| `ViteFinal` | type | yes | - | code/builders/builder-vite/src/types.ts:12 | PASS |
| `WebView` | class | yes | - | code/core/src/preview-api/modules/preview-web/WebView.ts:42 | PASS |
| `Wrapper` | const | yes | yes | code/addons/docs/src/blocks/blocks/Wrapper.tsx:10 | PASS |
| `__definePreview` | function | yes | yes | code/renderers/react/src/preview.tsx:55 | PASS |
| `action` | function | yes | yes | code/core/src/actions/runtime/action.ts:50 | PASS |
| `actions` | function | yes | yes | code/core/src/actions/runtime/actions.ts:5 | PASS |
| `addons` | const | yes | - | code/addons/docs/src/preset.ts:155 | PASS |
| `anchorBlockIdFromId` | function | yes | yes | code/addons/docs/src/blocks/blocks/Anchor.tsx:4 | PASS |
| `applyHooks` | function | yes | yes | code/core/src/preview-api/modules/addons/hooks.ts:184 | PASS |
| `argsHash` | function | yes | yes | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:11 | PASS |
| `assertIsFn` | function | yes | yes | code/addons/docs/src/blocks/blocks/mdx.tsx:19 | PASS |
| `background` | const | yes | - | code/core/src/theming/base.ts:44 | PASS |
| `buildQueries` | function | yes | yes | code/core/src/test/testing-library.ts:40 | PASS |
| `clearAllMocks` | function | yes | yes | code/core/src/test/spy.ts:77 | PASS |
| `color` | const | yes | - | code/core/src/theming/base.ts:1 | PASS |
| `combineArgs` | function | yes | yes | code/core/src/preview-api/modules/store/args.ts:84 | PASS |
| `combineParameters` | function | yes | yes | code/core/src/manager-api/root.tsx:127 | PASS |
| `composeConfigs` | function | yes | yes | code/core/src/preview-api/modules/store/csf/composeConfigs.ts:43 | PASS |
| `composeStepRunners` | function | yes | yes | code/core/src/preview-api/modules/store/csf/stepRunners.ts:27 | PASS |
| `composeStories` | function | yes | yes | code/core/src/preview-api/modules/store/csf/portable-stories.ts:274 | PASS |
| `composeStory` | function | yes | yes | code/core/src/preview-api/modules/store/csf/portable-stories.ts:90 | PASS |
| `config` | const | yes | - | code/core/src/actions/runtime/configureActions.ts:3 | PASS |
| `configure` | function | yes | yes | code/core/src/test/testing-library.ts:41 | PASS |
| `configureActions` | function | yes | - | code/core/src/actions/runtime/configureActions.ts:9 | PASS |
| `convert` | function | yes | yes | code/core/src/docs-tools/argTypes/convert/index.ts:8 | PASS |
| `create` | function | yes | yes | code/core/src/theming/create.ts:29 | PASS |
| `createEvent` | const | yes | yes | code/core/src/test/testing-library.ts:42 | PASS |
| `createGlobal` | const | yes | - | code/core/src/theming/global.ts:101 | PASS |
| `createPlaywrightTest` | function | yes | yes | code/core/src/preview-api/modules/store/csf/portable-stories.ts:319 | PASS |
| `createReset` | const | yes | - | code/core/src/theming/global.ts:25 | PASS |
| `darken` | const | yes | - | code/core/src/theming/utils.ts:62 | PASS |
| `decorateStory` | function | yes | yes | code/core/src/preview-api/modules/store/decorators.ts:10 | PASS |
| `default` | function | yes | - | code/addons/a11y/src/postinstall.ts:5 | PASS |
| `defaultDecorateStory` | function | yes | yes | code/core/src/preview-api/modules/store/decorators.ts:49 | PASS |
| `defineMain` | function | yes | yes | code/frameworks/react-vite/src/node/index.ts:3 | PASS |
| `emitTransformCode` | function | yes | yes | code/core/src/preview-api/modules/preview-web/emitTransformCode.ts:15 | PASS |
| `ensure` | function | yes | yes | code/core/src/theming/ensure.ts:10 | PASS |
| `expect` | const | yes | yes | code/core/src/test/index.ts:24 | PASS |
| `extractTitle` | function | yes | yes | code/addons/docs/src/blocks/blocks/Title.tsx:24 | PASS |
| `filterArgTypes` | function | yes | yes | code/core/src/preview-api/modules/store/filterArgTypes.ts:10 | PASS |
| `findAllByAltText` | function | yes | yes | code/core/src/test/testing-library.ts:44 | PASS |
| `findAllByDisplayValue` | function | yes | yes | code/core/src/test/testing-library.ts:45 | PASS |
| `findAllByLabelText` | function | yes | yes | code/core/src/test/testing-library.ts:46 | PASS |
| `findAllByPlaceholderText` | function | yes | yes | code/core/src/test/testing-library.ts:47 | PASS |
| `findAllByRole` | function | yes | yes | code/core/src/test/testing-library.ts:48 | PASS |
| `findAllByTestId` | function | yes | yes | code/core/src/test/testing-library.ts:49 | PASS |
| `findAllByText` | function | yes | yes | code/core/src/test/testing-library.ts:50 | PASS |
| `findAllByTitle` | function | yes | yes | code/core/src/test/testing-library.ts:51 | PASS |
| `findByAltText` | function | yes | yes | code/core/src/test/testing-library.ts:52 | PASS |
| `findByDisplayValue` | function | yes | yes | code/core/src/test/testing-library.ts:53 | PASS |
| `findByLabelText` | function | yes | yes | code/core/src/test/testing-library.ts:54 | PASS |
| `findByPlaceholderText` | function | yes | yes | code/core/src/test/testing-library.ts:55 | PASS |
| `findByRole` | function | yes | yes | code/core/src/test/testing-library.ts:56 | PASS |
| `findByTestId` | function | yes | yes | code/core/src/test/testing-library.ts:57 | PASS |
| `findByText` | function | yes | yes | code/core/src/test/testing-library.ts:58 | PASS |
| `findByTitle` | function | yes | yes | code/core/src/test/testing-library.ts:59 | PASS |
| `fireEvent` | const | yes | - | code/core/src/test/testing-library.ts:43 | PASS |
| `fn` | function | yes | yes | code/core/src/test/spy.ts:48 | PASS |
| `format` | function | yes | yes | code/addons/docs/src/blocks/controls/Number.tsx:22 | PASS |
| `formatDate` | function | yes | yes | code/addons/docs/src/blocks/controls/Date.tsx:26 | PASS |
| `formatTime` | function | yes | yes | code/addons/docs/src/blocks/controls/Date.tsx:34 | PASS |
| `getAllByAltText` | function | yes | yes | code/core/src/test/testing-library.ts:60 | PASS |
| `getAllByDisplayValue` | function | yes | yes | code/core/src/test/testing-library.ts:61 | PASS |
| `getAllByLabelText` | function | yes | yes | code/core/src/test/testing-library.ts:62 | PASS |
| `getAllByPlaceholderText` | function | yes | yes | code/core/src/test/testing-library.ts:63 | PASS |
| `getAllByRole` | function | yes | yes | code/core/src/test/testing-library.ts:64 | PASS |
| `getAllByTestId` | function | yes | yes | code/core/src/test/testing-library.ts:65 | PASS |
| `getAllByText` | function | yes | yes | code/core/src/test/testing-library.ts:66 | PASS |
| `getAllByTitle` | function | yes | yes | code/core/src/test/testing-library.ts:67 | PASS |
| `getByAltText` | function | yes | yes | code/core/src/test/testing-library.ts:68 | PASS |
| `getByDisplayValue` | function | yes | yes | code/core/src/test/testing-library.ts:69 | PASS |
| `getByLabelText` | function | yes | yes | code/core/src/test/testing-library.ts:70 | PASS |
| `getByPlaceholderText` | function | yes | yes | code/core/src/test/testing-library.ts:71 | PASS |
| `getByRole` | function | yes | yes | code/core/src/test/testing-library.ts:72 | PASS |
| `getByTestId` | function | yes | yes | code/core/src/test/testing-library.ts:73 | PASS |
| `getByText` | function | yes | yes | code/core/src/test/testing-library.ts:74 | PASS |
| `getByTitle` | function | yes | yes | code/core/src/test/testing-library.ts:75 | PASS |
| `getConfig` | function | yes | yes | code/core/src/test/testing-library.ts:76 | PASS |
| `getCsfFactoryAnnotations` | function | yes | yes | code/core/src/preview-api/modules/store/csf/csf-factory-utils.ts:10 | PASS |
| `getDefaultNormalizer` | function | yes | yes | code/core/src/test/testing-library.ts:77 | PASS |
| `getElementError` | function | yes | yes | code/core/src/test/testing-library.ts:78 | PASS |
| `getNodeText` | function | yes | yes | code/core/src/test/testing-library.ts:79 | PASS |
| `getPreferredColorScheme` | function | yes | - | code/core/src/theming/utils.ts:66 | PASS |
| `getQueriesForElement` | function | yes | yes | code/core/src/test/testing-library.ts:80 | PASS |
| `getRoles` | function | yes | yes | code/core/src/test/testing-library.ts:81 | PASS |
| `getStoryId` | function | yes | yes | code/addons/docs/src/blocks/blocks/Story.tsx:62 | PASS |
| `getStoryProps` | function | yes | yes | code/addons/docs/src/blocks/blocks/Story.tsx:75 | PASS |
| `getSuggestedQuery` | function | yes | yes | code/core/src/test/testing-library.ts:82 | PASS |
| `hasVitePlugins` | function | yes | yes | code/builders/builder-vite/src/utils/has-vite-plugins.ts:13 | PASS |
| `ignoreSsrWarning` | const | yes | - | code/core/src/theming/index.ts:43 | PASS |
| `inferControls` | function | yes | - | code/core/src/preview-api/modules/store/inferControls.ts:66 | PASS |
| `initializeThemeState` | function | yes | yes | code/addons/themes/src/decorators/helpers.ts:34 | PASS |
| `isInaccessible` | function | yes | yes | code/core/src/test/testing-library.ts:83 | PASS |
| `isMockFunction` | - | yes | yes | code/core/src/test/spy.ts | PASS |
| `lighten` | const | yes | - | code/core/src/theming/utils.ts:61 | PASS |
| `logDOM` | function | yes | yes | code/core/src/test/testing-library.ts:84 | PASS |
| `logRoles` | function | yes | yes | code/core/src/test/testing-library.ts:85 | PASS |
| `makeDecorator` | function | yes | - | code/core/src/preview-api/modules/addons/make-decorator.ts:44 | PASS |
| `mockChannel` | function | yes | yes | code/core/src/manager-api/lib/storybook-channel-mock.ts:3 | PASS |
| `mocked` | function | yes | yes | code/core/src/test/spy.ts:119 | PASS |
| `mocks` | - | yes | - | code/core/src/test/spy.ts | PASS |
| `normalizeArrays` | function | yes | yes | code/core/src/preview-api/modules/store/csf/normalizeArrays.ts:1 | PASS |
| `normalizeProjectAnnotations` | function | yes | yes | code/core/src/preview-api/modules/store/csf/normalizeProjectAnnotations.ts:17 | PASS |
| `normalizeStory` | function | yes | yes | code/core/src/preview-api/modules/store/csf/normalizeStory.ts:25 | PASS |
| `onMockCall` | function | yes | yes | code/core/src/test/spy.ts:35 | PASS |
| `parse` | function | yes | yes | code/addons/docs/src/blocks/controls/Number.tsx:17 | PASS |
| `parseDate` | function | yes | yes | code/addons/docs/src/blocks/controls/Date.tsx:11 | PASS |
| `parseTime` | function | yes | yes | code/addons/docs/src/blocks/controls/Date.tsx:18 | PASS |
| `pauseAnimations` | function | yes | yes | code/core/src/preview-api/modules/preview-web/render/animation-utils.ts:18 | PASS |
| `pluckThemeFromContext` | function | yes | yes | code/addons/themes/src/decorators/helpers.ts:16 | PASS |
| `prepareMeta` | function | yes | yes | code/core/src/preview-api/modules/store/csf/prepareStory.ts:171 | PASS |
| `prepareStory` | function | yes | yes | code/core/src/preview-api/modules/store/csf/prepareStory.ts:37 | PASS |
| `prettyDOM` | function | yes | yes | code/core/src/test/testing-library.ts:86 | PASS |
| `prettyFormat` | const | yes | - | code/core/src/test/testing-library.ts:111 | PASS |
| `queries` | const | yes | - | code/core/src/test/testing-library.ts:87 | PASS |
| `queryAllByAltText` | function | yes | yes | code/core/src/test/testing-library.ts:88 | PASS |
| `queryAllByAttribute` | function | yes | yes | code/core/src/test/testing-library.ts:89 | PASS |
| `queryAllByDisplayValue` | function | yes | yes | code/core/src/test/testing-library.ts:90 | PASS |
| `queryAllByLabelText` | function | yes | yes | code/core/src/test/testing-library.ts:91 | PASS |
| `queryAllByPlaceholderText` | function | yes | yes | code/core/src/test/testing-library.ts:92 | PASS |
| `queryAllByRole` | function | yes | yes | code/core/src/test/testing-library.ts:93 | PASS |
| `queryAllByTestId` | function | yes | yes | code/core/src/test/testing-library.ts:94 | PASS |
| `queryAllByText` | function | yes | yes | code/core/src/test/testing-library.ts:95 | PASS |
| `queryAllByTitle` | function | yes | yes | code/core/src/test/testing-library.ts:96 | PASS |
| `queryByAltText` | function | yes | yes | code/core/src/test/testing-library.ts:97 | PASS |
| `queryByAttribute` | function | yes | yes | code/core/src/test/testing-library.ts:98 | PASS |
| `queryByDisplayValue` | function | yes | yes | code/core/src/test/testing-library.ts:99 | PASS |
| `queryByLabelText` | function | yes | yes | code/core/src/test/testing-library.ts:100 | PASS |
| `queryByPlaceholderText` | function | yes | yes | code/core/src/test/testing-library.ts:101 | PASS |
| `queryByRole` | function | yes | yes | code/core/src/test/testing-library.ts:102 | PASS |
| `queryByTestId` | function | yes | yes | code/core/src/test/testing-library.ts:103 | PASS |
| `queryByText` | function | yes | yes | code/core/src/test/testing-library.ts:104 | PASS |
| `queryByTitle` | function | yes | yes | code/core/src/test/testing-library.ts:105 | PASS |
| `queryHelpers` | const | yes | - | code/core/src/test/testing-library.ts:106 | PASS |
| `resetAllMocks` | function | yes | yes | code/core/src/test/spy.ts:89 | PASS |
| `responsiveViewport` | const | yes | - | code/core/src/viewport/responsiveViewport.tsx:4 | PASS |
| `restoreAllMocks` | function | yes | yes | code/core/src/test/spy.ts:98 | PASS |
| `sanitizeStoryContextUpdate` | function | yes | yes | code/core/src/preview-api/modules/store/decorators.ts:30 | PASS |
| `sb` | const | yes | - | code/core/src/test/index.ts:54 | PASS |
| `screen` | const | yes | - | code/core/src/test/testing-library.ts:107 | PASS |
| `setDefaultProjectAnnotations` | function | yes | - | code/core/src/preview-api/modules/store/csf/portable-stories.ts:49 | PASS |
| `setProjectAnnotations` | function | yes | yes | code/core/src/preview-api/modules/store/csf/portable-stories.ts:73 | PASS |
| `simulateDOMContentLoaded` | function | yes | yes | code/core/src/preview-api/modules/preview-web/simulate-pageload.ts:31 | PASS |
| `simulatePageLoad` | function | yes | yes | code/core/src/preview-api/modules/preview-web/simulate-pageload.ts:83 | PASS |
| `slugs` | const | yes | - | code/addons/docs/src/blocks/blocks/Heading.tsx:15 | PASS |
| `sortStoriesV7` | function | yes | yes | code/core/src/preview-api/modules/store/sortStories.ts:37 | PASS |
| `spyOn` | function | yes | yes | code/core/src/test/spy.ts:41 | PASS |
| `srOnlyStyles` | const | yes | - | code/core/src/theming/global.ts:12 | PASS |
| `storybookTest` | function | yes | yes | code/addons/vitest/src/vitest-plugin/index.ts:164 | PASS |
| `themes` | const | yes | - | code/core/src/theming/create.ts:20 | PASS |
| `tokens` | const | yes | - | code/core/src/theming/base.ts:104 | PASS |
| `typography` | const | yes | - | code/core/src/theming/base.ts:59 | PASS |
| `uninstrumentedUserEvent` | const | yes | - | code/core/src/test/testing-library.ts:121 | PASS |
| `useArgs` | function | yes | - | code/core/src/manager-api/root.tsx:462 | PASS |
| `useCallback` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:344 | PASS |
| `useChannel` | function | yes | - | code/core/src/manager-api/root.tsx:329 | PASS |
| `useEffect` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:498 | PASS |
| `useGlobals` | function | yes | - | code/core/src/manager-api/root.tsx:481 | PASS |
| `useMemo` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:322 | PASS |
| `useOf` | function | yes | - | code/addons/docs/src/blocks/blocks/useOf.ts:18 | PASS |
| `useParameter` | function | yes | yes | code/core/src/manager-api/root.tsx:346 | PASS |
| `useReducer` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:457 | PASS |
| `useRef` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:367 | PASS |
| `useSourceProps` | function | yes | yes | code/addons/docs/src/blocks/blocks/Source.tsx:101 | PASS |
| `useState` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:418 | PASS |
| `useStoryContext` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:560 | PASS |
| `useThemeParameters` | function | yes | yes | code/addons/themes/src/decorators/helpers.ts:20 | PASS |
| `userEvent` | const | yes | - | code/core/src/test/testing-library.ts:123 | PASS |
| `userOrAutoTitle` | function | yes | - | code/core/src/preview-api/modules/store/autoTitle.ts:86 | PASS |
| `userOrAutoTitleFromSpecifier` | function | yes | - | code/core/src/preview-api/modules/store/autoTitle.ts:49 | PASS |
| `waitFor` | function | yes | - | code/core/src/test/testing-library.ts:108 | PASS |
| `waitForAnimations` | function | yes | yes | code/core/src/preview-api/modules/preview-web/render/animation-utils.ts:54 | PASS |
| `waitForElementToBeRemoved` | function | yes | yes | code/core/src/test/testing-library.ts:109 | PASS |
| `withActions` | const | yes | yes | code/core/src/actions/decorator.ts:59 | PASS |
| `withThemeByClassName` | function | yes | yes | code/addons/themes/src/decorators/class-name.decorator.tsx:19 | PASS |
| `withThemeByDataAttribute` | function | yes | yes | code/addons/themes/src/decorators/data-attribute.decorator.tsx:19 | PASS |
| `withThemeFromJSXProvider` | function | yes | yes | code/addons/themes/src/decorators/provider.decorator.tsx:23 | PASS |
| `within` | function | yes | yes | code/core/src/test/testing-library.ts:110 | PASS |
| `withoutVitePlugins` | function | yes | yes | code/builders/builder-vite/src/utils/without-vite-plugins.ts:2 | PASS |

### Coverage Summary

- **Exports Found:** 370
- **Documented:** 370 (100%)
- **Missing Documentation:** 0
- **Signature Mismatches:** 0, plus 1 graded Low or Info and counted as matching
- **Stale Documentation:** 15, documented extras included
- **Scoring Warnings:**
  - Type Coverage leaves out each name the stale-scope guard restored or the extraction recorded with no kind, such as an extraction gap (the provenance map, when one is given, gives it no kind Type Coverage reads at its file): `isMockFunction`, `mocks`
- **Borderline Calls:**
  - `Canvas` (SKILL.md:143), inventory reader: every Canvas entry takes kind interface, the floor's kindLabel (from the CSF Canvas row at references/core-api.md:375), so the doc block's props and usage forms (SKILL.md:120, SKILL.md:143, references/doc-blocks.md:31, references/doc-blocks.md:38) are recorded on interface entries; left open by: A name documented in several places is listed once per place ... and keeps one `kind` in every place; the other reading gives: kind function for the doc block entries; no gap either way, since a component form is compared by its props whatever its kind
  - `Meta` (SKILL.md:120), inventory reader: Meta keeps one kind, type (story-types.md declares `export type Meta`), so the doc block's JSX usage `<Meta of={ButtonStories} />` at SKILL.md:120 and SKILL.md:143 is recorded on entries with no usage_signature; left open by: A `type` alias carries none of them either, even one the skill writes as a function type (`type DecoratorFunction = (fn, c) => R`): only a value is called; the other reading gives: a usage_signature `<Meta of={ButtonStories} />` compared with the Meta doc block's props (no gap: of is a MetaProps member), or a Critical signature-mismatch if compared with the React type alias
  - `Meta` (references/doc-blocks.md:75), inventory reader: the Props cell `MetaProps = BaseAnnotations & { of?: ModuleExports; title?: string }` (floor gives no signature there) is left out of the Meta entry, whose one kind is type; left open by: A `type` alias carries none of them either, even one the skill writes as a function type (`type DecoratorFunction = (fn, c) => R`): only a value is called; the other reading gives: params `MetaProps = BaseAnnotations & { of?: ModuleExports; title?: string }` compared with the Meta doc block (no gap expected) or with the React Meta type alias (Critical signature-mismatch)
  - `Preview` (SKILL.md:134), inventory reader: every Preview entry takes kind class, the floor's kindLabel (from the runtime class row at references/core-api.md:107), including the React Preview type entries at SKILL.md:134 and references/story-types.md:34 and :40; left open by: A name documented in several places is listed once per place ... and keeps one `kind` in every place; the other reading gives: kind type for the React Preview entries; none writes a form, so no gap either way
  - `DocsContext` (references/doc-blocks.md:141), inventory reader: the React context row (labelled const) takes kind class, the floor's kindLabel from references/core-api.md:106; left open by: A name documented in several places is listed once per place ... and keeps one `kind` in every place; the other reading gives: kind constant; neither place writes a form, so no gap
  - `ArgTypes` (references/doc-blocks.md:85), inventory reader: the floor's signature `{ of?, include?, exclude?, sort? }` is kept on the ArgTypes entry (kind type, the floor's kindLabel), as a floor signature place has that form whatever its kind; left open by: A `type` alias carries none of them either, even one the skill writes as a function type (`type DecoratorFunction = (fn, c) => R`): only a value is called; the other reading gives: no params on a type entry, leaving the doc block's props uncompared
  - `Global` (references/core-api.md:255), inventory reader: the kindLabel `component` (and `component (internal, not importable)`, and the unlabelled doc blocks of doc-blocks.md) maps to function; left open by: each `kind` is one of `function`, `class`, `type`, `constant`, `hook`, `interface`, `method`, `struct`, `enum`, `trait`, `macro`, `adapter` or `command`; the other reading gives: kind constant; no gap either way, a component being compared by its props
  - `prettyFormat` (references/core-api.md:219), inventory reader: the kindLabel `namespace` (prettyFormat, queries, queryHelpers) maps to constant; left open by: each `kind` is one of `function`, `class`, `type`, `constant`, `hook`, `interface`, `method`, `struct`, `enum`, `trait`, `macro`, `adapter` or `command`; the other reading gives: no valid alternative kind; no form, so no gap
  - `experimental_getStatusStore` (references/core-api.md:242), inventory reader: the shared kindLabel `hook/func` is split by name: the experimental_use* names take hook, the experimental_get* names function; left open by: each `kind` is one of `function`, `class`, `type`, `constant`, `hook`, `interface`, `method`, `struct`, `enum`, `trait`, `macro`, `adapter` or `command`; the other reading gives: one kind for all four names; no form, so no gap
  - `srOnlyStyles` (references/core-api.md:263), inventory reader: the shared kindLabel `function/const` gives createGlobal and createReset function and srOnlyStyles constant; left open by: each `kind` is one of `function`, `class`, `type`, `constant`, `hook`, `interface`, `method`, `struct`, `enum`, `trait`, `macro`, `adapter` or `command`; the other reading gives: one kind for all three names; no form, so no gap
  - `default` (references/addons.md:233), inventory reader: the kindLabel `default export` maps to function (the skill says it is the storybookTest plugin factory); likewise withTheme's `HOC` maps to function and screen's `const proxy` to constant; left open by: each `kind` is one of `function`, `class`, `type`, `constant`, `hook`, `interface`, `method`, `struct`, `enum`, `trait`, `macro`, `adapter` or `command`; the other reading gives: kind constant; no form, so no gap
  - `Primary` (SKILL.md:120), inventory reader: a JSX element that passes nothing (`<Primary />`, `<Controls />`, `<Stories />` at SKILL.md:120, `<Primary />` in `render(<Primary />)` at SKILL.md:117, `<Story />` at SKILL.md:133) is read like an empty call in running text or a description cell: a mention; left open by: A name written with empty parentheses, or with only `...` or `…` between them, in running text or a description cell is a mention, not a form, whatever comes before the name (`await`, `new`, an assignment, a receiver or a module path); the other reading gives: usage forms with no props; no gap (Primary takes no props, the Controls, Stories and Story props are all optional)
  - `Wrapper` (SKILL.md:133), inventory reader: `<Wrapper><Story /></Wrapper>` in the Decorator row's description cell passes children to an element named Wrapper, a name the skill documents (references/doc-blocks.md:162), so it is a usage of that export; left open by: A function's, a method's or a class's form the skill writes as a call expression of its own name (... in running text or a description cell, only a call that passes an argument ...) ... is recorded whole in `usage_signature`; the other reading gives: no entry (a placeholder wrapper); no gap either way, Wrapper taking div props, children among them
  - `getByRole` (references/core-api.md:172), inventory reader: the skill documents the CSF Canvas as augmented with the queries (`interface Canvas extends Queries {}`), so `canvas.getByRole('button')` is a method entry, owner Canvas, beside the getByRole function entries; left open by: and so does one the skill calls through an instance or the class it documents with that member (`builder.provide(KEY, value)`, `canvas.getByRole('button')`), the class as `owner` and the call in `usage_signature`, never a usage of a same-named function; the other reading gives: no method entry (the call left as a mention); no gap expected either way
  - `getByText` (references/csf3-patterns.md:118), inventory reader: Canvas.getByText has no form outside fenced examples, so `canvas.getByText('Arg from story')` is a method entry, owner Canvas, at its example line; left open by: A call or JSX element of a name that a fenced example writes is not a place of its own when the skill also writes that name's form at a place that is no example ... and a name whose only forms are in fenced examples keeps them; the other reading gives: no entry; no gap
  - `getByRole` (references/framework-config.md:355), inventory reader: `screen.getByRole('button')` under the Per-test-file usage heading calls @testing-library/react's screen, which the block imports; the skill does not document screen with a getByRole member, so no method entry; left open by: and so does one the skill calls through an instance or the class it documents with that member (`builder.provide(KEY, value)`, `canvas.getByRole('button')`), the class as `owner` and the call in `usage_signature`, never a usage of a same-named function; the other reading gives: a method entry getByRole, owner screen, usage `screen.getByRole('button')`; no gap expected
  - `expect` (references/framework-config.md:355), inventory reader: `expect(screen.getByRole('button'))` under the Per-test-file usage heading calls the expect the block imports from 'vitest', not storybook/test's, so it gives no expect entry; likewise third-party calls such as `render(<Primary />)` (SKILL.md:117), `defineConfig(...)` (references/addons.md:211, references/framework-config.md:334), `test(...)` and `useContext(...)` give no entries; left open by: A name the skill documents is one that a place writes a form, `methods`, `properties` or `fields` of, or writes in a heading that opens with it, an export table's first cell or a fenced declaration of it; the other reading gives: entries for those calls: a usage of storybook/test's expect (a const left uncompared, no gap), and names with no source declaration (stale-name gaps)
  - `expect` (SKILL.md:105), inventory reader: expect (kind constant) is an assertion function, so `expect(args.onClick)` in running text is a call expression recorded in usage_signature; left open by: A `const` whose value is a function ... carries the function form the skill writes for it as `params` ... and `return_type`, whatever its kind ..., wherever the skill writes it, a description cell included, except a call expression of its name, which is recorded as a function's is (above); the other reading gives: a data constant's mention, no form; no gap either way
  - `simulateDOMContentLoaded` (references/core-api.md:148), inventory reader: the Signature column is not a description cell, so `simulateDOMContentLoaded()` written there is a form taking no parameters: params ""; left open by: A name written with empty parentheses, or with only `...` or `…` between them, in running text or a description cell is a mention, not a form; the other reading gives: a mention with no params, nothing compared; with params "" a required source parameter would be a Critical signature-mismatch
  - `Primary` (references/doc-blocks.md:33), inventory reader: the Props (simplified) cell `none (FC with no props)` documents that the block takes no props: params "" with the column's partial label; left open by: a function or method carries `params` (`""` or `[]` when it takes none ...) and `return_type` as the skill documents them, and leaves a key out when the skill documents nothing for it; the other reading gives: no params key, so nothing compared
  - `Canvas` (references/doc-blocks.md:38), inventory reader: the Canvas props table's entry is at the caption paragraph at line 38, which writes `<Canvas>` and is nearer than the heading at line 36; left open by: its entry, whatever its kind, gives as `at` the nearest heading or caption above the table that writes the name; the other reading gives: at references/doc-blocks.md:36; the same form, so no gap
  - `Source` (references/doc-blocks.md:90), inventory reader: the Source props table's entry is at the caption at line 90, which writes `Source` (the pure Source component its SourceCodeProps come from), nearer than the heading at line 88; left open by: its entry, whatever its kind, gives as `at` the nearest heading or caption above the table that writes the name; the other reading gives: at references/doc-blocks.md:88; the same form, so no gap
  - `getByRole` (references/core-api.md:178), inventory reader: the header `Signature (each name in the row)` holds no partial word in its parentheses, so the 20 query rows give full forms, each name in a row getting the row's whole signature; left open by: a label in a table's column header, such as `Props (simplified)`, labels each of its rows ... but only as the whole header, `Key params`, or in parentheses after its word, as inventory-floor.json reads one; the other reading gives: partial forms, where a left-out optional parameter would be Info rather than Critical
  - `Canvas` (SKILL.md:143), inventory reader: the Key API Summary rows (fn, composeStories, withThemeByClassName, create, Canvas) are full forms; left open by: a label in a table's column header ... but only as the whole header, `Key params`, or in parentheses after its word, as inventory-floor.json reads one, so `Purpose and key params` labels none; the other reading gives: partial forms; no gap either way for these rows
  - `ReactParameters` (references/story-types.md:345), inventory reader: the skill says @storybook/react does not re-export ReactParameters, so it gets no entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: a type entry with fields `react?: { rsc?: boolean; rootOptions?: RootOptions }`, which a members check could flag as not exported
  - `ProjectAnnotations` (references/core-api.md:378), inventory reader: the sentences at references/core-api.md:378 and references/story-types.md:43 write fields of ProjectAnnotations, so it is documented, with fields entries at both places; BaseAnnotations, named only as where other types' fields come from, gets none; left open by: A name the skill documents is one that a place writes a form, `methods`, `properties` or `fields` of; the other reading gives: type mentions only, no ProjectAnnotations entry; or a BaseAnnotations entry with fields
  - `Selection` (references/core-api.md:151), inventory reader: interfaces a cell writes with their members (Selection and SelectionSpecifier at references/core-api.md:151, HighlightParameters at references/core-api.md:337, ReactTypes at references/story-types.md:345) are documented and get entries with fields; left open by: A name the skill documents is one that a place writes a form, `methods`, `properties` or `fields` of; the other reading gives: mentions in a description cell, no entries
  - `composeStories` (references/core-api.md:102), inventory reader: references/core-api.md:101-103 describe core's renderer-agnostic composeStory, composeStories and setProjectAnnotations in words only and cite portable-stories.ts in core, while the React forms (SKILL.md:117, SKILL.md:139, references/story-types.md:206-219) cite the renderer's portable-stories.tsx and the skill presents them as different exports: no pair is compared; left open by: A judge without the surface (coverage-check.md §1's reader) counts two declarations only when the two forms' own citations name two different files and the skill presents the forms as different things (another owner, module or import path); the other reading gives: a split-body mismatch: core's required globalConfig against the React optional projectAnnotations, and core composeStory's five parameters against the React four
  - `definePreview` (references/story-types.md:351), inventory reader: the fenced example call `const preview = definePreview({ /* config */ })` is definePreview's only form, so it is the entry, and the export table's first cell at references/core-api.md:19 gives none; left open by: of several such places of a name the skill documents and no other place gives an entry, only a heading that opens with the name, an export table's first cell or a fenced declaration of it gives one, the first of them alone; the other reading gives: an entry with no form at references/core-api.md:19 instead; no gap
  - `definePreviewAddon` (references/addons.md:184), inventory reader: the fenced `export default definePreviewAddon({})` calls a storybook core function with no other place, so it keeps that usage (the `export default` prefix dropped); storybookTest at references/addons.md:212 likewise; left open by: A call or JSX element of a name that a fenced example writes is not a place of its own when the skill also writes that name's form at a place that is no example ... and a name whose only forms are in fenced examples keeps them; the other reading gives: no entry, treated like a third-party call; or a stale-name gap if the source surface does not record it
  - `spyOn` (references/core-api.md:56), inventory reader: the three vitest overload forms written in the spyOn cell give three entries; left open by: and once per form at a place that writes several of its forms (two overloads in one row), each entry with that place as its `at`; the other reading gives: no params (the floor gives no signature there), nothing compared
  - `Docs` (references/doc-blocks.md:131), inventory reader: the cell writes one parameter list twice (`{ context, docsParameter }: DocsProps<TRenderer>` and the same list in the full `Docs<...>(...)` signature), so one entry; left open by: and once per form at a place that writes several of its forms (two overloads in one row), each entry with that place as its `at`; the other reading gives: two identical entries; no gap
  - `Story` (references/doc-blocks.md:32), inventory reader: params are the code span `{ of?, meta?, inline?, height?, autoplay? }` under Props (simplified); the internal `__forceInitialArgs?` and `__primary?` named after it are left out; left open by: An entry whose signature the skill labels partial ... carries `signature_form: "partial"`; the other reading gives: those two props added; no gap either way under the partial label
  - `Unstyled` (references/doc-blocks.md:115), inventory reader: a cell that writes only a props type (`React.DetailedHTMLProps<...>` for Unstyled, `FC<BooleanProps>` and the like for the control components) or describes props in prose (Markdown, PureArgsTable) writes no parameter list, so no params; left open by: a function or method carries `params` ... and `return_type` as the skill documents them, and leaves a key out when the skill documents nothing for it; the other reading gives: params such as `props: BooleanProps`, compared by props; no gap expected
  - `StrictArgs` (references/story-types.md:188), inventory reader: the heading at line 188 (opening with a list of code spans that holds StrictArgs) and the fenced `interface StrictArgs { [name: string]: unknown }` at line 193 write no form; the first, line 188, gives the entry; left open by: of several such places of a name the skill documents and no other place gives an entry, only a heading that opens with the name, an export table's first cell or a fenced declaration of it gives one, the first of them alone; the other reading gives: the entry at references/story-types.md:193; no gap
  - `withActions` (references/core-api.md:324), inventory reader: withActions, marked `@deprecated Will be removed in Storybook v10` yet documented as an export of 10.3.5, keeps its function form `(storyFn: PartialStoryFn<T>) => T['storyResult']`; left open by: A form marked only deprecated, and still present in the covered version, stays a form; the other reading gives: a removed form, no params compared
  - `createEvent` (references/core-api.md:208), inventory reader: the per-event member form written for every event name, illustrated by `createEvent.click`, gives a method entry click, owner createEvent; the callable form gives createEvent's params and return_type; left open by: A method a place writes with a form of its own (a class body, a methods list, a row's cell, running text) gets a `method` entry there with that form; the other reading gives: no click method entry; no gap
  - `start` (references/framework-config.md:165), inventory reader: start and build take the arrow's destructured lists `{ startTime, options, router, server }` and `{ options }` as params; the typed lists in the comment below them are not forms; left open by: A comment in a fenced block is no place of its own and states no form or return type; the other reading gives: typed params from the comment; no gap expected
  - `afterEach` (references/addons.md:63), inventory reader: the `AfterEach<any>` hook's arrow form `({ id, reporting, parameters, globals, viewMode }) => Awaitable<void>` in the Value/Shape cell gives params and return_type on the function entry; left open by: A `const` whose value is a function (annotated with a function type, ...) carries the function form the skill writes for it as `params` ... and `return_type`; the other reading gives: no params, the cell read as a value shape
  - `Meta` (SKILL.md:131), inventory reader: the fenced `type Meta<TCmpOrArgs = Args>;`, `type StoryObj<...>;` and `type Preview = ...;` at SKILL.md:175-177 write no form, so they give no entries; left open by: A place that writes a name but no form of it, and no `methods`, `properties` or `fields` its entry would carry ... gives it no entry when another place gives the name one, unless `inventory-floor.json` gives that place; the other reading gives: entries with no form at SKILL.md:175-177; no gap
  - `Primary` (SKILL.md:143), inventory reader: `render(<Primary />)` at references/framework-config.md:354 renders the Primary that its block destructures from composeStories beside the undocumented Clicked, so it is the reader's own code and gives no entry; left open by: A function or class an example defines is the reader's own code, not a form of a same-named export, only at a place `inventory-floor.json` gives no `signature` and only when its fenced block also defines names the skill does not document as exports; the other reading gives: a usage `<Primary />` of the doc block; no gap (it takes no props)
- **Scoped Out by the Brief:** `A` (code/core/src/components/components/typography/elements/A.tsx:7), `AbstractToolbar` (code/core/src/components/components/Toolbar/Toolbar.tsx:15), `ActionBar` (code/core/src/components/components/ActionBar/ActionBar.tsx:89), `ActionItem` (code/core/src/components/components/ActionBar/ActionBar.tsx:72), `ActionList` (code/core/src/components/components/ActionList/ActionList.tsx:222), `AddonPanel` (code/core/src/components/components/addon-panel/addon-panel.tsx:36), `AngularMeta` (code/frameworks/angular/src/client/preview.ts:150), `AngularOptions` (code/frameworks/angular/src/types.ts:47), `AngularParameters` (code/frameworks/angular/src/client/types.ts:45), `AngularPreview` (code/frameworks/angular/src/client/preview.ts:81), `AngularRenderer` (code/frameworks/angular/src/client/types.ts:40), `AngularStory` (code/frameworks/angular/src/client/preview.ts:254), `BabelFileClass` (code/core/src/babel/index.ts:43), `BadMetaError` (code/core/src/csf-tools/CsfFile.ts:246), `Badge` (code/core/src/components/components/Badge/Badge.tsx:88), `Bar` (code/core/src/components/components/Bar/Bar.tsx:52), `BarProps` (code/core/src/components/components/Bar/Bar.tsx:7), `BaseLocationProvider` (code/core/src/router/router.tsx:144), `Blockquote` (code/core/src/components/components/typography/elements/Blockquote.tsx:6), `BuildIndexOptions` (code/core/src/core-server/build-index.ts:10), `BuildStaticStandaloneOptions` (code/core/src/core-server/build-static.ts:31), `Button` (code/core/src/components/components/Button/Button.tsx:53), `ButtonProps` (code/core/src/components/components/Button/Button.tsx:14), `CLI_COLORS` (code/core/src/node-logger/logger/colors.ts:3), `CacheEntry` (code/core/src/telemetry/event-cache.ts:12), `Card` (code/core/src/components/components/Card/Card.tsx:98), `Channel` (code/core/src/channels/main.ts:22), `ChannelEvent` (code/core/src/channels/types.ts:18), `ChannelHandler` (code/core/src/channels/types.ts:11), `ChannelLike` (code/core/src/channels/types.ts:36), `ChannelTransport` (code/core/src/channels/types.ts:13), `ClipboardCode` (code/core/src/components/components/clipboard/ClipboardCode.tsx:24), `Code` (code/core/src/components/components/typography/elements/Code.tsx:42), `Collapsible` (code/core/src/components/components/Collapsible/Collapsible.tsx:31), `ComponentArgTypesData` (code/core/src/core-server/utils/get-dummy-args-from-argtypes.ts:8), `ConfigFile` (code/core/src/csf-tools/ConfigFile.ts:140), `ConsoleLogger` (code/core/src/node-logger/logger/console.ts:340), `Context` (code/core/src/telemetry/types.ts:106), `CsfFile` (code/core/src/csf-tools/CsfFile.ts:280), `CsfOptions` (code/core/src/csf-tools/CsfFile.ts:200), `DEEPLY_EQUAL` (code/core/src/router/utils.ts:43), `DL` (code/core/src/components/components/typography/elements/DL.tsx:6), `Dependency` (code/core/src/telemetry/types.ts:48), `Div` (code/core/src/components/components/typography/elements/Div.tsx:5), `DocumentWrapper` (code/core/src/components/components/typography/DocumentWrapper.tsx:3), `EmptyTabContent` (code/core/src/components/components/Tabs/EmptyTabContent.tsx:47), `EnrichCsfOptions` (code/core/src/csf-tools/enrichCsf.ts:6), `ErrorCollector` (code/core/src/telemetry/error-collector.ts:13), `ErrorFormatter` (code/core/src/components/components/ErrorFormatter/ErrorFormatter.tsx:29), `EventType` (code/core/src/telemetry/types.ts:9), `FlexBar` (code/core/src/components/components/Bar/Bar.tsx:129), `Form` (code/core/src/components/components/Form/Form.tsx:11), `GenerateStoryOptions` (code/core/src/core-server/utils/generate-story.ts:21), `GenerateStoryResult` (code/core/src/core-server/utils/generate-story.ts:11), `H1` (code/core/src/components/components/typography/elements/H1.tsx:6), `H2` (code/core/src/components/components/typography/elements/H2.tsx:6), `H3` (code/core/src/components/components/typography/elements/H3.tsx:6), `H4` (code/core/src/components/components/typography/elements/H4.tsx:6), `H5` (code/core/src/components/components/typography/elements/H5.tsx:6), `H6` (code/core/src/components/components/typography/elements/H6.tsx:6), `HEARTBEAT_INTERVAL` (code/core/src/channels/websocket/index.ts:20), `HEARTBEAT_MAX_LATENCY` (code/core/src/channels/websocket/index.ts:21), `HR` (code/core/src/components/components/typography/elements/HR.tsx:3), `IErrorWithStdErrAndStdOut` (code/core/src/telemetry/sanitize.ts:4), `IStory` (code/frameworks/angular/src/client/types.ts:31), `IconButton` (code/core/src/components/components/Button/Button.tsx:327), `Img` (code/core/src/components/components/typography/elements/Img.tsx:3), `InitPayload` (code/core/src/telemetry/types.ts:131), `LI` (code/core/src/components/components/typography/elements/LI.tsx:6), `Link` (code/core/src/components/components/typography/link/link.tsx:198), `LinkProps` (code/core/src/router/types.ts:23), `ListItem` (code/core/src/components/components/tooltip/ListItem.tsx:249), `Listener` (code/core/src/channels/types.ts:24), `Location` (code/core/src/router/router.tsx:81), `LocationProvider` (code/core/src/router/router.tsx:143), `LogLevel` (code/core/src/node-logger/logger/logger.ts:46), `Match` (code/core/src/router/router.tsx:141), `MemoryRouter` (code/core/src/router/router.tsx:145), `MixedFactoryError` (code/core/src/csf-tools/CsfFile.ts:234), `Modal` (code/core/src/components/components/Modal/Modal.tsx:242), `ModalDecorator` (code/core/src/components/components/Modal/Modal.tsx:248), `MultipleMetaError` (code/core/src/csf-tools/CsfFile.ts:222), `NavigateFunction` (code/core/src/router/types.ts:14), `NavigateOptions` (code/core/src/router/types.ts:12), `NoMetaError` (code/core/src/csf-tools/CsfFile.ts:210), `OL` (code/core/src/components/components/typography/elements/OL.tsx:16), `Other` (code/core/src/router/types.ts:7), `P` (code/core/src/components/components/typography/elements/P.tsx:6), `Payload` (code/core/src/telemetry/types.ts:102), `Placeholder` (code/core/src/components/components/placeholder/placeholder.tsx:22), `Popover` (code/core/src/components/components/Popover/Popover.tsx:77), `PopoverProps` (code/core/src/components/components/Popover/Popover.tsx:9), `PopoverProvider` (code/core/src/components/components/Popover/PopoverProvider.tsx:63), `PopoverProviderProps` (code/core/src/components/components/Popover/PopoverProvider.tsx:13), `PopperPlacement` (code/core/src/components/components/shared/overlayHelpers.tsx:22), `PostMessageTransport` (code/core/src/channels/postmessage/index.ts:29), `Pre` (code/core/src/components/components/typography/elements/Pre.tsx:6), `PreactRenderer` (code/renderers/preact/src/types.ts:14), `ProgressSpinner` (code/core/src/components/components/ProgressSpinner/ProgressSpinner.tsx:66), `RenderData` (code/core/src/router/types.ts:21), `ResetWrapper` (code/core/src/components/components/typography/ResetWrapper.tsx:12), `Route` (code/core/src/router/router.tsx:141), `RouterData` (code/core/src/router/types.ts:16), `ScrollArea` (code/core/src/components/components/ScrollArea/ScrollArea.tsx:95), `Select` (code/core/src/components/components/Select/Select.tsx:201), `Separator` (code/core/src/components/components/Bar/Separator.tsx:9), `Spaced` (code/core/src/components/components/spaced/Spaced.tsx:63), `Span` (code/core/src/components/components/typography/elements/Span.tsx:6), `SpinnerInstance` (code/core/src/node-logger/prompts/prompt-provider-base.ts:46), `StatelessTab` (code/core/src/components/components/Tabs/StatelessTab.tsx:57), `StatelessTabList` (code/core/src/components/components/Tabs/StatelessTabList.tsx:66), `StatelessTabListProps` (code/core/src/components/components/Tabs/StatelessTabList.tsx:62), `StatelessTabPanel` (code/core/src/components/components/Tabs/StatelessTabPanel.tsx:30), `StatelessTabPanelProps` (code/core/src/components/components/Tabs/StatelessTabPanel.tsx:9), `StatelessTabProps` (code/core/src/components/components/Tabs/StatelessTab.tsx:7), `StatelessTabsView` (code/core/src/components/components/Tabs/StatelessTabsView.tsx:31), `StatelessTabsViewProps` (code/core/src/components/components/Tabs/StatelessTabsView.tsx:27), `StaticMeta` (code/core/src/csf-tools/CsfFile.ts:258), `StaticStory` (code/core/src/csf-tools/CsfFile.ts:265), `StoryData` (code/core/src/router/utils.ts:9), `StoryIndexGenerator` (code/core/src/core-server/utils/StoryIndexGenerator.ts:101), `StoryTest` (code/core/src/csf-tools/CsfFile.ts:271), `StorybookAddon` (code/core/src/telemetry/types.ts:53), `StorybookBuilderOptions` (code/frameworks/angular/src/builders/build-storybook/index.ts:38), `StorybookBuilderOutput` (code/frameworks/angular/src/builders/build-storybook/index.ts:68), `StorybookIcon` (code/core/src/components/brand/StorybookIcon.tsx:3), `StorybookLogo` (code/core/src/components/brand/StorybookLogo.tsx:7), `StorybookMetadata` (code/core/src/telemetry/types.ts:57), `StyledConsoleLogger` (code/core/src/node-logger/logger/console.ts:340), `SvelteRenderer` (code/renderers/svelte/src/types.ts:11), `SyntaxHighlighter` (code/core/src/components/components/syntaxhighlighter/lazy-syntaxhighlighter.tsx:52), `SyntaxHighlighterFormatTypes` (code/core/src/components/components/syntaxhighlighter/syntaxhighlighter-types.ts:24), `SyntaxHighlighterProps` (code/core/src/components/components/syntaxhighlighter/syntaxhighlighter-types.ts:47), `SyntaxHighlighterRendererProps` (code/core/src/components/components/syntaxhighlighter/syntaxhighlighter-types.ts:5), `TT` (code/core/src/components/components/typography/elements/TT.tsx:5), `TabBar` (code/core/src/components/components/Tabs/Tabs.tsx:61), `TabButton` (code/core/src/components/components/Tabs/Button.tsx:139), `TabList` (code/core/src/components/components/Tabs/TabList.tsx:150), `TabListProps` (code/core/src/components/components/Tabs/TabList.tsx:146), `TabPanel` (code/core/src/components/components/Tabs/TabPanel.tsx:34), `TabPanelProps` (code/core/src/components/components/Tabs/TabPanel.tsx:12), `TabProps` (code/core/src/components/components/Tabs/TabsView.tsx:15), `TabWrapper` (code/core/src/components/components/Tabs/Tabs.tsx:120), `Table` (code/core/src/components/components/typography/elements/Table.tsx:6), `Tabs` (code/core/src/components/components/Tabs/Tabs.tsx:188), `TabsState` (code/core/src/components/components/Tabs/Tabs.tsx:287), `TabsView` (code/core/src/components/components/Tabs/TabsView.tsx:106), `TabsViewProps` (code/core/src/components/components/Tabs/TabsView.tsx:64), `TaskLogInstance` (code/core/src/node-logger/prompts/prompt-provider-base.ts:54), `TelemetryData` (code/core/src/telemetry/types.ts:119), `TelemetryEvent` (code/core/src/telemetry/types.ts:125), `ToggleButton` (code/core/src/components/components/ToggleButton/ToggleButton.tsx:16), `Toolbar` (code/core/src/components/components/Toolbar/Toolbar.tsx:36), `Tooltip` (code/core/src/components/components/tooltip/Tooltip.tsx:7), `TooltipLinkList` (code/core/src/components/components/tooltip/TooltipLinkList.tsx:70), `TooltipLinkListLink` (code/core/src/components/components/tooltip/TooltipLinkList.tsx:39), `TooltipMessage` (code/core/src/components/components/tooltip/TooltipMessage.tsx:47), `TooltipNote` (code/core/src/components/components/tooltip/TooltipNote.tsx:23), `TooltipNoteProps` (code/core/src/components/components/tooltip/TooltipNote.tsx:19), `TooltipProps` (code/core/src/components/components/tooltip/Tooltip.tsx:5), `TooltipProvider` (code/core/src/components/components/tooltip/TooltipProvider.tsx:108), `TooltipProviderProps` (code/core/src/components/components/tooltip/TooltipProvider.tsx:14), `TransformComponentType` (code/frameworks/angular/src/client/public-types.ts:56), `UL` (code/core/src/components/components/typography/elements/UL.tsx:16), `WebComponentsMeta` (code/renderers/web-components/src/preview.ts:160), `WebComponentsPreview` (code/renderers/web-components/src/preview.ts:85), `WebComponentsRenderer` (code/renderers/web-components/src/types.ts:14), `WebComponentsStory` (code/renderers/web-components/src/preview.ts:264), `WebComponentsTypes` (code/renderers/web-components/src/types.ts:24), `WebsocketTransport` (code/core/src/channels/websocket/index.ts:23), `WithTooltip` (code/core/src/components/components/tooltip/lazy-WithTooltip.tsx:8), `WithTooltipPure` (code/core/src/components/components/tooltip/lazy-WithTooltip.tsx:18), `Zoom` (code/core/src/components/components/Zoom/Zoom.tsx:4), `addToGlobalContext` (code/core/src/telemetry/telemetry.ts:26), `applicationConfig` (code/frameworks/angular/src/client/decorators.ts:37), `argsToTemplate` (code/frameworks/angular/src/client/argsToTemplate.ts:59), `babelParseExpression` (code/core/src/babel/babelParse.ts:52), `babelParseFile` (code/core/src/csf-tools/CsfFile.ts:1062), `babelPrint` (code/core/src/babel/babelParse.ts:42), `buildArgsParam` (code/core/src/router/utils.ts:186), `buildDevStandalone` (code/core/src/core-server/build-dev.ts:44), `buildIndex` (code/core/src/core-server/build-index.ts:12), `buildIndexStandalone` (code/core/src/core-server/build-index.ts:39), `buildStaticStandalone` (code/core/src/core-server/build-static.ts:35), `canUpdateVitestConfigFile` (code/core/src/babel/vitest-config-helpers.ts:159), `canUpdateVitestWorkspaceFile` (code/core/src/babel/vitest-config-helpers.ts:204), `cleanPaths` (code/core/src/telemetry/sanitize.ts:24), `codeCommon` (code/core/src/components/components/typography/lib/common.tsx:22), `colors` (code/core/src/node-logger/index.ts:57), `componentTransform` (code/core/src/csf-tools/vitest-plugin/component-transformer.ts:285), `componentWrapperDecorator` (code/frameworks/angular/src/client/decorators.ts:60), `components` (code/core/src/components/index.ts:133), `computeStorybookMetadata` (code/core/src/telemetry/storybook-metadata.ts:105), `convertToReactAriaPlacement` (code/core/src/components/components/shared/overlayHelpers.tsx:24), `createBrowserChannel` (code/core/src/channels/index.ts:32), `createCopyToClipboardFunction` (code/core/src/components/components/syntaxhighlighter/clipboard.ts:26), `createHyperlink` (code/core/src/node-logger/wrap-utils.ts:155), `createReactiveProps` (code/renderers/svelte/static/createReactiveProps.svelte.js:10), `deepDiff` (code/core/src/router/utils.ts:44), `deepMerge` (code/frameworks/angular/src/server/framework-preset-angular-cli.ts:95), `enrichCsf` (code/core/src/csf-tools/enrichCsf.ts:144), `enrichCsfMeta` (code/core/src/csf-tools/enrichCsf.ts:129), `enrichCsfStory` (code/core/src/csf-tools/enrichCsf.ts:12), `experimental_loadStorybook` (code/core/src/core-server/load.ts:18), `extractDescription` (code/core/src/csf-tools/enrichCsf.ts:158), `extractSource` (code/core/src/csf-tools/enrichCsf.ts:152), `formatConfig` (code/core/src/csf-tools/ConfigFile.ts:1165), `formatCsf` (code/core/src/csf-tools/CsfFile.ts:1083), `framework` (code/core/src/core-server/presets/common-override-preset.ts:5), `generate` (code/core/src/babel/index.ts:38), `generateStoryFile` (code/core/src/core-server/utils/generate-story.ts:64), `getConfigObjectFromMergeArg` (code/core/src/babel/vitest-config-helpers.ts:49), `getCustomElements` (code/renderers/web-components/src/framework-api.ts:37), `getEffectiveMergeConfigCall` (code/core/src/babel/vitest-config-helpers.ts:78), `getErrorLevel` (code/core/src/core-server/withTelemetry.ts:40), `getLastEvents` (code/core/src/telemetry/event-cache.ts:41), `getMatch` (code/core/src/router/utils.ts:233), `getPrecedingUpgrade` (code/core/src/telemetry/event-cache.ts:68), `getServerPort` (code/core/src/core-server/utils/server-address.ts:34), `getSessionId` (code/core/src/telemetry/session-id.ts:18), `getStoryHref` (code/core/src/components/components/utils/getStoryHref.ts:15), `getStorySortParameter` (code/core/src/csf-tools/getStorySortParameter.ts:96), `getStorybookMetadata` (code/core/src/telemetry/storybook-metadata.ts:312), `getTargetConfigObject` (code/core/src/babel/vitest-config-helpers.ts:118), `hrefTo` (code/addons/links/src/utils.ts:39), `interleaveSeparators` (code/core/src/components/components/Bar/Separator.tsx:29), `isCsfFactoryPreview` (code/core/src/csf-tools/ConfigFile.ts:1187), `isDefineConfigLike` (code/core/src/babel/vitest-config-helpers.ts:35), `isExampleStoryId` (code/core/src/telemetry/index.ts:26), `isImportedDefineConfigLikeIdentifier` (code/core/src/babel/vitest-config-helpers.ts:18), `isModuleMock` (code/core/src/csf-tools/CsfFile.ts:116), `isTelemetryEnabled` (code/core/src/core-server/withTelemetry.ts:157), `isValidComponent` (code/renderers/web-components/src/framework-api.ts:3), `isValidMetaData` (code/renderers/web-components/src/framework-api.ts:13), `isValidPreviewPath` (code/core/src/csf-tools/CsfFile.ts:43), `linkTo` (code/addons/links/src/utils.ts:61), `loadConfig` (code/core/src/csf-tools/ConfigFile.ts:1160), `loadCsf` (code/core/src/csf-tools/CsfFile.ts:1077), `logTracker` (code/core/src/node-logger/logger/log-tracker.ts:95), `mapStaticDir` (code/core/src/core-server/utils/server-statics.ts:198), `metaFrameworks` (code/core/src/telemetry/storybook-metadata.ts:33), `moduleMetadata` (code/frameworks/angular/src/client/decorators.ts:11), `nameSpaceClassNames` (code/core/src/components/components/typography/DocumentFormatting.tsx:1), `navigate` (code/addons/links/src/utils.ts:36), `oneWayHash` (code/core/src/telemetry/one-way-hash.ts:4), `parsePath` (code/core/src/router/utils.ts:17), `parserOptions` (code/core/src/babel/babelParse.ts:21), `printConfig` (code/core/src/csf-tools/ConfigFile.ts:1169), `printCsf` (code/core/src/csf-tools/CsfFile.ts:1096), `prompt` (code/core/src/node-logger/prompts/index.ts:5), `protectUrls` (code/core/src/node-logger/wrap-utils.ts:70), `queryFromLocation` (code/core/src/router/utils.ts:222), `readConfig` (code/core/src/csf-tools/ConfigFile.ts:1173), `readCsf` (code/core/src/csf-tools/CsfFile.ts:1100), `removeAnsiEscapeCodes` (code/core/src/telemetry/sanitize.ts:15), `resetComponents` (code/core/src/components/index.ts:142), `resolveExpression` (code/core/src/babel/expression-resolver.ts:22), `runNgcc` (code/frameworks/angular/src/server/framework-preset-angular-ivy.ts:37), `sanitizeAddonName` (code/core/src/telemetry/storybook-metadata.ts:50), `sanitizeError` (code/core/src/telemetry/sanitize.ts:64), `sendTelemetryError` (code/core/src/core-server/withTelemetry.ts:91), `setCustomElements` (code/renderers/web-components/src/framework-api.ts:29), `setCustomElementsManifest` (code/renderers/web-components/src/framework-api.ts:33), `stories` (code/core/src/core-server/presets/common-override-preset.ts:18), `stringifyQuery` (code/core/src/router/utils.ts:226), `telemetry` (code/core/src/telemetry/index.ts:31), `traverse` (code/core/src/babel/index.ts:39), `typescript` (code/core/src/core-server/presets/common-override-preset.ts:25), `unwrapTSExpression` (code/core/src/babel/expression-resolver.ts:4), `useNavigate` (code/core/src/router/router.tsx:45), `useTabsState` (code/core/src/components/components/Tabs/TabsView.tsx:30), `vitestTransform` (code/core/src/csf-tools/vitest-plugin/transformer.ts:108), `webpackFinal` (code/frameworks/angular/src/server/framework-preset-angular-cli.ts:15), `withLinks` (code/addons/links/src/utils.ts:110), `withReset` (code/core/src/components/components/typography/lib/common.tsx:36), `withTelemetry` (code/core/src/core-server/withTelemetry.ts:161), `writeConfig` (code/core/src/csf-tools/ConfigFile.ts:1178), `writeCsf` (code/core/src/csf-tools/CsfFile.ts:1105)
- **Extraction Gaps:** `ARGTYPES_INFO_REQUEST` (code/core/src/core-events/index.ts:167), `ARGTYPES_INFO_RESPONSE` (code/core/src/core-events/index.ts:168), `BabelFile` (not located), `CHANNEL_CREATED` (code/core/src/core-events/index.ts:112), `CHANNEL_WS_DISCONNECT` (code/core/src/core-events/index.ts:111), `CONFIG_ERROR` (code/core/src/core-events/index.ts:113), `CREATE_NEW_STORYFILE_REQUEST` (code/core/src/core-events/index.ts:114), `CREATE_NEW_STORYFILE_RESPONSE` (code/core/src/core-events/index.ts:115), `CURRENT_STORY_WAS_SET` (code/core/src/core-events/index.ts:116), `DOCS_PREPARED` (code/core/src/core-events/index.ts:117), `DOCS_RENDERED` (code/core/src/core-events/index.ts:118), `FILE_COMPONENT_SEARCH_REQUEST` (code/core/src/core-events/index.ts:119), `FILE_COMPONENT_SEARCH_RESPONSE` (code/core/src/core-events/index.ts:120), `FORCE_REMOUNT` (code/core/src/core-events/index.ts:122), `FORCE_RE_RENDER` (code/core/src/core-events/index.ts:121), `GHOST_STORIES_REQUEST` (code/core/src/core-events/index.ts:169), `GHOST_STORIES_RESPONSE` (code/core/src/core-events/index.ts:170), `GLOBALS_UPDATED` (code/core/src/core-events/index.ts:123), `GeneratorOptions` (not located), `MANAGER_INERT_ATTRIBUTE_CHANGED` (code/core/src/core-events/index.ts:173), `NAVIGATE_URL` (code/core/src/core-events/index.ts:124), `NodePath` (not located), `OPEN_IN_EDITOR_REQUEST` (code/core/src/core-events/index.ts:171), `OPEN_IN_EDITOR_RESPONSE` (code/core/src/core-events/index.ts:172), `PLAY_FUNCTION_THREW_EXCEPTION` (code/core/src/core-events/index.ts:125), `PRELOAD_ENTRIES` (code/core/src/core-events/index.ts:127), `PREVIEW_BUILDER_PROGRESS` (code/core/src/core-events/index.ts:129), `PREVIEW_INITIALIZED` (code/core/src/core-events/index.ts:128), `PREVIEW_KEYDOWN` (code/core/src/core-events/index.ts:130), `REGISTER_SUBSCRIPTION` (code/core/src/core-events/index.ts:131), `REQUEST_WHATS_NEW_DATA` (code/core/src/core-events/index.ts:160), `RESET_STORY_ARGS` (code/core/src/core-events/index.ts:132), `RESULT_WHATS_NEW_DATA` (code/core/src/core-events/index.ts:161), `SAVE_STORY_REQUEST` (code/core/src/core-events/index.ts:165), `SAVE_STORY_RESPONSE` (code/core/src/core-events/index.ts:166), `SELECT_STORY` (code/core/src/core-events/index.ts:133), `SET_CONFIG` (code/core/src/core-events/index.ts:134), `SET_CURRENT_STORY` (code/core/src/core-events/index.ts:135), `SET_FILTER` (code/core/src/core-events/index.ts:136), `SET_GLOBALS` (code/core/src/core-events/index.ts:137), `SET_INDEX` (code/core/src/core-events/index.ts:138), `SET_STORIES` (code/core/src/core-events/index.ts:139), `SET_WHATS_NEW_CACHE` (code/core/src/core-events/index.ts:162), `SHARED_STATE_CHANGED` (code/core/src/core-events/index.ts:140), `SHARED_STATE_SET` (code/core/src/core-events/index.ts:141), `SHARE_ISOLATE_MODE` (code/core/src/core-events/index.ts:175), `SHARE_POPOVER_OPENED` (code/core/src/core-events/index.ts:176), `SHARE_STORY_LINK` (code/core/src/core-events/index.ts:174), `STORIES_COLLAPSE_ALL` (code/core/src/core-events/index.ts:142), `STORIES_EXPAND_ALL` (code/core/src/core-events/index.ts:143), `STORY_ARGS_UPDATED` (code/core/src/core-events/index.ts:144), `STORY_CHANGED` (code/core/src/core-events/index.ts:145), `STORY_ERRORED` (code/core/src/core-events/index.ts:146), `STORY_FINISHED` (code/core/src/core-events/index.ts:152), `STORY_HOT_UPDATED` (code/core/src/core-events/index.ts:156), `STORY_INDEX_INVALIDATED` (code/core/src/core-events/index.ts:147), `STORY_MISSING` (code/core/src/core-events/index.ts:148), `STORY_PREPARED` (code/core/src/core-events/index.ts:149), `STORY_RENDERED` (code/core/src/core-events/index.ts:151), `STORY_RENDER_PHASE_CHANGED` (code/core/src/core-events/index.ts:150), `STORY_SPECIFIED` (code/core/src/core-events/index.ts:153), `STORY_THREW_EXCEPTION` (code/core/src/core-events/index.ts:154), `STORY_UNCHANGED` (code/core/src/core-events/index.ts:155), `TELEMETRY_ERROR` (code/core/src/core-events/index.ts:164), `TOGGLE_WHATS_NEW_NOTIFICATIONS` (code/core/src/core-events/index.ts:163), `UNHANDLED_ERRORS_WHILE_PLAYING` (code/core/src/core-events/index.ts:126), `UPDATE_GLOBALS` (code/core/src/core-events/index.ts:157), `UPDATE_QUERY_PARAMS` (code/core/src/core-events/index.ts:158), `UPDATE_STORY_ARGS` (code/core/src/core-events/index.ts:159), `analyzeMdx` (not located), `babelParse` (not located), `buildQueries` (code/core/src/test/testing-library.ts:40), `configure` (code/core/src/test/testing-library.ts:41), `createEvent` (code/core/src/test/testing-library.ts:42), `findAllByAltText` (code/core/src/test/testing-library.ts:44), `findAllByDisplayValue` (code/core/src/test/testing-library.ts:45), `findAllByLabelText` (code/core/src/test/testing-library.ts:46), `findAllByPlaceholderText` (code/core/src/test/testing-library.ts:47), `findAllByRole` (code/core/src/test/testing-library.ts:48), `findAllByTestId` (code/core/src/test/testing-library.ts:49), `findAllByText` (code/core/src/test/testing-library.ts:50), `findAllByTitle` (code/core/src/test/testing-library.ts:51), `findByAltText` (code/core/src/test/testing-library.ts:52), `findByDisplayValue` (code/core/src/test/testing-library.ts:53), `findByLabelText` (code/core/src/test/testing-library.ts:54), `findByPlaceholderText` (code/core/src/test/testing-library.ts:55), `findByRole` (code/core/src/test/testing-library.ts:56), `findByTestId` (code/core/src/test/testing-library.ts:57), `findByText` (code/core/src/test/testing-library.ts:58), `findByTitle` (code/core/src/test/testing-library.ts:59), `fireEvent` (code/core/src/test/testing-library.ts:43), `getAllByAltText` (code/core/src/test/testing-library.ts:60), `getAllByDisplayValue` (code/core/src/test/testing-library.ts:61), `getAllByLabelText` (code/core/src/test/testing-library.ts:62), `getAllByPlaceholderText` (code/core/src/test/testing-library.ts:63), `getAllByRole` (code/core/src/test/testing-library.ts:64), `getAllByTestId` (code/core/src/test/testing-library.ts:65), `getAllByText` (code/core/src/test/testing-library.ts:66), `getAllByTitle` (code/core/src/test/testing-library.ts:67), `getByAltText` (code/core/src/test/testing-library.ts:68), `getByDisplayValue` (code/core/src/test/testing-library.ts:69), `getByLabelText` (code/core/src/test/testing-library.ts:70), `getByPlaceholderText` (code/core/src/test/testing-library.ts:71), `getByRole` (code/core/src/test/testing-library.ts:72), `getByTestId` (code/core/src/test/testing-library.ts:73), `getByText` (code/core/src/test/testing-library.ts:74), `getByTitle` (code/core/src/test/testing-library.ts:75), `getConfig` (code/core/src/test/testing-library.ts:76), `getDefaultNormalizer` (code/core/src/test/testing-library.ts:77), `getElementError` (code/core/src/test/testing-library.ts:78), `getNodeText` (code/core/src/test/testing-library.ts:79), `getQueriesForElement` (code/core/src/test/testing-library.ts:80), `getRoles` (code/core/src/test/testing-library.ts:81), `getSuggestedQuery` (code/core/src/test/testing-library.ts:82), `instance` (not located), `isInaccessible` (code/core/src/test/testing-library.ts:83), `logDOM` (code/core/src/test/testing-library.ts:84), `logRoles` (code/core/src/test/testing-library.ts:85), `prettyDOM` (code/core/src/test/testing-library.ts:86), `prettyFormat` (code/core/src/test/testing-library.ts:111), `queries` (code/core/src/test/testing-library.ts:87), `queryAllByAltText` (code/core/src/test/testing-library.ts:88), `queryAllByAttribute` (code/core/src/test/testing-library.ts:89), `queryAllByDisplayValue` (code/core/src/test/testing-library.ts:90), `queryAllByLabelText` (code/core/src/test/testing-library.ts:91), `queryAllByPlaceholderText` (code/core/src/test/testing-library.ts:92), `queryAllByRole` (code/core/src/test/testing-library.ts:93), `queryAllByTestId` (code/core/src/test/testing-library.ts:94), `queryAllByText` (code/core/src/test/testing-library.ts:95), `queryAllByTitle` (code/core/src/test/testing-library.ts:96), `queryByAltText` (code/core/src/test/testing-library.ts:97), `queryByAttribute` (code/core/src/test/testing-library.ts:98), `queryByDisplayValue` (code/core/src/test/testing-library.ts:99), `queryByLabelText` (code/core/src/test/testing-library.ts:100), `queryByPlaceholderText` (code/core/src/test/testing-library.ts:101), `queryByRole` (code/core/src/test/testing-library.ts:102), `queryByTestId` (code/core/src/test/testing-library.ts:103), `queryByText` (code/core/src/test/testing-library.ts:104), `queryByTitle` (code/core/src/test/testing-library.ts:105), `queryHelpers` (code/core/src/test/testing-library.ts:106), `screen` (code/core/src/test/testing-library.ts:107), `transformSync` (not located), `userEvent` (code/core/src/test/testing-library.ts:123), `waitFor` (code/core/src/test/testing-library.ts:108), `waitForElementToBeRemoved` (code/core/src/test/testing-library.ts:109), `within` (code/core/src/test/testing-library.ts:110)

### Category Scores

| Category | Score |
|----------|-------|
| Export Coverage | 100% |
| Signature Accuracy | 100% |
| Type Coverage | 100% |

**Coverage notes (§1a to §4c):**

- **Inventory validation (§1a):** the subagent inventory passed `validate-inventory.py` on the first attempt (584 entries; every one of the 464 floor names kept; spot-check sample `A11Y_ADDON_ID`, `Wrapper`, `withoutVitePlugins` found). No form was left unbound for want of a place, and no `command` lacks a return type: the validator gave no warnings.
- **Split-body cross-check (§1b):** the inventory lists no `cross_check_mismatches` (134 names written in two or more files), so no split-body gap.
- **Read by eye (§2):** ast-grep reported a syntax error in each of these files, so the main thread read them by eye and passed their per-file results to a second `surface` call: `code/core/src/csf/csf-factories.ts`, `code/core/src/instrumenter/typings.d.ts` (ambient globals, no export), `code/core/src/mocking-utils/esmWalker.ts`, `code/core/src/test/spy.ts`, `code/core/src/typings.d.ts` (ambient globals, no export). Unread files: none.
- **Unresolved stars (§2):** each `export *` from another package adds no name: `code/addons/docs/src/mdx-react-shim.ts`: `export * from '@mdx-js/react'`; `code/core/src/mocking-utils/esmWalker.ts` 37: `export type * from 'estree';`; `code/core/src/test/spy.ts` 15: `export type * from '@vitest/spy';`; `code/frameworks/react-vite/src/index.ts`: `export * from '@storybook/react'`.
- **Signature judges (§2, Deep tier):** 215 checks over 81 source files in 9 batches, planned with `--doc-errors`; 190 names compared. One mismatch was graded Info (`Story`, a partial-labelled props form that omits two optional internal props), and no judge reported `doc_errors`, `undecided` or `unrecorded` items.
- **Numerator ground truth (§2b):** skipped (declared 88 ≠ effective denominator 370: no inflation signature).
- **Stale names (§2c):** 15, classified by `classify-stale`; none is fabricated.
- **Metadata count cross-check (§4b):** `check-metadata-coherence.py` ran; its findings are recorded in §5b.
- **Provenance line check (§4c):** 378 entries checked, 0 stale lines, 0 entries skipped for want of a definition-line rule.

## Coherence Analysis

**Mode:** Naive (structural validation only)
**Coherence category:** Not scored (weight redistributed)
**Migration Section:** Section 4b verification skipped: evidence-report.md pins no `t2_future_count`. For a skill create-skill made, re-run create-skill to regenerate the report with the field (create-stack-skill does not write it).

### Structural Findings

| # | Type | Severity | Detail | Line |
|---|------|----------|--------|------|

**Structural Issues:** 0

**Check notes:** §2.1: all three required families are satisfied by headings (`Overview`, `Quick Start`, `Key API Summary`), so no family is passed as served. §2.2 to §2.3: 10 fences, balanced, none without a language tag. §2.4: the scope is split-body (the `## Full API Reference`, `## Full Type Definitions` and `## Full Integration Patterns` sections are stubs that point to `references/`, so `--body single` was not passed); `zero_usage` is empty. §2.5: 12 exports have calls in fenced code. None is described as async. The sync-described query functions `getByRole` and `getByText` (and their `Canvas` methods) are never directly awaited. Their awaited calls sit in the arguments of `userEvent.click`, a JavaScript callee that raises nothing, so there is no finding. §2.6: no table drift. §2.7: no `scripts/` or `assets/` folder. §2b: the gate passes (Deep tier, evidence report bound), but the report has no YAML frontmatter, so this is Case 4: no gap.

### Reference Consistency (split-body)

| # | Reference File | Export | Issue | Other Side | Reference Line | Contradicted Side |
|---|---------------|--------|-------|------------|---------------|-------------------|

**Exports Cross-Checked:** 134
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
- **External Validation Score:** 100%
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

**Threshold Source:** bundled default (80%)
**Weight Distribution:** naive (redistributed)
**Tier Adjustment:** none
**External Validators:** SKF Skill Check only
**Analysis Confidence:** full
**Tooling Status:** ok

## Gap Report

**Total Gaps:** 19
**Blocking (Critical + High):** 0
**Non-blocking (Medium + Low + Info):** 18
**Found after the hard gate (Critical + High, non-blocking):** 1

### Remediation Summary

| Severity | Count | Estimated Effort |
|----------|-------|------------------|
| Critical | 0 | None |
| High | 1 | discovery (1): add to the description the trigger phrases each remediation names, or run the skipped discovery test as its remediation says |
| Medium | 1 | metadata-drift (1): re-run Create Skill or edit the brief's scope, as each remediation says (counts that differ only by `Type::method` entries need no fix, and a hand edit of the counts does not hold) |
| Low | 0 | None |
| Info | 17 | observation (16): apply each only when you agree, as its remediation says, since it is advisory (a documented extra needs no change); multi-denominator (1): none, since the barrel and the documented surface measure different sets by design |
| **Total** | **19** | |

### GAP-019: discovery: 2/3 realistic prompts misrouted; description triggers are not pulling the skill

**Severity:** High
**Category:** Discovery (discovery)
**Source:** SKILL.md:3

**Issue:** Of 3 synthesized realistic prompts (SKILL.md has no organic prompts or Triggers section), routed by isolated subagents against the 4-skill catalog (oms-cocoindex, oms-cognee, oms-storybook-react-vite, oms-uitripled), 1 reached oms-storybook-react-vite. 'can you help me with this dropdown my boss sent? I need a demo file for it with a few variants and a check that the menu opens when someone presses it' -> null (no skill selected); 'run the light/dark switcher thing on every demo in our UI workshop toolbar' -> oms-uitripled (low confidence; the router matched its ThemeProvider mention). 'why did the button-press check in my demo file stop finding the button after we bumped our UI workshop to the newest major version' -> oms-storybook-react-vite (medium).

**Remediation:** Add plain-language trigger phrases to the frontmatter `description` at SKILL.md:3 (and to `description` in forge-data/oms-storybook-react-vite/skill-brief.yaml, which create-skill and update-skill regenerate it from): 'write a component demo/story file with variants (args) and an interaction check that a menu or dialog opens when clicked', 'component workshop or component explorer stories', and 'add a light/dark theme toggle to the toolbar for every story (addon-themes decorators such as withThemeByClassName)'. Add a negative trigger that separates it from oms-uitripled: 'NOT for installing registry UI components; use for documenting and testing your own components in stories'. Then re-run test-skill to repeat the discovery test.

### GAP-017: metadata drift: barrel export counts diverge

**Severity:** Medium
**Category:** Coverage (metadata-drift)
**Source:** /home/armel/Projects/OSS/oms-wt-w6/skills/oms-storybook-react-vite/10.3.5/oms-storybook-react-vite/metadata.json

**Issue:** stats.exports_public_api=1335, exports[].length=88 → 93% drift

**Remediation:** Re-run Create Skill, which rebuilds `exports[]` and `stats.exports_public_api` in `/home/armel/Projects/OSS/oms-wt-w6/skills/oms-storybook-react-vite/10.3.5/oms-storybook-react-vite/metadata.json` from the source. Update Skill does not repair this drift: each time it writes the skill it recounts `stats.exports_public_api` from the source and keeps `exports[]`, adding or dropping only the names its provenance map changes, so a metadata patch does not hold.

### GAP-001: Partial signature: Story

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/Story.tsx:134
**Export:** Story

**Issue:** the skill labels its documented form of `Story` partial, and it leaves out only members the source marks optional: documented `{ of?, meta?, inline?, height?, autoplay? }`, source `{ of?: ModuleExport; meta?: ModuleExports; inline?: boolean; height?: string; autoplay?: boolean; __forceInitialArgs?: boolean; __primary?: boolean }`: the props list marks each prop '?', so it claims to be complete, but leaves out the optional own props '__forceInitialArgs' and '__primary' of StoryProps (StoryRefProps & StoryParameters, Story.tsx:60; StoryParameters declares both at Story.tsx:55 and :57), which StoryImpl (FC<StoryProps>) takes through withMdxComponentOverride

**Remediation:** No change: the documented form of `Story` is labelled partial and leaves out only optional members of the signature the source defines at `code/addons/docs/src/blocks/blocks/Story.tsx:134`.

### GAP-002: Documented extra: CheckboxControl

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/options/Checkbox.tsx:57
**Export:** CheckboxControl

**Issue:** `references/doc-blocks.md:291` documents `CheckboxControl`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CheckboxControl` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/options/Checkbox.tsx:57` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-003: Documented extra: ColorControlProps

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/Color.tsx:360
**Export:** ColorControlProps

**Issue:** `references/doc-blocks.md:270` documents `ColorControlProps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ColorControlProps` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/Color.tsx:360` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-004: Documented extra: HighlightParameters

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/highlight/types.ts:7
**Export:** HighlightParameters

**Issue:** `references/core-api.md:337` documents `HighlightParameters`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `HighlightParameters` is a documented extra, a name the source still declares at `code/core/src/highlight/types.ts:7` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-005: Not checked by script: MaybeMocked (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:66
**Export:** MaybeMocked

**Issue:** `references/core-api.md:66` documents `MaybeMocked`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:15`), which no script resolves

**Remediation:** No change unless the other package does not export `MaybeMocked`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:15`), and no script reads them, so check by hand that the package exports `MaybeMocked`.

### GAP-006: Not checked by script: MaybeMockedDeep (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:67
**Export:** MaybeMockedDeep

**Issue:** `references/core-api.md:67` documents `MaybeMockedDeep`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:15`), which no script resolves

**Remediation:** No change unless the other package does not export `MaybeMockedDeep`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:15`), and no script reads them, so check by hand that the package exports `MaybeMockedDeep`.

### GAP-007: Not checked by script: MaybePartiallyMocked (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:68
**Export:** MaybePartiallyMocked

**Issue:** `references/core-api.md:68` documents `MaybePartiallyMocked`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:15`), which no script resolves

**Remediation:** No change unless the other package does not export `MaybePartiallyMocked`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:15`), and no script reads them, so check by hand that the package exports `MaybePartiallyMocked`.

### GAP-008: Not checked by script: MaybePartiallyMockedDeep (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:69
**Export:** MaybePartiallyMockedDeep

**Issue:** `references/core-api.md:69` documents `MaybePartiallyMockedDeep`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:15`), which no script resolves

**Remediation:** No change unless the other package does not export `MaybePartiallyMockedDeep`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:15`), and no script reads them, so check by hand that the package exports `MaybePartiallyMockedDeep`.

### GAP-009: Not checked by script: Mock (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:64
**Export:** Mock

**Issue:** `references/core-api.md:64` documents `Mock`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:15`), which no script resolves

**Remediation:** No change unless the other package does not export `Mock`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:15`), and no script reads them, so check by hand that the package exports `Mock`.

### GAP-010: Not checked by script: MockInstance (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:65
**Export:** MockInstance

**Issue:** `references/core-api.md:65` documents `MockInstance`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:15`), which no script resolves

**Remediation:** No change unless the other package does not export `MockInstance`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:15`), and no script reads them, so check by hand that the package exports `MockInstance`.

### GAP-011: Documented extra: RadioControl

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/options/Radio.tsx:57
**Export:** RadioControl

**Issue:** `references/doc-blocks.md:292` documents `RadioControl`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RadioControl` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/options/Radio.tsx:57` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-012: Documented extra: SelectControl

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/options/Select.tsx:170
**Export:** SelectControl

**Issue:** `references/doc-blocks.md:293` documents `SelectControl`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SelectControl` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/options/Select.tsx:170` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-013: Documented extra: Selection

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/SelectionStore.ts:12
**Export:** Selection

**Issue:** `references/core-api.md:151` documents `Selection`, which the enumerated source API surface lacks and the source still declares; of the 4 files that declare it, its form at `references/core-api.md:151` cites only `code/core/src/preview-api/modules/preview-web/SelectionStore.ts`

**Remediation:** No change: `Selection` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/SelectionStore.ts:12` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-014: Documented extra: SelectionSpecifier

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/SelectionStore.ts:5
**Export:** SelectionSpecifier

**Issue:** `references/core-api.md:151` documents `SelectionSpecifier`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SelectionSpecifier` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/SelectionStore.ts:5` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-015: Documented extra: ThemeAddonState

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/themes/src/types.ts:1
**Export:** ThemeAddonState

**Issue:** `references/addons.md:114` documents `ThemeAddonState`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ThemeAddonState` is a documented extra, a name the source still declares at `code/addons/themes/src/types.ts:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-016: Documented extra: ThemesParameters

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/themes/src/types.ts:6
**Export:** ThemesParameters

**Issue:** `references/addons.md:115` documents `ThemesParameters`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ThemesParameters` is a documented extra, a name the source still declares at `code/addons/themes/src/types.ts:6` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-018: multi-denominator reporting: barrel vs documented surface

**Severity:** Info
**Category:** Coverage (multi-denominator)
**Source:** /home/armel/Projects/OSS/oms-wt-w6/skills/oms-storybook-react-vite/10.3.5/oms-storybook-react-vite/metadata.json

**Issue:** barrel=1335, documented=378

**Remediation:** No action required: the barrel and the documented surface measure different sets by design, and the report records both counts.

### Discovery Quality

**Discovery Test:** FAIL (2/3 misrouted)

| # | Prompt | Selected Skill | Result |
|---|--------|----------------|--------|
| 1 | can you help me with this dropdown my boss sent? I need a demo file for it with a few variants and a check that the menu opens when someone presses it | none (`null`, high confidence) | FAIL |
| 2 | why did the button-press check in my demo file stop finding the button after we bumped our UI workshop to the newest major version | oms-storybook-react-vite (medium) | PASS |
| 3 | run the light/dark switcher thing on every demo in our UI workshop toolbar | oms-uitripled (low) | FAIL |

**Catalog:** 4 skills (oms-cocoindex, oms-cognee, oms-storybook-react-vite, oms-uitripled), each given as its name and frontmatter `description`. Each prompt was routed by its own isolated `web-fetch` subagent, which has no file or shell tools.

**Prompt source:** synthesized under the §4b.1 fallback, because SKILL.md has no organic prompts and no Triggers section. They follow the Vague, Implicit and Abbreviated patterns of §4b.4. As §4b.1 requires, each names no export, no skill name and no library or package name, and each was checked word by word against the inventory's export names. The outcome rests on this synthesis, which another tester could word differently.

No §4b.4 description-optimization hints apply: `external.json` gives `descriptionIssues: false`, and Tessl Review did not run.
