---
workflowType: 'test-skill'
skillName: 'oms-storybook-react-vite'
skillDir: 'skills/oms-storybook-react-vite/11.0.7/oms-storybook-react-vite'
runId: '20261218T123809Z-862021cf'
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
testDate: '2026-12-18T12:38:09Z'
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

**Mode Rationale:** metadata.json records `skill_type: single`, an individual skill, so the test runs in naive mode: API surface coverage, with coherence checked for structure only and no coherence category in the score.

**Analysis Plan:**
- Coverage Check: the skill's documented exports, signatures and types against the source tree at the pinned commit d8b372a (v11.0.7), read with AST extraction and the provenance map at Deep tier
- Coherence Check: structural coherence of SKILL.md and references/ (links, paths, examples, sections); no coherence score in naive mode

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
| `API_Action` | - | yes | - | - | WARN |
| `API_KeyCollection` | - | yes | - | - | WARN |
| `API_MatchableAction` | - | yes | - | - | WARN |
| `API_Shortcuts` | - | yes | - | - | WARN |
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
| `ArgControl` | - | yes | yes | - | WARN |
| `ArgControlProps` | - | yes | - | - | WARN |
| `ArgJsDoc` | - | yes | yes | - | WARN |
| `ArgRow` | - | yes | yes | - | WARN |
| `ArgType` | - | yes | - | - | WARN |
| `ArgTypes` | const | yes | yes | code/addons/docs/src/blocks/blocks/ArgTypes.tsx:214 | PASS |
| `ArgValue` | - | yes | yes | - | WARN |
| `Args` | - | yes | - | - | WARN |
| `ArgsStore` | - | yes | - | - | WARN |
| `ArgsTableError` | - | yes | - | - | WARN |
| `ArgsTableLoadingProps` | - | yes | - | - | WARN |
| `ArgsTableOptionProps` | - | yes | - | - | WARN |
| `ArgsTableProps` | - | yes | - | - | WARN |
| `Assertion` | interface | yes | - | code/core/src/test/expect.ts:37 | PASS |
| `BUILT_IN_FILTERS` | - | yes | - | - | WARN |
| `Background` | interface | yes | - | code/core/src/backgrounds/types.ts:3 | PASS |
| `BackgroundMap` | type | yes | - | code/core/src/backgrounds/types.ts:8 | PASS |
| `BackgroundTypes` | interface | yes | - | code/core/src/backgrounds/types.ts:56 | PASS |
| `BackgroundsGlobals` | interface | yes | - | code/core/src/backgrounds/types.ts:47 | PASS |
| `BackgroundsParameters` | interface | yes | - | code/core/src/backgrounds/types.ts:21 | PASS |
| `BaseAnnotations` | - | yes | - | - | WARN |
| `BooleanConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:18 | PASS |
| `BooleanControl` | function | yes | yes | code/addons/docs/src/blocks/controls/Boolean.tsx:127 | PASS |
| `BooleanProps` | type | yes | - | code/addons/docs/src/blocks/controls/Boolean.tsx:114 | PASS |
| `BooleanValue` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:17 | PASS |
| `Box` | - | yes | - | - | WARN |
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
| `ContentResizeBroadcast` | - | yes | - | - | WARN |
| `ContentResizeBroadcastOptions` | - | yes | - | - | WARN |
| `ContextObjectWithoutNode` | type | yes | - | code/addons/a11y/src/params.ts:6 | PASS |
| `ContextSpecWithoutNode` | type | yes | - | code/addons/a11y/src/params.ts:16 | PASS |
| `Control` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:94 | PASS |
| `ControlProps` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:3 | PASS |
| `ControlType` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:83 | PASS |
| `Controls` | const | yes | yes | code/addons/docs/src/blocks/blocks/Controls.tsx:220 | PASS |
| `ControlsMatchers` | - | yes | - | - | WARN |
| `DEEPLY_EQUAL` | - | yes | - | - | WARN |
| `DEFAULT_BACKGROUNDS` | const | yes | - | code/core/src/backgrounds/defaults.ts:3 | PASS |
| `DEFAULT_VIEWPORT` | const | yes | - | code/core/src/viewport/defaults.ts:232 | PASS |
| `DOCUMENTATION_DISCREPANCY_LINK` | - | yes | - | - | WARN |
| `DataAttributeStrategyConfiguration` | interface | yes | - | code/addons/themes/src/decorators/data-attribute.decorator.tsx:8 | PASS |
| `DateConfig` | interface | yes | - | code/addons/docs/src/blocks/controls/types.ts:41 | PASS |
| `DateControl` | function | yes | yes | code/addons/docs/src/blocks/controls/Date.tsx:69 | PASS |
| `DateProps` | type | yes | - | code/addons/docs/src/blocks/controls/Date.tsx:68 | PASS |
| `DateValue` | type | yes | - | code/addons/docs/src/blocks/controls/types.ts:40 | PASS |
| `Decorator` | type | yes | - | code/renderers/react/src/public-types.ts:77 | PASS |
| `DecoratorFunction` | type | yes | - | code/core/src/actions/models/DecoratorFunction.ts:1 | PASS |
| `Description` | const | yes | yes | code/addons/docs/src/blocks/blocks/Description.tsx:163 | PASS |
| `DescriptionType` | enum | yes | - | code/addons/docs/src/blocks/blocks/Description.tsx:14 | PASS |
| `DocgenServiceRows` | - | yes | - | - | WARN |
| `Docs` | function | yes | yes | code/addons/docs/src/blocks/blocks/Docs.tsx:17 | PASS |
| `DocsContainer` | function | yes | yes | code/addons/docs/src/blocks/blocks/DocsContainer.tsx:23 | PASS |
| `DocsContainerProps` | interface | yes | - | code/addons/docs/src/blocks/blocks/DocsContainer.tsx:18 | PASS |
| `DocsContent` | - | yes | yes | - | WARN |
| `DocsContext` | const | yes | - | code/addons/docs/src/blocks/blocks/DocsContext.ts:18 | PASS |
| `DocsPage` | function | yes | - | code/addons/docs/src/blocks/blocks/DocsPage.tsx:13 | PASS |
| `DocsPageWrapper` | - | yes | yes | - | WARN |
| `DocsProps` | type | yes | - | code/addons/docs/src/blocks/blocks/Docs.tsx:12 | PASS |
| `DocsRenderFunction` | - | yes | - | - | WARN |
| `DocsRenderer` | class | yes | - | code/addons/docs/src/DocsRenderer.tsx:48 | PASS |
| `DocsSlugger` | - | yes | - | - | WARN |
| `DocsSluggerContext` | - | yes | - | - | WARN |
| `DocsStory` | const | yes | yes | code/addons/docs/src/blocks/blocks/DocsStory.tsx:42 | PASS |
| `DocsStoryProps` | type | yes | - | code/addons/docs/src/blocks/blocks/types.ts:9 | PASS |
| `DocsTypes` | interface | yes | - | code/addons/docs/src/types.ts:290 | PASS |
| `DocsWrapper` | - | yes | yes | - | WARN |
| `EVENTS` | const | yes | - | code/core/src/backgrounds/constants.ts:5 | PASS |
| `EVENT_ID` | const | yes | - | code/core/src/actions/constants.ts:4 | PASS |
| `Easing` | type | yes | - | code/core/src/theming/types.ts:61 | PASS |
| `Empty` | - | yes | yes | - | WARN |
| `EmptyBlock` | - | yes | yes | - | WARN |
| `EnhancedNodeResult` | - | yes | - | - | WARN |
| `EnhancedResult` | - | yes | - | - | WARN |
| `EnhancedResults` | - | yes | - | - | WARN |
| `EventMap` | - | yes | - | - | WARN |
| `Expect` | interface | yes | - | code/core/src/test/expect.ts:64 | PASS |
| `ExtractedStory` | - | yes | - | - | WARN |
| `FilesControl` | function | yes | yes | code/addons/docs/src/blocks/controls/Files.tsx:40 | PASS |
| `FilesControlProps` | interface | yes | - | code/addons/docs/src/blocks/controls/Files.tsx:11 | PASS |
| `FrameworkOptions` | type | yes | - | code/frameworks/react-vite/src/types.ts:35 | PASS |
| `FunctionInterpolation` | type | yes | - | code/core/src/theming/emotion.ts:22 | PASS |
| `GRID_PARAM_KEY` | const | yes | - | code/core/src/backgrounds/constants.ts:3 | PASS |
| `GlobalState` | type | yes | - | code/core/src/backgrounds/types.ts:18 | PASS |
| `GlobalStateUpdate` | type | yes | - | code/core/src/backgrounds/types.ts:19 | PASS |
| `Globals` | - | yes | - | - | WARN |
| `GlobalsStore` | - | yes | - | - | WARN |
| `GridConfig` | interface | yes | - | code/core/src/backgrounds/types.ts:10 | PASS |
| `HIGHLIGHT` | const | yes | - | code/core/src/highlight/constants.ts:3 | PASS |
| `HIGHLIGHT_MENU_CLICK` | const | yes | - | code/core/src/highlight/constants.ts:7 | PASS |
| `HandlerFunction` | type | yes | - | code/core/src/actions/models/HandlerFunction.ts:1 | PASS |
| `HeaderMdx` | function | yes | yes | code/addons/docs/src/blocks/blocks/mdx.tsx:242 | PASS |
| `HeadersMdx` | const | yes | - | code/addons/docs/src/blocks/blocks/mdx.tsx:259 | PASS |
| `Heading` | const | yes | yes | code/addons/docs/src/blocks/blocks/Heading.tsx:36 | PASS |
| `HeadingProps` | interface | yes | - | code/addons/docs/src/blocks/blocks/Heading.tsx:12 | PASS |
| `Highlight` | - | yes | - | - | WARN |
| `HighlightMenuItem` | interface | yes | - | code/core/src/highlight/types.ts:24 | PASS |
| `HighlightOptions` | interface | yes | - | code/core/src/highlight/types.ts:44 | PASS |
| `HighlightParameters` | - | yes | - | - | WARN |
| `HighlightTypes` | interface | yes | - | code/core/src/highlight/types.ts:3 | PASS |
| `HooksContext` | class | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:35 | PASS |
| `IFrame` | - | yes | - | - | WARN |
| `INITIAL_VIEWPORTS` | const | yes | - | code/core/src/viewport/defaults.ts:3 | PASS |
| `INTERNAL_DEFAULT_PROJECT_ANNOTATIONS` | const | yes | - | code/renderers/react/src/portable-stories.tsx:58 | PASS |
| `IconGallery` | function | yes | yes | code/addons/docs/src/blocks/components/IconGallery.tsx:74 | PASS |
| `IconItem` | function | yes | yes | code/addons/docs/src/blocks/components/IconGallery.tsx:62 | PASS |
| `IncludeExcludeOptions` | - | yes | - | - | WARN |
| `InferArgTypesContext` | - | yes | - | - | WARN |
| `InferControlsContext` | - | yes | - | - | WARN |
| `InitialViewportKeys` | type | yes | - | code/core/src/viewport/defaults.ts:230 | PASS |
| `Interpolation` | type | yes | - | code/core/src/theming/emotion.ts:23 | PASS |
| `JsDocParam` | - | yes | - | - | WARN |
| `JsDocParamDeprecated` | - | yes | - | - | WARN |
| `JsDocReturns` | - | yes | - | - | WARN |
| `JsDocTags` | - | yes | - | - | WARN |
| `JsonNodeAccordion` | - | yes | yes | - | WARN |
| `Listener` | - | yes | - | - | WARN |
| `Loader` | type | yes | - | code/renderers/react/src/public-types.ts:78 | PASS |
| `LoaderFunction` | - | yes | - | - | WARN |
| `MAX_Z_INDEX` | - | yes | - | - | WARN |
| `MINIMAL_VIEWPORTS` | const | yes | - | code/core/src/viewport/defaults.ts:234 | PASS |
| `MIN_TOUCH_AREA_SIZE` | - | yes | - | - | WARN |
| `MakeDecoratorOptions` | - | yes | - | - | WARN |
| `MakeDecoratorResult` | - | yes | - | - | WARN |
| `Markdown` | const | yes | yes | code/addons/docs/src/blocks/blocks/Markdown.tsx:55 | PASS |
| `MaybeMocked` | - | yes | - | - | WARN |
| `MaybeMockedDeep` | - | yes | - | - | WARN |
| `MaybePartiallyMocked` | - | yes | - | - | WARN |
| `MaybePartiallyMockedDeep` | - | yes | - | - | WARN |
| `MaybePromise` | - | yes | - | - | WARN |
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
| `PreviewProps` | - | yes | - | - | WARN |
| `PreviewSkeleton` | - | yes | yes | - | WARN |
| `PreviewWeb` | class | yes | - | code/core/src/preview-api/modules/preview-web/PreviewWeb.tsx:9 | PASS |
| `PreviewWithSelection` | class | yes | - | code/core/src/preview-api/modules/preview-web/PreviewWithSelection.tsx:94 | PASS |
| `Primary` | const | yes | yes | code/addons/docs/src/blocks/blocks/Primary.tsx:16 | PASS |
| `ProjectAnnotations` | - | yes | - | - | WARN |
| `PropDefaultValue` | - | yes | - | - | WARN |
| `PropDescriptor` | type | yes | - | code/core/src/preview-api/modules/store/filterArgTypes.ts:5 | PASS |
| `PropSummaryValue` | - | yes | - | - | WARN |
| `PropType` | - | yes | - | - | WARN |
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
| `ReactParameters` | - | yes | - | - | WARN |
| `ReactPreview` | interface | yes | - | code/renderers/react/src/preview.tsx:99 | PASS |
| `ReactRenderer` | interface | yes | - | code/renderers/react/src/types.ts:8 | PASS |
| `ReactStory` | interface | yes | - | code/renderers/react/src/preview.tsx:232 | PASS |
| `ReactTypes` | interface | yes | - | code/renderers/react/src/types.ts:33 | PASS |
| `RenderContext` | - | yes | - | - | WARN |
| `RenderToCanvas` | - | yes | - | - | WARN |
| `Report` | interface | yes | - | code/core/src/preview-api/modules/store/reporter-api.ts:1 | PASS |
| `ReporterAPI` | class | yes | - | code/core/src/preview-api/modules/store/reporter-api.ts:8 | PASS |
| `RuleType` | - | yes | - | - | WARN |
| `SCROLL_INTO_VIEW` | const | yes | - | code/core/src/highlight/constants.ts:6 | PASS |
| `SNIPPET_WARNING_LABEL` | - | yes | - | - | WARN |
| `SectionRow` | - | yes | yes | - | WARN |
| `SectionRowProps` | - | yes | - | - | WARN |
| `SelectControl` | - | yes | yes | - | WARN |
| `Selection` | - | yes | - | - | WARN |
| `SelectionSpecifier` | - | yes | - | - | WARN |
| `SelectionStore` | interface | yes | - | code/core/src/preview-api/modules/preview-web/SelectionStore.ts:17 | PASS |
| `SelectorWithoutNode` | type | yes | - | code/addons/a11y/src/params.ts:3 | PASS |
| `SeparatorOptions` | - | yes | - | - | WARN |
| `ShowErrorArgs` | - | yes | - | - | WARN |
| `Skeleton` | - | yes | yes | - | WARN |
| `SnippetWarning` | - | yes | yes | - | WARN |
| `SnippetWarningProps` | - | yes | - | - | WARN |
| `SortType` | type | yes | - | code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:200 | PASS |
| `Source` | const | yes | yes | code/addons/docs/src/blocks/blocks/Source.tsx:287 | PASS |
| `SourceContainer` | function | yes | yes | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:46 | PASS |
| `SourceContext` | const | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:33 | PASS |
| `SourceContextProps` | interface | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:28 | PASS |
| `SourceError` | - | yes | - | - | WARN |
| `SourceItem` | interface | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:18 | PASS |
| `SourceParameters` | type | yes | - | code/addons/docs/src/blocks/blocks/Source.tsx:19 | PASS |
| `SourceProps` | type | yes | - | code/addons/docs/src/blocks/blocks/Source.tsx:31 | PASS |
| `Status` | - | yes | - | - | WARN |
| `StoreOptions` | - | yes | - | - | WARN |
| `Stories` | const | yes | yes | code/addons/docs/src/blocks/blocks/Stories.tsx:31 | PASS |
| `Story` | const | yes | yes | code/addons/docs/src/blocks/blocks/Story.tsx:135 | PASS |
| `StoryAnnotations` | - | yes | - | - | WARN |
| `StoryContext` | type | yes | - | code/renderers/react/src/public-types.ts:79 | PASS |
| `StoryContextForEnhancers` | - | yes | - | - | WARN |
| `StoryContextUpdate` | - | yes | - | - | WARN |
| `StoryFn` | type | yes | - | code/renderers/react/src/public-types.ts:38 | PASS |
| `StoryFnReactReturnType` | - | yes | - | - | WARN |
| `StoryFreezerOptions` | - | yes | - | - | WARN |
| `StoryIdentifier` | - | yes | - | - | WARN |
| `StoryIndexStore` | - | yes | - | - | WARN |
| `StoryObj` | type | yes | - | code/renderers/react/src/public-types.ts:47 | PASS |
| `StoryProps` | type | yes | - | code/addons/docs/src/blocks/blocks/Story.tsx:61 | PASS |
| `StorySkeleton` | - | yes | yes | - | WARN |
| `StorySources` | type | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:26 | PASS |
| `StorySpecifier` | - | yes | - | - | WARN |
| `StoryStore` | class | yes | - | code/core/src/preview-api/modules/store/StoryStore.ts:74 | PASS |
| `StorybookConfig` | type | yes | - | code/frameworks/react-vite/src/types.ts:82 | PASS |
| `StorybookConfigVite` | type | yes | - | code/builders/builder-vite/src/types.ts:17 | PASS |
| `StorybookParameters` | - | yes | - | - | WARN |
| `StorybookTheme` | interface | yes | - | code/core/src/theming/types.ts:71 | PASS |
| `StrictArgs` | - | yes | - | - | WARN |
| `StyledSyntaxHighlighter` | - | yes | yes | - | WARN |
| `SubAPI` | - | yes | - | - | WARN |
| `SubState` | - | yes | - | - | WARN |
| `Subheading` | const | yes | yes | code/addons/docs/src/blocks/blocks/Subheading.tsx:25 | PASS |
| `Subtitle` | const | yes | yes | code/addons/docs/src/blocks/blocks/Subtitle.tsx:44 | PASS |
| `TOOL_ID` | const | yes | - | code/core/src/viewport/constants.ts:4 | PASS |
| `TRAILING_INSET` | - | yes | - | - | WARN |
| `TabbedArgsTable` | - | yes | yes | - | WARN |
| `TabbedArgsTableProps` | - | yes | - | - | WARN |
| `TableAnnotation` | - | yes | - | - | WARN |
| `TableOfContents` | function | yes | - | code/addons/docs/src/blocks/components/TableOfContents.tsx:163 | PASS |
| `TableWrapper` | - | yes | yes | - | WARN |
| `Tag` | const | yes | - | code/core/src/shared/constants/tags.ts:4 | PASS |
| `TagList` | - | yes | yes | - | WARN |
| `TagListProps` | - | yes | - | - | WARN |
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
| `TocParameters` | - | yes | - | - | WARN |
| `ToolbarProps` | - | yes | - | - | WARN |
| `Typeset` | function | yes | yes | code/addons/docs/src/blocks/components/Typeset.tsx:50 | PASS |
| `TypesetProps` | - | yes | - | - | WARN |
| `Typography` | type | yes | - | code/core/src/theming/types.ts:59 | PASS |
| `UI_STATE_ID` | - | yes | - | - | WARN |
| `UNKNOWN_ARGS_HASH` | const | yes | - | code/addons/docs/src/blocks/blocks/SourceContainer.tsx:44 | PASS |
| `UNTARGETED` | - | yes | - | - | WARN |
| `USER_TAG_FILTER` | - | yes | yes | - | WARN |
| `Unstyled` | const | yes | yes | code/addons/docs/src/blocks/blocks/Unstyled.tsx:9 | PASS |
| `UrlStore` | class | yes | - | code/core/src/preview-api/modules/preview-web/UrlStore.ts:106 | PASS |
| `UserEvent` | interface | yes | - | code/core/src/test/testing-library.ts:128 | PASS |
| `UserEventObject` | type | yes | - | code/core/src/test/index.ts:12 | PASS |
| `VISION_GLOBAL_KEY` | - | yes | - | - | WARN |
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
| `WebProjectAnnotations` | - | yes | - | - | WARN |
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
| `chromeDark` | - | yes | - | - | WARN |
| `chromeLight` | - | yes | - | - | WARN |
| `clearAllMocks` | function | yes | yes | code/core/src/test/spy.ts:227 | PASS |
| `clearChannel` | - | yes | - | - | WARN |
| `color` | const | yes | - | code/core/src/theming/base.ts:1 | PASS |
| `combineArgs` | function | yes | yes | code/core/src/preview-api/modules/store/args.ts:86 | PASS |
| `combineParameters` | function | yes | yes | code/core/src/manager-api/root.tsx:127 | PASS |
| `combineStorySorts` | - | yes | yes | - | WARN |
| `combineTags` | - | yes | - | - | WARN |
| `composeConfigs` | function | yes | yes | code/core/src/preview-api/modules/store/csf/composeConfigs.ts:40 | PASS |
| `composeProjectAnnotationsWithCore` | - | yes | yes | - | WARN |
| `composeStepRunners` | function | yes | yes | code/core/src/preview-api/modules/store/csf/stepRunners.ts:27 | PASS |
| `composeStories` | function | yes | yes | code/core/src/preview-api/modules/store/csf/portable-stories.ts:277 | PASS |
| `composeStory` | function | yes | yes | code/core/src/preview-api/modules/store/csf/portable-stories.ts:88 | PASS |
| `config` | const | yes | - | code/core/src/actions/runtime/configureActions.ts:3 | PASS |
| `configure` | function | yes | yes | code/core/src/test/testing-library.ts:50 | PASS |
| `configureActions` | function | yes | - | code/core/src/actions/runtime/configureActions.ts:9 | PASS |
| `controlOrMetaKey` | - | yes | - | - | WARN |
| `convert` | function | yes | yes | code/core/src/theming/convert.ts:78 | PASS |
| `core` | - | yes | - | - | WARN |
| `create` | function | yes | yes | code/core/src/theming/create.ts:31 | PASS |
| `createDocsSlugger` | - | yes | yes | - | WARN |
| `createEvent` | const | yes | yes | code/core/src/test/testing-library.ts:51 | PASS |
| `createExpect` | - | yes | yes | - | WARN |
| `createGlobal` | const | yes | - | code/core/src/theming/global.ts:112 | PASS |
| `createReset` | const | yes | - | code/core/src/theming/global.ts:38 | PASS |
| `darken` | const | yes | - | code/core/src/theming/utils.ts:58 | PASS |
| `decorateStory` | function | yes | yes | code/core/src/preview-api/modules/store/decorators.ts:10 | PASS |
| `deepDiff` | - | yes | - | - | WARN |
| `default` | function | yes | - | code/addons/vitest/src/vitest-plugin/index.ts:201 | PASS |
| `defaultComponents` | - | yes | - | - | WARN |
| `defaultDecorateStory` | function | yes | yes | code/core/src/preview-api/modules/store/decorators.ts:47 | PASS |
| `defaultShortcuts` | - | yes | - | - | WARN |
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
| `extractComponentArgTypes` | - | yes | yes | - | WARN |
| `extractSubcomponentArgTypes` | - | yes | yes | - | WARN |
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
| `getArrayField` | - | yes | yes | - | WARN |
| `getBlockBackgroundStyle` | - | yes | yes | - | WARN |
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
| `getControlId` | - | yes | yes | - | WARN |
| `getControlSetterButtonId` | - | yes | yes | - | WARN |
| `getCsfFactoryAnnotations` | function | yes | yes | code/core/src/preview-api/modules/store/csf/csf-factory-utils.ts:10 | PASS |
| `getDefaultNormalizer` | function | yes | yes | code/core/src/test/testing-library.ts:86 | PASS |
| `getElementError` | function | yes | yes | code/core/src/test/testing-library.ts:87 | PASS |
| `getEmbedResizeViewport` | - | yes | yes | - | WARN |
| `getField` | - | yes | yes | - | WARN |
| `getNodeText` | function | yes | yes | code/core/src/test/testing-library.ts:88 | PASS |
| `getObjectField` | - | yes | yes | - | WARN |
| `getPreferredColorScheme` | function | yes | - | code/core/src/theming/utils.ts:62 | PASS |
| `getQueriesForElement` | function | yes | yes | code/core/src/test/testing-library.ts:89 | PASS |
| `getRoles` | function | yes | yes | code/core/src/test/testing-library.ts:90 | PASS |
| `getSelectionSpecifierFromPath` | - | yes | yes | - | WARN |
| `getSingletonField` | - | yes | yes | - | WARN |
| `getStoryId` | function | yes | yes | code/addons/docs/src/blocks/blocks/Story.tsx:63 | PASS |
| `getStoryProps` | function | yes | yes | code/addons/docs/src/blocks/blocks/Story.tsx:76 | PASS |
| `getSuggestedQuery` | function | yes | yes | code/core/src/test/testing-library.ts:91 | PASS |
| `groupArgsByTarget` | - | yes | yes | - | WARN |
| `hasVitePlugins` | function | yes | yes | code/builders/builder-vite/src/utils/has-vite-plugins.ts:13 | PASS |
| `hideArgTypes` | function | yes | yes | code/core/src/preview-api/modules/store/csf/hideArgTypes.ts:12 | PASS |
| `ignoreSsrWarning` | const | yes | - | code/core/src/theming/emotion.ts:46 | PASS |
| `inferControls` | function | yes | yes | code/core/src/preview-api/modules/store/inferControls.ts:76 | PASS |
| `init` | - | yes | - | - | WARN |
| `initializeThemeState` | function | yes | yes | code/addons/themes/src/decorators/helpers.ts:15 | PASS |
| `installNoopChannel` | - | yes | - | - | WARN |
| `internal_UniversalStore` | - | yes | - | - | WARN |
| `internal_useUniversalStore` | - | yes | - | - | WARN |
| `isExportStory` | - | yes | - | - | WARN |
| `isInaccessible` | function | yes | yes | code/core/src/test/testing-library.ts:92 | PASS |
| `isMacLike` | - | yes | - | - | WARN |
| `isMeta` | - | yes | - | - | WARN |
| `isMockFunction` | - | yes | yes | code/core/src/test/spy.ts | PASS |
| `isPassThroughContainer` | - | yes | yes | - | WARN |
| `isStory` | - | yes | - | - | WARN |
| `isTestEnvironment` | - | yes | yes | - | WARN |
| `isViewportOverlayUnderlay` | - | yes | yes | - | WARN |
| `keys` | - | yes | - | - | WARN |
| `lighten` | const | yes | - | code/core/src/theming/utils.ts:57 | PASS |
| `logDOM` | function | yes | yes | code/core/src/test/testing-library.ts:93 | PASS |
| `logRoles` | function | yes | yes | code/core/src/test/testing-library.ts:94 | PASS |
| `makeDecorator` | function | yes | - | code/core/src/preview-api/modules/addons/make-decorator.ts:44 | PASS |
| `mapArgsToTypes` | - | yes | yes | - | WARN |
| `merge` | - | yes | - | - | WARN |
| `mkColor` | - | yes | yes | - | WARN |
| `mocked` | function | yes | yes | code/core/src/test/spy.ts:272 | PASS |
| `mocks` | const | yes | - | code/core/src/test/spy.ts:28 | PASS |
| `noTargetArgs` | - | yes | yes | - | WARN |
| `normalizeArrays` | function | yes | yes | code/core/src/preview-api/modules/store/csf/normalizeArrays.ts:1 | PASS |
| `normalizeComponentAnnotations` | - | yes | yes | - | WARN |
| `normalizeOptions` | function | yes | yes | code/addons/docs/src/blocks/controls/options/Options.tsx:21 | PASS |
| `normalizeProjectAnnotations` | function | yes | yes | code/core/src/preview-api/modules/store/csf/normalizeProjectAnnotations.ts:17 | PASS |
| `normalizeStory` | function | yes | yes | code/core/src/preview-api/modules/store/csf/normalizeStory.ts:15 | PASS |
| `onMockCall` | function | yes | yes | code/core/src/test/spy.ts:57 | PASS |
| `parse` | function | yes | yes | code/addons/docs/src/blocks/controls/Number.tsx:17 | PASS |
| `parseArgsParam` | - | yes | yes | - | WARN |
| `parseDate` | function | yes | yes | code/addons/docs/src/blocks/controls/Date.tsx:11 | PASS |
| `parseKind` | - | yes | - | - | WARN |
| `parseTime` | function | yes | yes | code/addons/docs/src/blocks/controls/Date.tsx:18 | PASS |
| `pathToId` | - | yes | yes | - | WARN |
| `pauseAnimations` | function | yes | yes | code/core/src/preview-api/modules/preview-web/render/animation-utils.ts:15 | PASS |
| `picky` | - | yes | yes | - | WARN |
| `pluckThemeFromContext` | function | yes | yes | code/addons/themes/src/decorators/helpers.ts:11 | PASS |
| `prepareContext` | - | yes | yes | - | WARN |
| `prepareMeta` | function | yes | yes | code/core/src/preview-api/modules/store/csf/prepareStory.ts:167 | PASS |
| `prepareStory` | function | yes | yes | code/core/src/preview-api/modules/store/csf/prepareStory.ts:34 | PASS |
| `prettyDOM` | function | yes | yes | code/core/src/test/testing-library.ts:95 | PASS |
| `prettyFormat` | const | yes | - | code/core/src/test/testing-library.ts:120 | PASS |
| `processCSFFile` | - | yes | yes | - | WARN |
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
| `setPath` | - | yes | yes | - | WARN |
| `setProjectAnnotations` | function | yes | yes | code/core/src/preview-api/modules/store/csf/portable-stories.ts:63 | PASS |
| `setupContentResizeBroadcast` | - | yes | yes | - | WARN |
| `setupStoryFreezer` | - | yes | yes | - | WARN |
| `shouldAutoplay` | - | yes | yes | - | WARN |
| `shouldEmbed` | - | yes | yes | - | WARN |
| `shouldFreeze` | - | yes | yes | - | WARN |
| `simulateDOMContentLoaded` | function | yes | yes | code/core/src/preview-api/modules/preview-web/simulate-pageload.ts:27 | PASS |
| `simulatePageLoad` | function | yes | yes | code/core/src/preview-api/modules/preview-web/simulate-pageload.ts:79 | PASS |
| `slugs` | const | yes | - | code/addons/docs/src/blocks/blocks/Heading.tsx:17 | PASS |
| `sortStoriesV6` | - | yes | yes | - | WARN |
| `spyOn` | const | yes | yes | code/core/src/test/spy.ts:62 | PASS |
| `srOnlyStyles` | const | yes | - | code/core/src/theming/global.ts:12 | PASS |
| `srOnlyUnsetStyles` | const | yes | - | code/core/src/theming/global.ts:25 | PASS |
| `storyBlockIdFromId` | - | yes | yes | - | WARN |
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
| `useDocgenServiceRows` | - | yes | yes | - | WARN |
| `useDocsStories` | - | yes | yes | - | WARN |
| `useEffect` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:497 | PASS |
| `useGlobals` | function | yes | - | code/core/src/manager-api/root.tsx:507 | PASS |
| `useMemo` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:321 | PASS |
| `useOf` | function | yes | - | code/addons/docs/src/blocks/blocks/useOf.ts:18 | PASS |
| `useParameter` | function | yes | yes | code/core/src/manager-api/root.tsx:372 | PASS |
| `usePrimaryStory` | - | yes | yes | - | WARN |
| `useQuerySubscription` | - | yes | yes | - | WARN |
| `useReducer` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:456 | PASS |
| `useRef` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:366 | PASS |
| `useServiceDocgen` | - | yes | yes | - | WARN |
| `useServiceStory` | - | yes | yes | - | WARN |
| `useServiceStoryDoc` | - | yes | yes | - | WARN |
| `useServiceStoryLiveSnippet` | - | yes | yes | - | WARN |
| `useSourceProps` | function | yes | yes | code/addons/docs/src/blocks/blocks/Source.tsx:128 | PASS |
| `useState` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:417 | PASS |
| `useStoryContext` | function | yes | - | code/core/src/preview-api/modules/addons/hooks.ts:559 | PASS |
| `useSyncExternalStoreShim` | - | yes | yes | - | WARN |
| `useTransformCode` | - | yes | yes | - | WARN |
| `userEvent` | const | yes | - | code/core/src/test/testing-library.ts:132 | PASS |
| `validateOptions` | - | yes | yes | - | WARN |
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
- **Documented:** 378 (100%)
- **Missing Documentation:** 0 (a floored residual: the numerator exceeds the denominator)
- **Signature Mismatches:** 0
- **Stale Documentation:** 214, documented extras included
- **Coverage Warnings:**
  - the `tier_a_include` set holds 378 names and the stored count (`stats.effective_denominator`) is 377: the denominator stays the stored count, so `missing` and `missingCount` can differ
- **Scoring Warnings:**
  - Signature Accuracy leaves out each documented name the plan gave no check, since no surface record of it, or of a method's owner, names a file and no form of it is bound to a declaration (such as an extraction gap the runner did not locate): `anchorBlockIdFromId`
  - Type Coverage leaves out each name the stale-scope guard restored or the extraction recorded with no kind, such as an extraction gap (the provenance map, when one is given, gives it no kind Type Coverage reads at its file): `isMockFunction`
- **Borderline Calls:**
  - `VISION_GLOBAL_KEY` (references/source-declarations.md:13), inventory reader: the file says its names are declared with `export` in the source files and only no package entry re-exports them, and its Declaration tables write a kind and a signature for each, so all 153 rows give entries (the floor gives none of them a place); left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either: it gets an entry only from a place `inventory-floor.json` gives it, a heading that opens with it, an export table's first cell or a fenced declaration of it; the other reading gives: no entry for the names only this file documents: their forms would not be compared, so no gap about them
  - `ReactParameters` (references/story-types.md:355), inventory reader: the line says `types.ts` exports it and only the package does not re-export it, and it writes its fields, so it gives an entry; the same reading gives the `A11yParameters` wrapper at references/addons.md:50 one; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either: it gets an entry only from a place `inventory-floor.json` gives it, a heading that opens with it, an export table's first cell or a fenced declaration of it; the other reading gives: no entry, and no member check of either
  - `Title` (references/doc-blocks.md:78), inventory reader: `TitleProps = {...}`, and likewise `SubtitleProps` (line 79), `MetaProps` (line 77) and `MarkdownProps` (line 115), is written only as the props form of its block, so those four type names give no entry; left open by: A name the skill writes only in a type position (a parameter type, a return type or a type argument inside another entry's documented type or signature, or a parameter table's Type cell) is a type mention, not an export the skill documents; the other reading gives: an entry of kind type for each, whose fields would be checked, and possibly a gap for a name no package entry exports
  - `isStory` (references/core-api.md:148), inventory reader: `isStory(story)` and `isMeta(meta)` are calls that pass an argument, so each gives an entry, though the skill only describes another function's behaviour with them; calls the skill attributes to another package or to the language (`pickBy`, `stringify`, `createContext`, `useContext`, `String`, `playwright`) give none; left open by: any other call such a cell writes, of another name, of a method (a list of the row's class's methods there included) or of a name the row's first cell lists, called with a prefix before the name or with empty parentheses, is read as in any other description cell; the other reading gives: no entry and no compared form for the two
  - `definePreviewAddon` (references/addons.md:183), inventory reader: `export default definePreviewAddon({})` in the fenced source excerpt is a call of a Storybook function the skill writes nowhere else, so it gives an entry; left open by: a name whose only forms are in fenced examples keeps them; the other reading gives: no entry, as for the other packages' functions fenced examples call (`defineConfig`, `render`)
  - `composeStory` (references/core-api.md:108), inventory reader: the cell describes five parameters in words but names only `defaultConfig` and `exportsName`, so it writes no parameter list and its entry has no form; left open by: a form the skill writes only in prose is an entry of its own; the other reading gives: a prose form of five parameters, compared with core's declaration
  - `composeStories` (references/core-api.md:109), inventory reader: the cell names every parameter in order (`storiesImport`, a required `globalConfig`, an optional `composeStoryFn`) with the types it gives, so it is recorded as `params`; left open by: a form the skill writes only in prose is an entry of its own; the other reading gives: an entry with no form, so the core function would not be compared
  - `composeStories` (SKILL.md:122), inventory reader: the sentence about core's function calls the first parameter only `the CSF module`, so it is a description and only the React form and the call at this line are recorded; left open by: a form the skill writes only in prose is an entry of its own; the other reading gives: a third form at this line, for core's declaration
  - `StoryIdentifier` (references/story-types.md:182), inventory reader: the sentence lists which of the `StoryContext` fields come from `StoryIdentifier`, `StoryContextForEnhancers` and `StoryContextUpdate`, so it writes fields of each, as lines 43, 74 and 112 do of `BaseAnnotations`; left open by: A name the skill documents is one that a place writes a form, `methods`, `properties` or `fields` of; the other reading gives: only `StoryContext` would give an entry there and the others would be type mentions, with no member check
  - `Canvas` (references/doc-blocks.md:38), inventory reader: the paragraph at line 40 is running text, not a caption, so the table's place is the heading; the same for `Source` at line 92 (paragraph at line 94); left open by: gives as `at` the nearest heading or caption above the table that writes the name; the other reading gives: `at` line 40 (94), the same form with the same citations around it
  - `Primary` (SKILL.md:125), inventory reader: an element with no prop in running text (`<Primary />`, `<Controls />`, `<Stories />`) is read like empty parentheses, a mention; left open by: A name written with empty parentheses, or with only `...` or `…` between them, in running text or a description cell is a mention, not a form; the other reading gives: a usage that sets no prop, which matches any component with no required prop: no gap
  - `Canvas` (references/doc-blocks.md:31), inventory reader: the floor labels the name `interface` (the CSF type at references/core-api.md:421), so the doc block's entries carry that kind with their props form; likewise `ArgTypes` (type), `Meta` (type), and the type entries of `Preview` and the context of `DocsContext` (class); left open by: keeps one `kind` in every place; the other reading gives: another kind for the same entries, with the same compared forms
  - `Story` (references/doc-blocks.md:32), inventory reader: `also the internal `__forceInitialArgs?`, `__primary?`` adds two members to the one props form of the cell, so they are in its `params`; left open by: once per form at a place that writes several of its forms; the other reading gives: a form of five members; the column header labels it partial either way
  - `BooleanControl` (references/doc-blocks.md:263), inventory reader: a Signature cell that writes `FC<BooleanProps>` gives the const's declared type, recorded as it is in `usage_signature`; the same for the ten other `FC<...>` rows of that table; left open by: A `const` holding a component (a `forwardRef`, `memo` or other wrapper call, or an alias like `const Tabs = TabsPrimitive.Root`) is a `constant` with the declaration or usage form the skill writes as `usage_signature`; the other reading gives: an entry with no form, so the props type would not be compared
  - `ArgControl` (references/source-declarations.md:103), inventory reader: a row of this file that writes `const X: FC<Props> = (...) =>` gives its whole declaration as `usage_signature`, with the kind the skill labels it (function); left open by: A `const` holding a component (a `forwardRef`, `memo` or other wrapper call, or an alias like `const Tabs = TabsPrimitive.Root`) is a `constant` with the declaration or usage form the skill writes as `usage_signature`; the other reading gives: `params` holding the destructured names alone, read as a list of bare names
  - `getEmbedResizeViewport` (references/source-declarations.md:343), inventory reader: the file cuts long signatures with `…`, so a return type it cuts is recorded with the `…` and states only what it shows; the same for `prepareContext` (line 451); a return type that is only `…` (line 52) is left out; left open by: An ellipsis (`...` or `…`) in a list stands for members it does not show and claims nothing about them; the other reading gives: a return type missing a union member: a Critical signature-mismatch
  - `expect` (references/core-api.md:76), inventory reader: `<T>(actual: T, message?: string): Assertion<T>` is the call signature of the `Expect` interface the row documents, so it is in that entry's description and gives `expect` no form there; left open by: carries the function form the skill writes for it as `params`; the other reading gives: a form of `expect` at this line, compared with its declaration
  - `addons` (references/framework-config.md:418), inventory reader: `addons.setConfig({ theme: customTheme })` calls the manager-api `addons`, while the skill documents the preview-api `addons` and no `setConfig` member, so it gives no `method` entry; left open by: so does one the skill calls through an instance or the class it documents with that member; the other reading gives: a `method` `setConfig` of `addons`, which the wrong object's class would be compared with
  - `click` (SKILL.md:67), inventory reader: `userEvent.click(button)`, `canvas.getByText(...)`, `api.on(eventId, listener)`, `Default.test(...)` and the destructured `mount(...)` are calls of members of things the skill documents (`userEvent`, `Canvas`, `API`, `ReactStory`, `StoryContext`), so each gives a `method` entry with that owner; left open by: so does one the skill calls through an instance or the class it documents with that member; the other reading gives: no `method` entry for a member the skill lists nowhere: no gap
  - `A11yParameters` (code/addons/a11y/src/params.ts:20), signature judge: The `a11y?` item at references/addons.md:50 gives no `file` and `line` and the check has no `candidates`, so it is compared with the check's own declaration, params.ts:20, which declares no `a11y`: one doc_errors item. The documenting line itself attributes `a11y?` to the wrapper interface of the same name in types.ts (code/addons/a11y/src/types.ts:7, in the surface's otherDeclarations), which does declare `a11y?: A11yParams`; left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes; the other reading gives: no mismatch: compared with the declaration the line names, types.ts:7, the field matches and there is no doc_errors item (an Info observation only, under the reading taken)
  - `ArgTypes` (code/addons/docs/src/blocks/blocks/ArgTypes.tsx:214), signature judge: The `[name in keyof TArgs]: InputType` item at references/story-types.md:196 gives no `file` and `line` and the check has no `candidates`, so it is compared with the check's own declaration, the ArgTypes doc block at ArgTypes.tsx:214, whose props are of, include, exclude and sort: one doc_errors item. The documenting line writes the CSF type of the same name and cites code/core/src/csf/story.ts:L158, which declares exactly `export type ArgTypes<TArgs = Args> = { [name in keyof TArgs]: InputType };`; left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes; the other reading gives: no mismatch: compared with the declaration the place cites, story.ts:158, the member matches and there is no doc_errors item (an Info observation only, under the reading taken)
  - `HeadersMdx` (code/addons/docs/src/blocks/blocks/mdx.tsx:259), signature judge: The const's initializer declares h1 to h6: its reduce writes the computed key `[headerType]` for each entry of SUPPORTED_MDX_HEADERS (mdx.tsx:141), so the six documented properties are members of the declaration, although its inferred type is the `{}` of the reduce seed. No rule says whether a computed key counts as a declared member; left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes, read as Annotations reads a parameter's type and by Equivalent spellings, when it writes one; the other reading gives: Read by its inferred type `{}`, the declaration declares none of the six: an Info one (a doc_errors item at references/doc-blocks.md:165), no signature mismatch
  - `ArgControlProps` (code/addons/docs/src/blocks/components/ArgsTable/ArgControl.tsx:19), signature judge: The member `updateArgs: (args: Args) => void` writes `Args`, which the skill documents as the CSF interface (code/core/src/csf/story.ts:149, `{ [name: string]: any }`), while ArgControl.tsx imports `Args` from ./types (code/addons/docs/src/blocks/components/ArgsTable/types.ts:65, `{ [key: string]: any }`), a declaration the skill does not document and no entry point exports. The two share more than the name: both are one string index signature to `any`, so they are the same type in TypeScript, and the member is read as matching; left open by: Two declarations that only share a name stay two types; the other reading gives: a Low or Info one: a doc_errors item on the member `updateArgs` at references/source-declarations.md:102, recorded as an Info `Not checked by script: ArgControlProps` observation
  - `PureArgsTable` (code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:337), signature judge: The form's bare `Args` and `Globals` name the CSF interfaces the skill documents and the package exports (code/core/src/csf/story.ts:149 and :161), while ArgsTable.tsx imports its own `Args` and `Globals` from ./types (types.ts:65 and :69), which no entry point exports. Each pair shares its whole body, a single string index signature to `any`, and not only its name, so they are read as one type: no mismatch. The `(args: Args) => void` member of ArgsTableOptionProps (line 211) is read the same way; left open by: Two declarations that only share a name stay two types; the other reading gives: a Critical mismatch (the types of `updateArgs`, `args` and `globals`), and an Info doc error on ArgsTableOptionProps
  - `PureArgsTable` (code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:337), signature judge: The form writes `rows` as `{ [key: string]: ArgType }`, where the source writes `rows: ArgTypes`, an interface (types.ts:61) and not an alias, whose whole body is `[key: string]: ArgType`. The rule names aliases only; an interface written out as its own complete body is read as the same type: no mismatch; left open by: A type alias the source declares and the type it names; the other reading gives: a Critical mismatch (the type of `rows`)
  - `SectionRow` (code/addons/docs/src/blocks/components/ArgsTable/SectionRow.tsx:112), signature judge: `SectionRowProps` declares `level: Level` and `colSpan: number` required, while the arrow's destructuring gives them defaults (`level = 'section'`, `colSpan = 3`). "A component's signature is its props `P`: a function component's props type" decides, so both are required, as the form writes them: no mismatch; left open by: A parameter or field with a default or a `?`, or a variadic parameter (a TS/JS rest parameter, a Python `*args` or `**kwargs`, Go's `...T`, Java's `T...`, C#'s `params T[]`, Kotlin's `vararg` or a C or C++ `...`), is optional; the other reading gives: a Critical mismatch (the form writes `level` and `colSpan` as required where the destructuring defaults would make them optional)
  - `PreviewProps` (code/addons/docs/src/blocks/components/Preview.tsx:24), signature judge: The member `withSource` is written `SourceCodeProps & { isLoading?: boolean; error?: SourceError; warning?: string }` where the source writes `SourceProps`, the interface at components/Source.tsx:53 that extends SourceCodeProps with exactly those three members. The rule names an alias, not an interface; the interface written out as its base and its own members is read as another spelling of the same type, so no doc_errors item is given; left open by: A type alias the source declares and the type it names; the other reading gives: an Info one: a doc_errors item on the `withSource` member at references/source-declarations.md:203, with no signature mismatch
  - `TagList` (code/addons/docs/src/blocks/examples/TagList.tsx:9), signature judge: The form `({ label, tags }: TagListProps)` writes the source's own parameter word for word: its bare destructured names have no type, default or `?` of their own, and the props type it names, TagListProps, is the source's whole props type, which holds the optional own prop `onSelect`. It is read as claiming the props TagListProps, so it leaves nothing out and no mismatch is reported; left open by: An optional own prop a typed props list, a list that marks a prop `?` or gives it a default, or a table leaves out is an `omitted-optional` difference; one a list of bare names or a usage leaves out, and an optional inherited prop, is no difference; the other reading gives: Read as a typed props list that shows only `label` and `tags`, the form leaves out the optional own prop `onSelect`: an `omitted-optional` mismatch, a Low or Info one
  - `EVENTS` (code/core/src/backgrounds/constants.ts:5), signature judge: The members item at references/source-declarations.md:17 gives no `file` or `line` and the check has no `candidates`, so it is compared with the check's own declaration, the backgrounds `EVENTS`, which declares only `UPDATE`: reported as a doc_errors item. The row's own citation names another declaration of the name, code/addons/a11y/src/constants.ts:17 (in surface.json's `otherDeclarations`), and no rule says whether a members item with no form follows its own citation; left open by: An item that gives a `file` and `line` (its `at` is a place of a form the check binds) is compared with that declaration alone; with `candidates`, any other item differs only when it differs from each; the other reading gives: no mismatch: compared with the declaration the row cites, code/addons/a11y/src/constants.ts:17 (`export const EVENTS = { RESULT, REQUEST, RUNNING, ERROR, MANUAL };`), all five members exist and the doc_errors item goes away
  - `getEmbedResizeViewport` (code/core/src/preview-api/modules/preview-web/getEmbedResizeViewport.ts:14), signature judge: The form's return type is `ResolvedViewportDimensions …`, the source's is `ResolvedViewportDimensions | undefined`. The ellipsis rule speaks of a list, and no rule says what an ellipsis after a return type claims, while Annotations says "a documented return type must cover every member the source can return". Read as standing for the part of the return type the form does not show (references/source-declarations.md:7 says its signatures are "shortened with `…` when long"), it claims nothing about `| undefined`, so no mismatch is reported; left open by: An ellipsis (`...` or `…`) in a list stands for members it does not show and claims nothing about them; the other reading gives: a Critical mismatch: the documented return type leaves out the `undefined` member of `ResolvedViewportDimensions | undefined`
  - `prepareContext` (code/core/src/preview-api/modules/store/csf/prepareStory.ts:302), signature judge: The documented return type is cut short inside its last type argument (`TContext & Pick<StoryContext<TRenderer>, 'a …`). The rule speaks of an ellipsis in a list, not of one that cuts a type in the middle of a string literal. Read the same way, the ellipsis stands for the rest of the type and claims nothing about it, and the part written agrees with the source's `TContext & Pick<StoryContext<TRenderer>, 'allArgs' | 'argsByTarget' | 'unmappedArgs'>`, so no mismatch is reported; left open by: An ellipsis (`...` or `…`) in a list stands for members it does not show and claims nothing about them; the other reading gives: a Critical mismatch: read as written, the return type's Pick keys do not name the source's 'allArgs' | 'argsByTarget' | 'unmappedArgs'
  - `spyOn` (code/core/src/test/spy.ts:62), signature judge: The source writes `export const spyOn = ((...args: unknown[]) => { ... }) as typeof vitestSpyOn`: a cast of the arrow, where the rule's own spyOn example is an annotation and its cast example is a destructured binding. Read as the same case, since the cast gives the const the type `typeof vitestSpyOn`, whose parameter list is written only in `@vitest/spy`, outside the source tree: all four documented forms (form 0 to 3) are left uncompared and count as matching; left open by: A declaration whose parameter list is written only in a package outside the source tree (a binding destructured from a value cast to `typeof domTestingLibrary`, or `const spyOn: typeof vitestSpyOn = (...args) => ...`) has its parameters, their optionality and its return left uncompared and counts as matching, as a component whose props type lives there does (Components); the other reading gives: a Critical mismatch for each of the four forms, if the cast did not count and the forms were compared with the arrow's own list `(...args: unknown[])`
  - `queryHelpers` (code/core/src/test/testing-library.ts:115), signature judge: The declaration is a binding destructured from a value cast to a type built on `typeof domTestingLibrary`, so the members of `queryHelpers` are written only in @testing-library/dom, outside the source tree. The rules say such a declaration's parameters and return, and a method's member declared outside the tree, are left uncompared, but name no such case for a `properties` item. The four properties listed at references/core-api.md:226 (queryByAttribute, queryAllByAttribute, getElementError, buildQueries) are read the same way: left uncompared, with no doc_errors item; left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes, read as Annotations reads a parameter's type and by Equivalent spellings, when it writes one; the other reading gives: An Info one: a doc_errors item at references/core-api.md:226, since no declaration in the source tree declares the four properties; no signature mismatch either way
  - `StorybookTheme` (code/core/src/theming/types.ts:71), signature judge: The interface declares no member named `button` or `boolean`; its index signature `[key: string]: any` (types.ts:107) is not read as declaring a member of those names, so the list at references/core-api.md:299 differs and is reported in doc_errors. No rule says how an index signature is read for a `fields` item. The object `convert` returns does set both keys (code/core/src/theming/convert.ts:152 and :157); left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes, read as Annotations reads a parameter's type and by Equivalent spellings, when it writes one; the other reading gives: no mismatch: read as declaring every string key, the index signature covers `button` and `boolean`, and the Info doc_errors item goes
  - `Easing` (code/core/src/theming/types.ts:61), signature judge: `rubber: 'cubic-bezier(0.175, 0.885, 0.335, 1.05)'` is read as the value of the token in the `easing` const that `typeof easing` names (code/core/src/theming/animation.ts:5), which the row says it lists, so it writes no type and matches. No rule says whether a literal after a field of a `typeof` type is a value or a literal type; left open by: Each `fields` or `properties` item names a member the declaration (or a base in the source tree) declares, with the type it writes, read as Annotations reads a parameter's type and by Equivalent spellings, when it writes one; the other reading gives: a Low or Info one: read as a literal type, it differs from the `string` that `typeof easing` gives `rubber` (the const has no `as const`), an Info doc_errors item at references/framework-config.md:392
- **Numerator Surplus:** 1, uncapped coverage 100.27%
- **Scoped Out by the Brief:** `A` (code/core/src/components/components/typography/elements/A.tsx:6), `AI_PROMPT_NUDGE` (code/core/src/core-events/index.ts:176), `AI_SETUP_ANALYTICS_REQUEST` (code/core/src/core-events/index.ts:171), `AI_SETUP_ANALYTICS_RESPONSE` (code/core/src/core-events/index.ts:170), `ANALOG_VITE_PLUGIN_ANGULAR_VERSION` (code/core/src/cli/angular/helpers.ts:20), `ANGULAR_JSON_PATH` (code/core/src/cli/angular/helpers.ts:17), `API_ActiveTabsType` (code/core/src/types/modules/api.ts:107), `API_BaseEntry` (code/core/src/types/modules/api-stories.ts:6), `API_ComponentEntry` (code/core/src/types/modules/api-stories.ts:28), `API_ComposedRef` (code/core/src/types/modules/api.ts:179), `API_ComposedRefUpdate` (code/core/src/types/modules/api.ts:193), `API_DocsEntry` (code/core/src/types/modules/api-stories.ts:35), `API_FilterFunction` (code/core/src/types/modules/api-stories.ts:142), `API_GroupEntry` (code/core/src/types/modules/api-stories.ts:22), `API_HashEntry` (code/core/src/types/modules/api-stories.ts:80), `API_IframeRenderer` (code/core/src/types/modules/api.ts:57), `API_IndexHash` (code/core/src/types/modules/api-stories.ts:93), `API_KeyCollection` (code/core/src/manager-api/modules/shortcuts.ts:101), `API_Layout` (code/core/src/types/modules/api.ts:68), `API_LayoutCustomisations` (code/core/src/types/modules/api.ts:94), `API_LeafEntry` (code/core/src/types/modules/api-stories.ts:69), `API_LoadedRefData` (code/core/src/types/modules/api.ts:166), `API_MatchOptions` (code/core/src/types/modules/api.ts:30), `API_Notification` (code/core/src/types/modules/api.ts:145), `API_OptionsData` (code/core/src/types/modules/api-stories.ts:110), `API_PanelPositions` (code/core/src/types/modules/api.ts:106), `API_PreparedIndexEntry` (code/core/src/types/modules/api-stories.ts:99), `API_PreparedStoryIndex` (code/core/src/types/modules/api-stories.ts:105), `API_Provider` (code/core/src/types/modules/api.ts:44), `API_ProviderData` (code/core/src/types/modules/api.ts:39), `API_RefId` (code/core/src/types/modules/api.ts:213), `API_RefStoryRuntimeData` (code/core/src/types/modules/api-stories.ts:76), `API_RefUrl` (code/core/src/types/modules/api.ts:214), `API_Refs` (code/core/src/types/modules/api.ts:212), `API_ReleaseNotes` (code/core/src/types/modules/api-stories.ts:114), `API_RenderOptions` (code/core/src/types/modules/api.ts:22), `API_RootEntry` (code/core/src/types/modules/api-stories.ts:16), `API_RouteOptions` (code/core/src/types/modules/api.ts:24), `API_SetRefData` (code/core/src/types/modules/api.ts:160), `API_Settings` (code/core/src/types/modules/api-stories.ts:120), `API_SidebarOptions` (code/core/src/types/modules/api.ts:109), `API_StateMerger` (code/core/src/types/modules/api.ts:37), `API_StoryEntry` (code/core/src/types/modules/api-stories.ts:47), `API_TestEntry` (code/core/src/types/modules/api-stories.ts:64), `API_UI` (code/core/src/types/modules/api.ts:100), `API_UnknownEntries` (code/core/src/types/modules/api-stories.ts:130), `API_Version` (code/core/src/types/modules/api-stories.ts:124), `API_Versions` (code/core/src/types/modules/api-stories.ts:136), `API_ViewMode` (code/core/src/types/modules/api.ts:20), `ARGTYPES_INFO_REQUEST` (code/core/src/core-events/index.ts:166), `ARGTYPES_INFO_RESPONSE` (code/core/src/core-events/index.ts:167), `AbstractToolbar` (code/core/src/components/components/Toolbar/Toolbar.tsx:16), `ActionBar` (code/core/src/components/components/ActionBar/ActionBar.tsx:91), `ActionItem` (code/core/src/components/components/ActionBar/ActionBar.tsx:73), `ActionList` (code/core/src/components/components/ActionList/ActionList.tsx:214), `ActionsTypes` (code/core/src/actions/types.ts:51), `Actor` (code/core/src/shared/universal-store/types.ts:11), `AddonPanel` (code/core/src/components/components/addon-panel/addon-panel.tsx:39), `AddonStore` (code/core/src/manager-api/lib/addons.ts:33), `AddonTypes` (code/core/src/csf/story.ts:191), `AddonVitestCompatibilityOptions` (code/core/src/cli/AddonVitestService.ts:26), `AddonVitestPostinstallConfigUpdateError` (code/core/src/server-errors.ts:1223), `AddonVitestPostinstallError` (code/core/src/server-errors.ts:1239), `AddonVitestPostinstallPrerequisiteCheckError` (code/core/src/server-errors.ts:1194), `AddonVitestPostinstallWorkspaceUpdateError` (code/core/src/server-errors.ts:1207), `AddonVitestService` (code/core/src/cli/AddonVitestService.ts:60), `Addon_AddStoryArgs` (code/core/src/types/modules/addons.ts:121), `Addon_Annotations` (code/core/src/types/modules/addons.ts:212), `Addon_ArgType` (code/core/src/types/modules/addons.ts:29), `Addon_ArgsStoryFn` (code/core/src/types/modules/addons.ts:94), `Addon_BaseAnnotations` (code/core/src/types/modules/addons.ts:166), `Addon_BaseDecorators` (code/core/src/types/modules/addons.ts:162), `Addon_BaseMeta` (code/core/src/types/modules/addons.ts:247), `Addon_BaseStoryFn` (code/core/src/types/modules/addons.ts:308), `Addon_BaseStoryObject` (code/core/src/types/modules/addons.ts:303), `Addon_BaseType` (code/core/src/types/modules/addons.ts:325), `Addon_ClientApiAddon` (code/core/src/types/modules/addons.ts:128), `Addon_ClientApiAddons` (code/core/src/types/modules/addons.ts:132), `Addon_ClientApiReturnFn` (code/core/src/types/modules/addons.ts:136), `Addon_ClientStoryApi` (code/core/src/types/modules/addons.ts:154), `Addon_Collection` (code/core/src/types/modules/addons.ts:457), `Addon_Comparator` (code/core/src/types/modules/addons.ts:40), `Addon_Config` (code/core/src/types/modules/addons.ts:466), `Addon_DecoratorFunction` (code/core/src/types/modules/addons.ts:101), `Addon_Elements` (code/core/src/types/modules/addons.ts:460), `Addon_LegacyStoryFn` (code/core/src/types/modules/addons.ts:91), `Addon_LoadFn` (code/core/src/types/modules/addons.ts:156), `Addon_Loadable` (code/core/src/types/modules/addons.ts:158), `Addon_Loader` (code/core/src/types/modules/addons.ts:452), `Addon_LoaderFunction` (code/core/src/types/modules/addons.ts:104), `Addon_Loaders` (code/core/src/types/modules/addons.ts:454), `Addon_MakeDecoratorResult` (code/core/src/types/modules/addons.ts:119), `Addon_OptionsParameter` (code/core/src/types/modules/addons.ts:63), `Addon_OptionsParameterV7` (code/core/src/types/modules/addons.ts:71), `Addon_PageType` (code/core/src/types/modules/addons.ts:378), `Addon_PartialStoryFn` (code/core/src/types/modules/addons.ts:88), `Addon_RenderOptions` (code/core/src/types/modules/addons.ts:316), `Addon_RequireContext` (code/core/src/types/modules/addons.ts:157), `Addon_StoryApi` (code/core/src/types/modules/addons.ts:140), `Addon_StoryContext` (code/core/src/types/modules/addons.ts:79), `Addon_StoryContextUpdate` (code/core/src/types/modules/addons.ts:81), `Addon_StoryFn` (code/core/src/types/modules/addons.ts:97), `Addon_StorySortComparator` (code/core/src/types/modules/addons.ts:53), `Addon_StorySortComparatorV7` (code/core/src/types/modules/addons.ts:55), `Addon_StorySortMethod` (code/core/src/types/modules/addons.ts:41), `Addon_StorySortObjectParameter` (code/core/src/types/modules/addons.ts:43), `Addon_StorySortOrder` (code/core/src/types/modules/addons.ts:42), `Addon_StorySortParameter` (code/core/src/types/modules/addons.ts:54), `Addon_StorySortParameterV7` (code/core/src/types/modules/addons.ts:56), `Addon_StoryWrapper` (code/core/src/types/modules/addons.ts:113), `Addon_TestProviderType` (code/core/src/types/modules/addons.ts:429), `Addon_ToolbarConfig` (code/core/src/types/modules/addons.ts:463), `Addon_Type` (code/core/src/types/modules/addons.ts:320), `Addon_Types` (code/core/src/types/modules/addons.ts:24), `Addon_TypesEnum` (code/core/src/types/modules/addons.ts:478), `Addon_TypesMapping` (code/core/src/types/modules/addons.ts:446), `Addon_WrapperSettings` (code/core/src/types/modules/addons.ts:106), `Addon_WrapperType` (code/core/src/types/modules/addons.ts:410), `Addons_ArgTypes` (code/core/src/types/modules/addons.ts:33), `AfterEach` (code/core/src/csf/story.ts:264), `AgentInfo` (code/core/src/telemetry/detect-agent.ts:3), `AllManifests` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:185), `AngularJSON` (code/core/src/cli/angular/helpers.ts:108), `AngularLegacyBuildOptionsError` (code/core/src/server-errors.ts:865), `AngularMissingStylePreprocessorError` (code/core/src/server-errors.ts:901), `AngularUnresolvedStyleError` (code/core/src/server-errors.ts:884), `AnnotatedStoryFn` (code/core/src/csf/story.ts:569), `AnyKey` (code/core/src/csf-tools/CsfObjectPath.ts:46), `AnyServiceDefinition` (code/core/src/shared/open-service/types.ts:472), `AnyToolsetDefinition` (code/core/src/shared/open-service/toolset-definition.ts:158), `AnyToolsetOutcome` (code/core/src/shared/open-service/toolset-definition.ts:82), `ArgChanges` (code/core/src/docs-tools/snippetTemplate.ts:111), `ArgTypesEnhancer` (code/core/src/csf/story.ts:235), `ArgTypesExtractor` (code/core/src/docs-tools/argTypes/docgen/types.ts:8), `ArgTypesRemovedFromStoryContextError` (code/core/src/preview-errors.ts:327), `ArgTypesRequestPayload` (code/core/src/core-events/data/argtypes-info.ts:3), `ArgTypesResponsePayload` (code/core/src/core-events/data/argtypes-info.ts:7), `Args` (code/core/src/csf/story.ts:149), `ArgsEnhancer` (code/core/src/csf/story.ts:232), `ArgsFromMeta` (code/core/src/csf/story.ts:579), `ArgsStoryFn` (code/core/src/csf/story.ts:314), `AttachUnavailableError` (code/core/src/cli/tools/sdk/errors.ts:20), `AttachUnavailableReason` (code/core/src/cli/tools/sdk/errors.ts:5), `AttachedTools` (code/core/src/cli/tools/sdk/types.ts:154), `AuthoredSource` (code/core/src/csf-tools/story-shape/authored-source.ts:8), `AutomigrateError` (code/core/src/server-errors.ts:1418), `BadMetaError` (code/core/src/csf-tools/CsfFile.ts:308), `Badge` (code/core/src/components/components/Badge/Badge.tsx:88), `Bar` (code/core/src/components/components/Bar/Bar.tsx:48), `BarProps` (code/core/src/components/components/Bar/Bar.tsx:5), `BarrelInfo` (code/core/src/oxc-parser/types.ts:43), `BaseAnnotations` (code/core/src/csf/story.ts:340), `BaseIndexEntry` (code/core/src/types/modules/indexer.ts:67), `BaseIndexInput` (code/core/src/types/modules/indexer.ts:115), `BaseLocationProvider` (code/core/src/router/router.tsx:152), `BaseStory` (code/core/src/types/modules/addons.ts:312), `BeforeAll` (code/core/src/csf/story.ts:258), `BeforeEach` (code/core/src/csf/story.ts:260), `Binding` (code/core/src/csf-tools/estree/scope.ts:13), `BlockedNetwork` (code/core/src/common/utils/blocked-network.ts:1), `Blockquote` (code/core/src/components/components/typography/elements/Blockquote.tsx:5), `BoundStory` (code/core/src/types/modules/story.ts:124), `BoxOptions` (code/core/src/node-logger/logger/logger.ts:164), `BuildIndexOptions` (code/core/src/core-server/build-index.ts:10), `BuildStaticStandaloneOptions` (code/core/src/core-server/build-static.ts:36), `Builder` (code/core/src/types/modules/core-common.ts:335), `BuilderDocgenFallback` (code/core/src/server-errors.ts:345), `BuilderDocgenPackages` (code/core/src/common/utils/builder-docgen-packages.ts:21), `BuilderDocgenPackagesMissingError` (code/core/src/server-errors.ts:496), `BuilderName` (code/core/src/types/modules/core-common.ts:45), `BuilderResult` (code/core/src/types/modules/core-common.ts:202), `BuilderStats` (code/core/src/types/modules/builder.ts:1), `Builder_EnvsRaw` (code/core/src/types/modules/builder.ts:12), `Builder_Unpromise` (code/core/src/types/modules/builder.ts:10), `Builder_WithRequiredProperty` (code/core/src/types/modules/builder.ts:6), `Button` (code/core/src/components/components/Button/Button.tsx:57), `ButtonProps` (code/core/src/components/components/Button/Button.tsx:13), `CHANGE_DETECTION_STATUS_TYPE_ID` (code/core/src/shared/status-store/index.ts:74), `CHANNEL_CREATED` (code/core/src/core-events/index.ts:114), `CHANNEL_WS_DISCONNECT` (code/core/src/core-events/index.ts:113), `CLIBaseOptions` (code/core/src/types/modules/core-common.ts:255), `CLIOptions` (code/core/src/types/modules/core-common.ts:264), `CLI_COLORS` (code/core/src/node-logger/logger/colors.ts:3), `COMPONENT_MANIFEST_PATH` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:39), `COMPONENT_TESTING_PANEL_ID` (code/core/src/component-testing/constants.ts:2), `CONFIG_ERROR` (code/core/src/core-events/index.ts:115), `CSFFile` (code/core/src/types/modules/story.ts:92), `CURRENT_STORY_WAS_SET` (code/core/src/core-events/index.ts:116), `CacheEntry` (code/core/src/telemetry/event-cache.ts:12), `Call` (code/core/src/instrumenter/types.ts:7), `CallArgumentsOptions` (code/core/src/csf-tools/ConfigFile.ts:54), `CallRef` (code/core/src/instrumenter/types.ts:37), `CallStates` (code/core/src/instrumenter/types.ts:30), `CalledExtractOnStoreError` (code/core/src/preview-errors.ts:89), `CalledPreviewMethodBeforeInitializationError` (code/core/src/preview-errors.ts:119), `Card` (code/core/src/components/components/Card/Card.tsx:163), `Category` (code/core/src/manager-errors.ts:12), `ChangeDetectionAdapter` (code/core/src/shared/open-service/services/module-graph/engine/adapters/types.ts:21), `ChangeDetectionFailureError` (code/core/src/core-server/change-detection/errors.ts:8), `ChangeDetectionService` (code/core/src/core-server/change-detection/change-detection-service.ts:102), `ChangeDetectionUnavailableError` (code/core/src/core-server/change-detection/errors.ts:1), `Channel` (code/core/src/channels/main.ts:22), `ChannelEvent` (code/core/src/channels/types.ts:18), `ChannelHandler` (code/core/src/channels/types.ts:11), `ChannelLike` (code/core/src/channels/types.ts:36), `ChannelTransport` (code/core/src/channels/types.ts:13), `ChannelWebSocket` (code/core/src/channels/websocket/index.ts:15), `CleanupCallback` (code/core/src/csf/story.ts:256), `ClipboardCode` (code/core/src/components/components/clipboard/ClipboardCode.tsx:24), `Code` (code/core/src/components/components/typography/elements/Code.tsx:41), `Collapsible` (code/core/src/components/components/Collapsible/Collapsible.tsx:31), `Command` (code/core/src/shared/open-service/types.ts:78), `CommandCtx` (code/core/src/shared/open-service/types.ts:322), `CommandDefinition` (code/core/src/shared/open-service/types.ts:387), `CommandSelf` (code/core/src/shared/open-service/types.ts:264), `CommonJsConfigNotSupportedError` (code/core/src/server-errors.ts:1401), `CompatibleString` (code/core/src/types/modules/core-common.ts:1047), `CompileOptions` (code/addons/docs/src/mdx-loader.ts:7), `ComponentAnnotations` (code/core/src/csf/story.ts:445), `ComponentArgTypesData` (code/core/src/core-server/utils/get-dummy-args-from-argtypes.ts:8), `ComponentId` (code/core/src/csf/story.ts:12), `ComponentImportRef` (code/core/src/csf-tools/story-shape/import-statements.ts:21), `ComponentManifest` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:180), `ComponentManifestEntry` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:170), `ComponentManifestMap` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:157), `ComponentManifestMapV0` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:97), `ComponentManifestMapV1` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:142), `ComponentManifestV0` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:88), `ComponentManifestV1` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:130), `ComponentMetaManager` (code/core/src/component-meta/ComponentMetaManager.ts:48), `ComponentMetaProjectBase` (code/core/src/component-meta/types.ts:76), `ComponentMetaProjectFactory` (code/core/src/component-meta/types.ts:98), `ComponentSubcomponentManifest` (code/core/src/types/modules/core-common.ts:485), `ComponentTitle` (code/core/src/csf/story.ts:13), `ComponentsManifest` (code/core/src/types/modules/core-common.ts:526), `ComposeStoryFn` (code/core/src/types/modules/composedStory.ts:78), `ComposedStoryFn` (code/core/src/types/modules/composedStory.ts:40), `CompositionDocsSourcesOptions` (code/core/src/shared/open-service/toolsets/docs/multi-source.ts:28), `Conditional` (code/core/src/csf/story.ts:54), `ConfigFile` (code/core/src/csf-tools/ConfigFile.ts:135), `ConfigGit` (code/core/src/common/utils/project-record/probe-config-git.ts:7), `ConflictingStaticDirConfigError` (code/core/src/server-errors.ts:126), `ConsoleLogger` (code/core/src/node-logger/logger/console.ts:340), `Context` (code/core/src/telemetry/types.ts:135), `ControlStates` (code/core/src/instrumenter/types.ts:51), `ControlsTypes` (code/core/src/controls/types.ts:55), `CoreCommon_AddonEntry` (code/core/src/types/modules/core-common.ts:1014), `CoreCommon_AddonInfo` (code/core/src/types/modules/core-common.ts:1015), `CoreCommon_OptionsEntry` (code/core/src/types/modules/core-common.ts:1013), `CoreCommon_ResolvedAddonPreset` (code/core/src/types/modules/core-common.ts:998), `CoreCommon_ResolvedAddonVirtual` (code/core/src/types/modules/core-common.ts:1005), `CoreCommon_StorybookInfo` (code/core/src/types/modules/core-common.ts:1017), `CoreConfig` (code/core/src/types/modules/core-common.ts:48), `CoreDocgenComponent` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/adapt-core-manifest.ts:18), `CoreTypes` (code/core/src/csf/core-annotations.ts:25), `CoreWebpackCompiler` (code/core/src/types/modules/webpack.ts:1), `CouldNotEvaluateFrameworkError` (code/core/src/server-errors.ts:109), `CreateDocsToolsetOptions` (code/core/src/shared/open-service/toolsets/docs/definition.ts:44), `CreateToolsDeps` (code/core/src/cli/tools/sdk/create-tools.ts:62), `CreateToolsOptions` (code/core/src/cli/tools/sdk/types.ts:26), `CriticalPresetLoadError` (code/core/src/server-errors.ts:925), `CsfComponentImport` (code/core/src/csf-tools/CsfFile.ts:346), `CsfEnricher` (code/core/src/types/modules/core-common.ts:549), `CsfFile` (code/core/src/csf-tools/CsfFile.ts:352), `CsfInspection` (code/core/src/csf-tools/CsfObject.ts:91), `CsfKeys` (code/core/src/csf-tools/ConfigKeys.ts:19), `CsfListInspection` (code/core/src/csf-tools/CsfObject.ts:101), `CsfMutationDiagnostic` (code/core/src/csf-tools/CsfObject.ts:74), `CsfMutationDiagnosticCode` (code/core/src/csf-tools/CsfObject.ts:57), `CsfMutationResult` (code/core/src/csf-tools/CsfObject.ts:110), `CsfMutationTarget` (code/core/src/csf-tools/CsfObject.ts:72), `CsfObject` (code/core/src/csf-tools/CsfObject.ts:126), `CsfObjectLookup` (code/core/src/csf-tools/CsfObject.ts:115), `CsfObjectOptions` (code/core/src/csf-tools/CsfObject.ts:340), `CsfObjectTarget` (code/core/src/csf-tools/CsfObject.ts:51), `CsfOptions` (code/core/src/csf-tools/CsfFile.ts:264), `CsfPath` (code/core/src/csf-tools/CsfObjectPath.ts:36), `CsfPattern` (code/core/src/csf-tools/CsfObjectPath.ts:51), `CsfSourceMap` (code/core/src/csf-tools/CsfFile.ts:1433), `CsfValue` (code/core/src/csf-tools/estree/values.ts:87), `DEEPLY_EQUAL` (code/core/src/router/utils.ts:46), `DEFAULT_FILES_PATTERN` (code/core/src/common/utils/normalize-stories.ts:15), `DL` (code/core/src/components/components/typography/elements/DL.tsx:5), `DOCS_MANIFEST_PATH` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:40), `DOCS_PREPARED` (code/core/src/core-events/index.ts:117), `DOCS_RENDERED` (code/core/src/core-events/index.ts:118), `DOCS_TOOLSET_INSTRUCTIONS` (code/core/src/shared/open-service/toolsets/docs/instructions.ts:12), `DeclarationDocs` (code/core/src/common/utils/declaration-docs.ts:14), `DeclaredSubcomponent` (code/core/src/common/utils/subcomponents.ts:6), `DecoratorApplicator` (code/core/src/csf/story.ts:329), `Dependency` (code/core/src/telemetry/types.ts:55), `Div` (code/core/src/components/components/typography/elements/Div.tsx:5), `Doc` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:183), `DocEntry` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:173), `DocV0` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:57), `DocV1` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:115), `Docblock` (code/core/src/csf-tools/jsdoc.ts:73), `DocgenDetail` (code/core/src/shared/open-service/services/docgen/types.ts:30), `DocgenError` (code/core/src/shared/open-service/services/docgen/types.ts:33), `DocgenFlowType` (code/core/src/docs-tools/argTypes/docgen/types.ts:23), `DocgenInfo` (code/core/src/docs-tools/argTypes/docgen/types.ts:42), `DocgenJsDocTags` (code/core/src/shared/open-service/services/docgen/types.ts:39), `DocgenMiddleware` (code/core/src/shared/open-service/services/docgen/types.ts:114), `DocgenPayload` (code/core/src/shared/open-service/services/docgen/types.ts:47), `DocgenProgramOptions` (code/core/src/component-meta/types.ts:49), `DocgenPropDefaultValue` (code/core/src/docs-tools/argTypes/docgen/types.ts:36), `DocgenPropType` (code/core/src/docs-tools/argTypes/docgen/types.ts:17), `DocgenProvider` (code/core/src/shared/open-service/services/docgen/types.ts:105), `DocgenProviderDescriptor` (code/core/src/shared/open-service/services/docgen/types.ts:125), `DocgenProviderInput` (code/core/src/shared/open-service/services/docgen/types.ts:16), `DocgenResult` (code/core/src/common/utils/lazy-docgen-middleware.ts:54), `DocgenService` (code/core/src/shared/open-service/services/docgen/definition.ts:196), `DocgenSubcomponent` (code/core/src/shared/open-service/services/docgen/types.ts:73), `DocgenType` (code/core/src/docs-tools/argTypes/docgen/types.ts:10), `DocgenTypeScriptOptions` (code/core/src/common/utils/typescript-for-docgen.ts:82), `DocgenTypeScriptType` (code/core/src/docs-tools/argTypes/docgen/types.ts:30), `DocgenWorkerModule` (code/core/src/shared/open-service/services/docgen/types.ts:143), `DocsAccess` (code/core/src/shared/open-service/toolsets/docs/access.ts:26), `DocsAnchor` (code/core/src/types/modules/indexer.ts:84), `DocsIndexEntry` (code/core/src/types/modules/indexer.ts:91), `DocsIndexInput` (code/core/src/types/modules/indexer.ts:166), `DocsListOutput` (code/core/src/shared/open-service/toolsets/docs/definition.ts:56), `DocsListedEntry` (code/core/src/shared/open-service/toolsets/docs/suggest.ts:5), `DocsManifestEntry` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:70), `DocsManifestMap` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:164), `DocsManifestMapV0` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:103), `DocsManifestMapV1` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:148), `DocsManifestRefEntry` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:57), `DocsOptions` (code/core/src/types/modules/core-common.ts:431), `DocsPreparedPayload` (code/core/src/types/modules/channelApi.ts:39), `DocsRenderFunction` (code/core/src/types/modules/docs.ts:125), `DocsShowOutput` (code/core/src/shared/open-service/toolsets/docs/definition.ts:64), `DocsShowStoryOutput` (code/core/src/shared/open-service/toolsets/docs/definition.ts:81), `DocsSource` (code/core/src/shared/open-service/toolsets/docs/multi-source.ts:23), `DocsToolset` (code/core/src/shared/open-service/toolsets/docs/definition.ts:679), `DocumentWrapper` (code/core/src/components/components/typography/DocumentWrapper.tsx:3), `ESTreeNode` (code/core/src/csf-tools/estree/ast.ts:10), `ElementA11yParameterError` (code/core/src/preview-errors.ts:451), `ElementRef` (code/core/src/instrumenter/types.ts:41), `EmptyIndexError` (code/core/src/preview-errors.ts:173), `EmptyTabContent` (code/core/src/components/components/Tabs/EmptyTabContent.tsx:47), `EnrichCsfOptions` (code/core/src/csf-tools/enrichCsf.ts:13), `Entry` (code/core/src/types/modules/core-common.ts:424), `EntryName` (code/core/src/shared/open-service/toolsets/docs/access.ts:37), `EnvironmentMismatchError` (code/core/src/cli/tools/sdk/errors.ts:57), `ErrorCollector` (code/core/src/telemetry/error-collector.ts:13), `ErrorFormatter` (code/core/src/components/components/ErrorFormatter/ErrorFormatter.tsx:25), `Event` (code/core/src/shared/universal-store/types.ts:58), `EventInfo` (code/core/src/shared/universal-store/types.ts:16), `EventType` (code/core/src/telemetry/types.ts:9), `ExecaCommandErrorData` (code/core/src/server-errors.ts:1431), `ExecaCommandFailedError` (code/core/src/server-errors.ts:1469), `ExecuteCommandOptions` (code/core/src/common/utils/command.ts:23), `Experimental_ChangeDetectionReadiness` (code/core/src/core-server/change-detection/readiness.ts:1), `ExportOrigin` (code/core/src/common/utils/follow-export.ts:8), `ExportReader` (code/core/src/common/utils/follow-export.ts:21), `ExtractProps` (code/core/src/docs-tools/argTypes/docgen/extractDocgenProps.ts:17), `ExtractedJsDoc` (code/core/src/docs-tools/argTypes/jsdocParser.ts:23), `ExtractedJsDocParam` (code/core/src/docs-tools/argTypes/jsdocParser.ts:12), `ExtractedJsDocReturns` (code/core/src/docs-tools/argTypes/jsdocParser.ts:18), `ExtractedProp` (code/core/src/docs-tools/argTypes/docgen/extractDocgenProps.ts:10), `FORCE_REMOUNT` (code/core/src/core-events/index.ts:120), `FORCE_RE_RENDER` (code/core/src/core-events/index.ts:119), `Feature` (code/core/src/types/modules/features.ts:1), `FileChange` (code/core/src/component-meta/types.ts:4), `FileChangeEvent` (code/core/src/shared/open-service/services/module-graph/engine/adapters/types.ts:16), `FileExtensionInfo` (code/core/src/component-meta/parse-tsconfig.ts:35), `FileLockOptions` (code/core/src/common/utils/file-lock.ts:22), `FileOptions` (code/core/src/common/utils/cli.ts:24), `FileSnapshotCache` (code/core/src/component-meta/ProjectFileTracker.ts:4), `FileSystemCache` (code/core/src/common/utils/file-cache.ts:29), `FilterFunction` (code/core/src/types/modules/api.ts:66), `FindPackageVersionsError` (code/core/src/server-errors.ts:1342), `Form` (code/core/src/components/components/Form/Form.tsx:11), `FormatCsfOptions` (code/core/src/csf-tools/CsfFile.ts:1437), `FoundStory` (code/core/src/shared/open-service/toolsets/stories/find-story-ids.ts:11), `FunctionNode` (code/core/src/csf-tools/story-shape/utils.ts:19), `GHOST_STORIES_REQUEST` (code/core/src/core-events/index.ts:168), `GHOST_STORIES_RESPONSE` (code/core/src/core-events/index.ts:169), `GLOBALS_UPDATED` (code/core/src/core-events/index.ts:121), `GenerateNewProjectOnInitError` (code/core/src/server-errors.ts:1131), `GeneratedMap` (code/core/src/csf-tools/estree/editor.ts:32), `GetStorybookData` (code/core/src/cli/getStorybookData.ts:104), `GlobalTypes` (code/core/src/csf/story.ts:164), `Globals` (code/core/src/csf/story.ts:161), `GlobalsUpdatedPayload` (code/core/src/types/modules/channelApi.ts:24), `GoogleFontsDownloadError` (code/core/src/server-errors.ts:970), `GoogleFontsLoadingError` (code/core/src/server-errors.ts:984), `H1` (code/core/src/components/components/typography/elements/H1.tsx:5), `H2` (code/core/src/components/components/typography/elements/H2.tsx:5), `H3` (code/core/src/components/components/typography/elements/H3.tsx:5), `H4` (code/core/src/components/components/typography/elements/H4.tsx:5), `H5` (code/core/src/components/components/typography/elements/H5.tsx:5), `H6` (code/core/src/components/components/typography/elements/H6.tsx:5), `HEARTBEAT_INTERVAL` (code/core/src/channels/websocket/index.ts:33), `HR` (code/core/src/components/components/typography/elements/HR.tsx:3), `HandledError` (code/core/src/common/utils/HandledError.ts:1), `HoleMarks` (code/core/src/docs-tools/snippetTemplate.ts:276), `HolePlace` (code/core/src/docs-tools/snippetTemplate.ts:29), `HoleRef` (code/core/src/docs-tools/snippetTemplate.ts:39), `HostValidationOptions` (code/core/src/core-server/utils/getHostValidationMiddleware.ts:12), `IErrorWithStdErrAndStdOut` (code/core/src/telemetry/sanitize.ts:6), `INSTALL_ERROR_TAIL_LINES` (code/core/src/common/js-package-manager/util.ts:363), `Img` (code/core/src/components/components/typography/elements/Img.tsx:3), `ImplicitActionsDuringRendering` (code/core/src/preview-errors.ts:69), `ImportBinding` (code/core/src/csf-tools/story-shape/imports.ts:3), `ImportBindings` (code/core/src/csf-tools/estree/imports.ts:19), `ImportParser` (code/core/src/shared/open-service/services/module-graph/engine/parser-registry/types.ts:31), `ImportParserContext` (code/core/src/shared/open-service/services/module-graph/engine/parser-registry/types.ts:18), `ImportRef` (code/core/src/csf-tools/story-shape/import-statements.ts:5), `IncludeExcludeOptions` (code/core/src/csf/export-story.ts:5), `IncompatiblePostCssConfigError` (code/core/src/server-errors.ts:1357), `IndexEntry` (code/core/src/types/modules/indexer.ts:98), `IndexEntryLegacy` (code/core/src/types/modules/addons.ts:52), `IndexInput` (code/core/src/types/modules/indexer.ts:172), `IndexInputStats` (code/core/src/types/modules/indexer.ts:100), `IndexedCSFFile` (code/core/src/types/modules/indexer.ts:38), `IndexedStory` (code/core/src/types/modules/indexer.ts:32), `Indexer` (code/core/src/types/modules/indexer.ts:56), `IndexerOptions` (code/core/src/types/modules/indexer.ts:28), `InferTypes` (code/core/src/csf/csf-factories.ts:48), `InitPayload` (code/core/src/telemetry/types.ts:170), `InputType` (code/core/src/csf/story.ts:107), `InstallationMetadata` (code/core/src/common/js-package-manager/types.ts:2), `InterPresetOptions` (code/core/src/common/presets.ts:26), `InvalidBasePathError` (code/core/src/server-errors.ts:749), `InvalidBlockOfPropError` (code/core/src/preview-errors.ts:398), `InvalidChannelPageError` (code/core/src/preview-errors.ts:41), `InvalidFrameworkNameError` (code/core/src/server-errors.ts:92), `InvalidStoriesEntryError` (code/core/src/server-errors.ts:144), `InvokedToolsetOutcome` (code/core/src/shared/open-service/toolset-definition.ts:257), `JSONEditPath` (code/core/src/cli/angular/helpers.ts:38), `JsDocParam` (code/core/src/docs-tools/argTypes/docgen/PropDef.ts:3), `JsDocParsingOptions` (code/core/src/docs-tools/argTypes/jsdocParser.ts:30), `JsDocParsingResult` (code/core/src/docs-tools/argTypes/jsdocParser.ts:34), `JsDocReturns` (code/core/src/docs-tools/argTypes/docgen/PropDef.ts:8), `JsDocTagMap` (code/core/src/csf-tools/jsdoc.ts:5), `JsDocTags` (code/core/src/docs-tools/argTypes/docgen/PropDef.ts:12), `JsPackageManager` (code/core/src/common/js-package-manager/JsPackageManager.ts:109), `JsPackageManagerFactory` (code/core/src/common/js-package-manager/JsPackageManagerFactory.ts:32), `JsonRef` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:13), `KeyboardEventLike` (code/core/src/manager-api/lib/shortcut.ts:14), `KnownToolsets` (code/core/src/shared/open-service/toolset-types.ts:12), `KnownVersion` (code/core/src/common/utils/project-record/project-record.ts:194), `LI` (code/core/src/components/components/typography/elements/LI.tsx:5), `LOCK_FILES` (code/core/src/common/js-package-manager/constants.ts:7), `LazyDocgenMiddlewareOptions` (code/core/src/common/utils/lazy-docgen-middleware.ts:51), `LegacyAnnotatedStoryFn` (code/core/src/csf/story.ts:559), `LegacyStoryAnnotationsOrFn` (code/core/src/csf/story.ts:565), `LegacyStoryFn` (code/core/src/csf/story.ts:309), `Link` (code/core/src/components/components/typography/link/link.tsx:196), `LinkProps` (code/core/src/router/types.ts:23), `Listener` (code/core/src/channels/types.ts:24), `LoadCtx` (code/core/src/shared/open-service/types.ts:304), `LoadOptions` (code/core/src/types/modules/core-common.ts:242), `LoadSelf` (code/core/src/shared/open-service/types.ts:248), `LoadStatus` (code/core/src/shared/open-service/types.ts:115), `LoadedPreset` (code/core/src/types/modules/core-common.ts:168), `LoaderFunction` (code/core/src/csf/story.ts:251), `LocalTools` (code/core/src/cli/tools/sdk/types.ts:149), `Located` (code/core/src/csf-tools/CsfFile.ts:191), `Location` (code/core/src/router/router.tsx:89), `LocationProvider` (code/core/src/router/router.tsx:151), `LogItem` (code/core/src/instrumenter/types.ts:60), `LogLevel` (code/core/src/node-logger/logger/logger.ts:46), `MANAGER_INERT_ATTRIBUTE_CHANGED` (code/core/src/core-events/index.ts:174), `MAX_DEFAULT_VALUE_SUMMARY_LENGTH` (code/core/src/docs-tools/argTypes/utils.ts:4), `MAX_STORIES_TO_SHOW` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/markdown.ts:29), `MAX_SUMMARY_LENGTH` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/extract-docs-summary.ts:4), `MAX_TYPE_SUMMARY_LENGTH` (code/core/src/docs-tools/argTypes/utils.ts:3), `MDX_SERVICE_ID` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:16), `MIN_SUPPORTED_NODE_DESCRIPTION` (code/core/src/common/node-version.ts:43), `MIN_SUPPORTED_NODE_VERSIONS` (code/core/src/common/node-version.ts:13), `MIN_SUPPORTED_TYPES_NODE_RANGE` (code/core/src/common/node-version.ts:38), `MainFileEvaluationError` (code/core/src/server-errors.ts:1062), `MainFileMissingError` (code/core/src/server-errors.ts:1032), `ManifestError` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:28), `ManifestFeatures` (code/core/src/cli/skills/manifest-status.ts:3), `ManifestGetError` (code/core/src/shared/open-service/toolsets/docs/sources.ts:87), `ManifestProvider` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:46), `ManifestStatus` (code/core/src/cli/skills/manifest-status.ts:15), `Manifests` (code/core/src/types/modules/core-common.ts:547), `Match` (code/core/src/router/router.tsx:149), `MdxCompileOptions` (code/addons/docs/src/mdx-loader.ts:5), `MdxDocPayload` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:30), `MdxError` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:19), `MdxFileWithNoCsfReferencesError` (code/core/src/preview-errors.ts:157), `MdxPayload` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:42), `MdxServiceContract` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:73), `MeasureTypes` (code/core/src/measure/types.ts:18), `MemoryRouter` (code/core/src/router/router.tsx:153), `MetaComponentResolution` (code/core/src/common/utils/resolve-meta-component.ts:44), `MetaComponentResolverOptions` (code/core/src/common/utils/resolve-meta-component.ts:61), `MetaInput` (code/core/src/csf/csf-factories.ts:138), `MetaTypes` (code/core/src/csf/csf-factories.ts:150), `Middleware` (code/core/src/types/modules/core-common.ts:312), `MinNodeVersion` (code/core/src/common/node-version.ts:3), `MinimumReleaseAgeHandledError` (code/core/src/server-errors.ts:1181), `MissingAngularJsonError` (code/core/src/server-errors.ts:847), `MissingBuilderError` (code/core/src/server-errors.ts:949), `MissingFrameworkFieldError` (code/core/src/server-errors.ts:76), `MissingRenderToCanvasError` (code/core/src/preview-errors.ts:103), `MissingStoryAfterHmrError` (code/core/src/preview-errors.ts:52), `MissingStoryFromCsfFileError` (code/core/src/preview-errors.ts:204), `MixedFactoryError` (code/core/src/csf-tools/CsfFile.ts:297), `MockCall` (code/core/src/mocking-utils/extract.ts:22), `MockRewriteSourceMap` (code/core/src/mocking-utils/extract.ts:49), `MockUniversalStore` (code/core/src/shared/universal-store/mock.ts:40), `Modal` (code/core/src/components/components/Modal/Modal.tsx:203), `ModalDecorator` (code/core/src/components/components/Modal/Modal.tsx:209), `ModuleExport` (code/core/src/types/modules/story.ts:32), `ModuleExports` (code/core/src/types/modules/story.ts:33), `ModuleGraphService` (code/core/src/shared/open-service/services/module-graph/definition.ts:296), `ModuleImportFn` (code/core/src/types/modules/story.ts:34), `ModuleMockerInterceptor` (code/core/src/mocking-utils/mocker-runtime.js:5), `ModuleResolver` (code/core/src/common/utils/module-resolver.ts:17), `ModuleResolverOptions` (code/core/src/common/utils/module-resolver.ts:7), `MountMustBeDestructuredError` (code/core/src/preview-errors.ts:238), `MultipleMetaError` (code/core/src/csf-tools/CsfFile.ts:286), `NAVIGATE_URL` (code/core/src/core-events/index.ts:122), `NON_AGGREGATED_STATUS_TYPE_IDS` (code/core/src/shared/status-store/index.ts:82), `NamedOrDefaultProjectAnnotations` (code/core/src/types/modules/story.ts:52), `NavigateFunction` (code/core/src/router/types.ts:14), `NavigateOptions` (code/core/src/router/types.ts:12), `NextJsSharpError` (code/core/src/preview-errors.ts:348), `NextjsRouterMocksNotAvailable` (code/core/src/preview-errors.ts:365), `NoFreePortError` (code/core/src/server-errors.ts:1101), `NoMatchingExportError` (code/core/src/server-errors.ts:1015), `NoMetaError` (code/core/src/csf-tools/CsfFile.ts:274), `NoRenderFunctionError` (code/core/src/preview-errors.ts:268), `NoStatsForViteDevError` (code/core/src/server-errors.ts:1317), `NoStoryMatchError` (code/core/src/preview-errors.ts:188), `NoStoryMountedError` (code/core/src/preview-errors.ts:281), `Node` (code/core/src/mocking-utils/esmWalker.ts:44), `NodeLinker` (code/core/src/telemetry/types.ts:145), `NormalizedComponentAnnotations` (code/core/src/types/modules/story.ts:66), `NormalizedProjectAnnotations` (code/core/src/types/modules/story.ts:55), `NormalizedStoriesSpecifier` (code/core/src/types/modules/indexer.ts:20), `NormalizedStoryAnnotations` (code/core/src/types/modules/story.ts:78), `NormalizedStoryDeclaration` (code/core/src/csf-tools/story-shape/normalize-story.ts:7), `NotFoundStory` (code/core/src/shared/open-service/toolsets/stories/find-story-ids.ts:17), `NpmOptions` (code/core/src/cli/NpmOptions.ts:3), `NuxtModuleAddFailedError` (code/core/src/server-errors.ts:1586), `NxProjectDetectedError` (code/core/src/server-errors.ts:62), `OL` (code/core/src/components/components/typography/elements/OL.tsx:15), `OPEN_IN_EDITOR_REQUEST` (code/core/src/core-events/index.ts:172), `OPEN_IN_EDITOR_RESPONSE` (code/core/src/core-events/index.ts:173), `OpenInEditorRequestPayload` (code/core/src/core-events/data/open-in-editor.ts:1), `OpenInEditorResponsePayload` (code/core/src/core-events/data/open-in-editor.ts:3), `OpenServiceAsyncRecipeError` (code/core/src/server-errors.ts:317), `OpenServiceAsyncSchemaError` (code/core/src/server-errors.ts:229), `OpenServiceCyclicStateError` (code/core/src/server-errors.ts:329), `OpenServiceDocgenMissingComponentError` (code/core/src/server-errors.ts:258), `OpenServiceDuplicateRegistrationError` (code/core/src/server-errors.ts:174), `OpenServiceDuplicateToolNameError` (code/core/src/server-errors.ts:728), `OpenServiceDuplicateToolsetError` (code/core/src/server-errors.ts:635), `OpenServiceGitRefError` (code/core/src/server-errors.ts:671), `OpenServiceInternalServiceError` (code/core/src/server-errors.ts:196), `OpenServiceInvalidStaticPathError` (code/core/src/server-errors.ts:218), `OpenServiceInvalidToolsetMethodIdError` (code/core/src/server-errors.ts:713), `OpenServiceLoadedDrainExceededError` (code/core/src/server-errors.ts:247), `OpenServiceMissingChannelError` (code/core/src/server-errors.ts:269), `OpenServiceMissingOriginError` (code/core/src/server-errors.ts:568), `OpenServiceMissingServiceError` (code/core/src/server-errors.ts:185), `OpenServiceMissingToolsetError` (code/core/src/server-errors.ts:624), `OpenServiceModuleGraphUnavailableError` (code/core/src/server-errors.ts:654), `OpenServiceOperationNameCollisionError` (code/core/src/server-errors.ts:557), `OpenServiceRemoteCommandConfigDriftError` (code/core/src/server-errors.ts:306), `OpenServiceRemoteCommandDisconnectedError` (code/core/src/server-errors.ts:282), `OpenServiceRemoteCommandUnhandledError` (code/core/src/server-errors.ts:293), `OpenServiceServicesAppliedTwiceError` (code/core/src/server-errors.ts:612), `OpenServiceStaticSnapshotInvalidError` (code/core/src/manager-errors.ts:94), `OpenServiceStaticSnapshotLoadError` (code/core/src/manager-errors.ts:71), `OpenServiceTestRunTimeoutError` (code/core/src/server-errors.ts:601), `OpenServiceToolsetOutputMismatchError` (code/core/src/server-errors.ts:693), `OpenServiceUnimplementedOperationError` (code/core/src/server-errors.ts:207), `OpenServiceUnknownStoryIdsError` (code/core/src/server-errors.ts:588), `OpenServiceValidationError` (code/core/src/server-errors.ts:161), `OpeningTag` (code/core/src/docs-tools/snippetLayout.ts:18), `OperationDescriptor` (code/core/src/shared/open-service/types.ts:281), `Other` (code/core/src/router/types.ts:7), `OutlineTypes` (code/core/src/outline/types.ts:18), `OverrideSource` (code/core/src/common/js-package-manager/overrides.ts:5), `Overrides` (code/core/src/common/js-package-manager/overrides.ts:2), `P` (code/core/src/components/components/typography/elements/P.tsx:5), `PLAY_FUNCTION_THREW_EXCEPTION` (code/core/src/core-events/index.ts:123), `PRELOAD_ENTRIES` (code/core/src/core-events/index.ts:125), `PREVIEW_BUILDER_PROGRESS` (code/core/src/core-events/index.ts:127), `PREVIEW_INITIALIZED` (code/core/src/core-events/index.ts:126), `PREVIEW_KEYDOWN` (code/core/src/core-events/index.ts:128), `PackageInstallDependencyConflictError` (code/core/src/server-errors.ts:1496), `PackageInstallFailedError` (code/core/src/server-errors.ts:1481), `PackageInstallMissingManifestError` (code/core/src/server-errors.ts:1511), `PackageJsonInfo` (code/core/src/common/js-package-manager/JsPackageManager.ts:103), `PackageJsonWithDepsAndDevDeps` (code/core/src/common/js-package-manager/PackageJson.ts:3), `PackageJsonWithMaybeDeps` (code/core/src/common/js-package-manager/PackageJson.ts:6), `PackageManagerBinaryNotFoundError` (code/core/src/server-errors.ts:1556), `PackageManagerName` (code/core/src/common/js-package-manager/JsPackageManager.ts:29), `PackageMetadata` (code/core/src/common/js-package-manager/types.ts:1), `Parameters` (code/core/src/csf/story.ts:28), `ParseFileArgs` (code/core/src/shared/open-service/services/module-graph/engine/parser-registry/types.ts:8), `ParseJsDoc` (code/core/src/docs-tools/argTypes/jsdocParser.ts:41), `ParsedDocgen` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/parse-react-docgen.ts:8), `ParsedModule` (code/core/src/oxc-parser/types.ts:49), `PartialArgsStoryFn` (code/core/src/types/modules/composedStory.ts:30), `PartialStoryFn` (code/core/src/csf/story.ts:304), `Path` (code/core/src/types/modules/csf.ts:98), `Payload` (code/core/src/telemetry/types.ts:127), `PayloadErrorHandler` (code/core/src/telemetry/index.ts:128), `PayloadFactory` (code/core/src/telemetry/types.ts:131), `PayloadInput` (code/core/src/telemetry/types.ts:133), `Placeholder` (code/core/src/components/components/placeholder/placeholder.tsx:22), `PlayFunction` (code/core/src/csf/story.ts:295), `PlaywrightInstallFailedError` (code/core/src/server-errors.ts:1571), `PnpmIgnoredBuildsError` (code/core/src/server-errors.ts:1526), `PnpmNoTtyModulesDirError` (code/core/src/server-errors.ts:1541), `PnpmNodeLinker` (code/core/src/telemetry/types.ts:141), `Popover` (code/core/src/components/components/Popover/Popover.tsx:101), `PopoverProps` (code/core/src/components/components/Popover/Popover.tsx:10), `PopoverProvider` (code/core/src/components/components/Popover/PopoverProvider.tsx:67), `PopoverProviderProps` (code/core/src/components/components/Popover/PopoverProvider.tsx:11), `PopperPlacement` (code/core/src/components/components/shared/overlayHelpers.tsx:25), `Positioned` (code/core/src/mocking-utils/esmWalker.ts:39), `PostMessageTransport` (code/core/src/channels/postmessage/index.ts:75), `Pre` (code/core/src/components/components/typography/elements/Pre.tsx:5), `PreloadEntriesPayload` (code/core/src/core-events/data/preload.ts:5), `PreloadSource` (code/core/src/core-events/data/preload.ts:3), `PreparedMeta` (code/core/src/types/modules/story.ts:117), `PreparedStory` (code/core/src/types/modules/story.ts:99), `Preset` (code/core/src/types/modules/core-common.ts:416), `PresetConfig` (code/core/src/types/modules/core-common.ts:174), `PresetProperty` (code/core/src/types/modules/core-common.ts:987), `PresetPropertyFn` (code/core/src/types/modules/core-common.ts:991), `PresetValue` (code/core/src/types/modules/core-common.ts:985), `Presets` (code/core/src/types/modules/core-common.ts:107), `PreviewAddon` (code/core/src/csf/csf-factories.ts:91), `PreviewAddonEntry` (code/core/src/csf/csf-factories.ts:46), `PreviewAnnotation` (code/core/src/types/modules/core-common.ts:1003), `PreviewStoriesOutput` (code/core/src/shared/open-service/toolsets/stories/definition.ts:53), `PrintHole` (code/core/src/docs-tools/snippetTemplate.ts:61), `ProcessInfo` (code/core/src/common/utils/process-ancestry.ts:4), `ProgramBackedProject` (code/core/src/component-meta/ProgramBackedProject.ts:39), `ProgramLike` (code/core/src/component-meta/ProgramBackedProject.ts:15), `ProgramProvider` (code/core/src/component-meta/ProgramBackedProject.ts:21), `ProgressSpinner` (code/core/src/components/components/ProgressSpinner/ProgressSpinner.tsx:66), `ProjectAnnotations` (code/core/src/csf/story.ts:414), `ProjectAnnotationsAlreadyAppliedError` (code/core/src/preview-errors.ts:429), `ProjectCommandLine` (code/core/src/component-meta/types.ts:20), `ProjectFileTracker` (code/core/src/component-meta/ProjectFileTracker.ts:13), `ProjectObservation` (code/core/src/core-server/utils/observe-project.ts:20), `ProjectRecord` (code/core/src/common/utils/project-record/project-record.ts:36), `ProjectRecordAnswer` (code/core/src/common/utils/project-record/project-record.ts:24), `ProjectRecordDecision` (code/core/src/common/utils/project-record/project-record.ts:26), `ProjectRecordReadResult` (code/core/src/common/utils/project-record/project-record.ts:56), `ProjectType` (code/core/src/cli/projectTypes.ts:1), `PromptCancelReason` (code/core/src/node-logger/prompts/prompt-provider-base.ts:42), `PropDef` (code/core/src/docs-tools/argTypes/docgen/PropDef.ts:25), `PropDefaultValue` (code/core/src/docs-tools/argTypes/docgen/PropDef.ts:23), `PropSummaryValue` (code/core/src/docs-tools/argTypes/docgen/PropDef.ts:17), `PropType` (code/core/src/docs-tools/argTypes/docgen/PropDef.ts:22), `PropsExtractor` (code/core/src/docs-tools/argTypes/docgen/types.ts:6), `ProviderDocsAccessOptions` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:52), `ProviderDoesNotExtendBaseProviderError` (code/core/src/manager-errors.ts:24), `Query` (code/core/src/shared/open-service/types.ts:194), `QueryCtx` (code/core/src/shared/open-service/types.ts:298), `QueryDefinition` (code/core/src/shared/open-service/types.ts:345), `QueryFunctions` (code/core/src/shared/open-service/types.ts:207), `QuerySelf` (code/core/src/shared/open-service/types.ts:236), `QueryState` (code/core/src/shared/open-service/types.ts:131), `QueryStatus` (code/core/src/shared/open-service/types.ts:105), `QueuedEvent` (code/core/src/telemetry/index.ts:53), `REACT_BUILDER_DOCGEN_PACKAGES` (code/renderers/react/src/builder-docgen.ts:17), `REACT_DOCGEN_FALLBACK_RANGE` (code/core/src/common/utils/typescript-7-react-docgen-fallback.ts:4), `REF_MANIFEST_FETCH_TIMEOUT_MS` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:103), `REGISTER_SUBSCRIPTION` (code/core/src/core-events/index.ts:129), `RENDERERS_WITH_TYPESCRIPT_DOCGEN` (code/core/src/common/utils/typescript-for-docgen.ts:31), `REQUEST_WHATS_NEW_DATA` (code/core/src/core-events/index.ts:159), `RERUN_OUTSIDE_SANDBOX` (code/core/src/common/utils/blocked-network.ts:48), `RESET_STORY_ARGS` (code/core/src/core-events/index.ts:130), `RESULT_WHATS_NEW_DATA` (code/core/src/core-events/index.ts:160), `REVIEW_EVENTS` (code/core/src/shared/review/events.ts:8), `REVIEW_NAMESPACE` (code/core/src/shared/review/events.ts:2), `REVIEW_STATUS_TYPE_ID` (code/core/src/shared/status-store/index.ts:75), `ReExportEntry` (code/core/src/oxc-parser/types.ts:31), `ReactBuilderDocgenPackage` (code/renderers/react/src/builder-docgen.ts:28), `ReactDocgenOptions` (code/renderers/react/src/docgen/docgen-worker.ts:28), `ReactNativeOnDevicePeerMismatchError` (code/core/src/server-errors.ts:1601), `RecordDate` (code/core/src/common/utils/project-record/project-record.ts:14), `Ref` (code/core/src/types/modules/core-common.ts:181), `ReferenceContext` (code/core/src/csf-tools/story-shape/resolve-members.ts:44), `ReferenceModule` (code/core/src/csf-tools/story-shape/resolve-members.ts:37), `RemoveAddonOptions` (code/core/src/common/utils/remove.ts:10), `RenderContext` (code/core/src/types/modules/story.ts:136), `RenderContextCallbacks` (code/core/src/types/modules/docs.ts:14), `RenderData` (code/core/src/router/types.ts:21), `RenderFunction` (code/core/src/csf-tools/story-shape/render.ts:13), `RenderPhase` (code/core/src/preview-api/modules/preview-web/render/StoryRender.ts:37), `RenderResolution` (code/core/src/csf-tools/story-shape/render.ts:26), `RenderToCanvas` (code/core/src/types/modules/story.ts:38), `Renderer` (code/core/src/csf/story.ts:198), `RendererName` (code/core/src/types/modules/core-common.ts:46), `RequestData` (code/core/src/core-events/data/request-response.ts:1), `RequestResponseError` (code/core/src/manager-api/lib/request-response.ts:4), `RequiresOwnMcpError` (code/core/src/shared/open-service/toolsets/docs/sources.ts:73), `RequiresOwnMcpNotice` (code/core/src/shared/open-service/toolsets/docs/sources.ts:24), `ResetWrapper` (code/core/src/components/components/typography/ResetWrapper.tsx:12), `ResolveImportOptions` (code/core/src/common/utils/interpret-files.ts:27), `ResolvedArgValue` (code/core/src/csf-tools/story-shape/resolve-arg-value.ts:26), `ResolvedDocsEntry` (code/core/src/shared/open-service/toolsets/docs/access.ts:22), `ResolvedMembers` (code/core/src/csf-tools/story-shape/resolve-members.ts:21), `ResolvedMetaComponent` (code/core/src/common/utils/resolve-meta-component.ts:22), `ResolvedModuleExport` (code/core/src/types/modules/docs.ts:47), `ResolvedModuleExportFromType` (code/core/src/types/modules/docs.ts:34), `ResolvedModuleExportType` (code/core/src/types/modules/docs.ts:24), `ResolvedStoryArgs` (code/core/src/csf-tools/story-shape/resolve-story-args.ts:19), `ResponseData` (code/core/src/core-events/data/request-response.ts:6), `ReviewCollection` (code/core/src/shared/review/review-state.ts:12), `ReviewState` (code/core/src/shared/review/review-state.ts:18), `RewriteSbMockImportCallsOptions` (code/core/src/mocking-utils/extract.ts:63), `Route` (code/core/src/router/router.tsx:149), `RouterData` (code/core/src/router/types.ts:16), `RunEnvironment` (code/core/src/telemetry/run-environment.ts:7), `RuntimeService` (code/core/src/shared/open-service/types.ts:521), `SAVE_STORY_REQUEST` (code/core/src/core-events/index.ts:164), `SAVE_STORY_RESPONSE` (code/core/src/core-events/index.ts:165), `SBArrayType` (code/core/src/csf/SBType.ts:10), `SBEnumType` (code/core/src/csf/SBType.ts:23), `SBIntersectionType` (code/core/src/csf/SBType.ts:28), `SBLiteralType` (code/core/src/csf/SBType.ts:36), `SBNodeType` (code/core/src/csf/SBType.ts:14), `SBObjectType` (code/core/src/csf/SBType.ts:19), `SBOtherType` (code/core/src/csf/SBType.ts:44), `SBScalarType` (code/core/src/csf/SBType.ts:6), `SBTupleType` (code/core/src/csf/SBType.ts:40), `SBType` (code/core/src/csf/SBType.ts:49), `SBUnionType` (code/core/src/csf/SBType.ts:32), `SCHEMA_VERSION` (code/core/src/common/utils/project-record/project-record.ts:33), `SELECT_STORY` (code/core/src/core-events/index.ts:131), `SERVER_CHANNEL_PATH` (code/core/src/channels/websocket/index.ts:34), `SESSION_TIMEOUT` (code/core/src/telemetry/session-id.ts:5), `SET_CONFIG` (code/core/src/core-events/index.ts:132), `SET_CURRENT_STORY` (code/core/src/core-events/index.ts:133), `SET_FILTER` (code/core/src/core-events/index.ts:134), `SET_GLOBALS` (code/core/src/core-events/index.ts:135), `SET_INDEX` (code/core/src/core-events/index.ts:136), `SET_STORIES` (code/core/src/core-events/index.ts:137), `SET_WHATS_NEW_CACHE` (code/core/src/core-events/index.ts:161), `SHARED_STATE_CHANGED` (code/core/src/core-events/index.ts:138), `SHARED_STATE_SET` (code/core/src/core-events/index.ts:139), `SHARE_ISOLATE_MODE` (code/core/src/core-events/index.ts:175), `SIDEBAR_FILTER_CHANGED` (code/core/src/core-events/index.ts:177), `SIDEBAR_OPEN_CONTEXT_MENU` (code/core/src/core-events/index.ts:142), `SKILLS` (code/core/src/cli/skills/content/skills.ts:16), `SKILL_IDS` (code/core/src/cli/skills/content/skills.ts:6), `SNIPPET_INDENT` (code/core/src/docs-tools/snippetLayout.ts:5), `SNIPPET_PRINT_WIDTH` (code/core/src/docs-tools/snippetLayout.ts:2), `SNIPPET_RENDERED` (code/core/src/docs-tools/shared.ts:8), `STORIES_COLLAPSE_ALL` (code/core/src/core-events/index.ts:140), `STORIES_EXPAND_ALL` (code/core/src/core-events/index.ts:141), `STORYBOOK_PACKAGE_NAMES` (code/core/src/common/js-package-manager/util.ts:16), `STORYBOOK_PACKAGE_PATTERNS` (code/core/src/common/js-package-manager/util.ts:22), `STORYBOOK_VERSION_SPECIFIER_ENV` (code/core/src/common/utils/resolve-storybook-version-specifier.ts:5), `STORY_ARGS_UPDATED` (code/core/src/core-events/index.ts:143), `STORY_CHANGED` (code/core/src/core-events/index.ts:144), `STORY_ERRORED` (code/core/src/core-events/index.ts:145), `STORY_FILE_TEST_REGEXP` (code/core/src/common/utils/select-component-entry.ts:15), `STORY_FINISHED` (code/core/src/core-events/index.ts:151), `STORY_HOT_UPDATED` (code/core/src/core-events/index.ts:155), `STORY_INDEX_INVALIDATED` (code/core/src/core-events/index.ts:146), `STORY_MISSING` (code/core/src/core-events/index.ts:147), `STORY_PREPARED` (code/core/src/core-events/index.ts:148), `STORY_RENDERED` (code/core/src/core-events/index.ts:150), `STORY_RENDER_PHASE_CHANGED` (code/core/src/core-events/index.ts:149), `STORY_SPECIFIED` (code/core/src/core-events/index.ts:152), `STORY_THREW_EXCEPTION` (code/core/src/core-events/index.ts:153), `STORY_UNCHANGED` (code/core/src/core-events/index.ts:154), `SUPPORTED_ESLINT_EXTENSIONS` (code/core/src/cli/eslintPlugin.ts:30), `SaveStoryRequestPayload` (code/core/src/core-events/data/save-story.ts:1), `SaveStoryResponsePayload` (code/core/src/core-events/data/save-story.ts:8), `SavingGlobalSettingsFileError` (code/core/src/server-errors.ts:1388), `SchemaDescriptor` (code/core/src/shared/open-service/types.ts:39), `ScopeInfo` (code/core/src/csf-tools/estree/scope.ts:67), `ScrollArea` (code/core/src/components/components/ScrollArea/ScrollArea.tsx:95), `SecurityConfig` (code/core/src/types/modules/core-common.ts:732), `Select` (code/core/src/components/components/Select/Select.tsx:204), `SelectStoryPayload` (code/core/src/types/modules/channelApi.ts:13), `SemVer` (code/core/src/common/utils/project-record/project-record.ts:11), `Separator` (code/core/src/components/components/Bar/Separator.tsx:9), `SeparatorOptions` (code/core/src/csf/csf-utils.ts:45), `ServerApp` (code/core/src/types/modules/core-common.ts:318), `ServerInstructionsInputs` (code/core/src/cli/skills/content/build-workflow-instructions.ts:5), `ServerServiceRegistration` (code/core/src/shared/open-service/types.ts:547), `ServiceDefinition` (code/core/src/shared/open-service/types.ts:443), `ServiceDescriptor` (code/core/src/shared/open-service/types.ts:290), `ServiceId` (code/core/src/shared/open-service/types.ts:10), `ServiceInstance` (code/core/src/shared/open-service/types.ts:475), `ServiceInstanceOf` (code/core/src/shared/open-service/types.ts:499), `ServiceRegistrationOptions` (code/core/src/shared/open-service/types.ts:534), `ServiceRegistryApi` (code/core/src/shared/open-service/types.ts:512), `ServiceState` (code/core/src/shared/open-service/types.ts:31), `ServiceSummary` (code/core/src/shared/open-service/types.ts:274), `SetGlobalsPayload` (code/core/src/types/modules/channelApi.ts:18), `Settings` (code/core/src/cli/globalSettings.ts:106), `SetupAddonInConfigOptions` (code/core/src/common/utils/setup-addon-in-config.ts:8), `SkillId` (code/core/src/cli/skills/content/skills.ts:14), `SkillsInstallResult` (code/core/src/cli/installSkills.ts:26), `SkillsSource` (code/core/src/cli/installSkills.ts:24), `SnippetTemplate` (code/core/src/docs-tools/snippetTemplate.ts:23), `SourceEditor` (code/core/src/csf-tools/estree/editor.ts:90), `SourceEdits` (code/core/src/csf-tools/estree/editor.ts:47), `SourceListing` (code/core/src/shared/open-service/toolsets/docs/sources.ts:33), `SourceLocation` (code/core/src/csf-tools/estree/ast.ts:13), `SourceSnippetRuntime` (code/core/src/docs-tools/storyDocsCodePanel.ts:20), `SourceType` (code/core/src/docs-tools/shared.ts:10), `Spaced` (code/core/src/components/components/spaced/Spaced.tsx:63), `Span` (code/core/src/components/components/typography/elements/Span.tsx:5), `SpawnFailedError` (code/core/src/cli/tools/sdk/errors.ts:70), `SpinnerInstance` (code/core/src/node-logger/prompts/prompt-provider-base.ts:53), `StatelessTab` (code/core/src/components/components/Tabs/StatelessTab.tsx:57), `StatelessTabList` (code/core/src/components/components/Tabs/StatelessTabList.tsx:66), `StatelessTabListProps` (code/core/src/components/components/Tabs/StatelessTabList.tsx:62), `StatelessTabPanel` (code/core/src/components/components/Tabs/StatelessTabPanel.tsx:30), `StatelessTabPanelProps` (code/core/src/components/components/Tabs/StatelessTabPanel.tsx:9), `StatelessTabProps` (code/core/src/components/components/Tabs/StatelessTab.tsx:7), `StatelessTabsView` (code/core/src/components/components/Tabs/StatelessTabsView.tsx:31), `StatelessTabsViewProps` (code/core/src/components/components/Tabs/StatelessTabsView.tsx:27), `StaticMeta` (code/core/src/csf-tools/CsfFile.ts:319), `StaticStore` (code/core/src/shared/open-service/types.ts:4), `StaticStory` (code/core/src/csf-tools/CsfFile.ts:326), `Stats` (code/core/src/types/modules/core-common.ts:198), `Status` (code/core/src/shared/status-store/index.ts:64), `StatusByTypeId` (code/core/src/shared/status-store/index.ts:61), `StatusStore` (code/core/src/shared/status-store/index.ts:114), `StatusStoreByTypeId` (code/core/src/shared/status-store/index.ts:130), `StatusTypeId` (code/core/src/shared/status-store/index.ts:60), `StatusTypeIdMismatchError` (code/core/src/manager-errors.ts:51), `StatusValue` (code/core/src/shared/status-store/index.ts:9), `StatusesByStoryIdAndTypeId` (code/core/src/shared/status-store/index.ts:62), `StepFunction` (code/core/src/csf/story.ts:290), `StepLabel` (code/core/src/csf/story.ts:288), `StepRunner` (code/core/src/csf/story.ts:334), `StoreOptions` (code/core/src/manager-api/store.ts:55), `Store_CSFExports` (code/core/src/types/modules/composedStory.ts:23), `StoriesEntry` (code/core/src/types/modules/indexer.ts:18), `StoriesSpecifier` (code/core/src/types/modules/indexer.ts:6), `StoriesWithPartialProps` (code/core/src/types/modules/composedStory.ts:60), `StoryAnnotations` (code/core/src/csf/story.ts:538), `StoryAnnotationsOrFn` (code/core/src/csf/story.ts:575), `StoryArgs` (code/core/src/shared/open-service/services/story-docs/live-snippet.ts:19), `StoryArgsResolver` (code/core/src/csf-tools/story-shape/resolve-story-args.ts:32), `StoryContextForEnhancers` (code/core/src/csf/story.ts:221), `StoryContextUpdate` (code/core/src/csf/story.ts:241), `StoryContextWithArgTypes` (code/core/src/types/modules/story.ts:132), `StoryData` (code/core/src/router/utils.ts:10), `StoryDoc` (code/core/src/shared/open-service/services/story-docs/types.ts:23), `StoryDocsById` (code/core/src/shared/open-service/services/story-docs/types.ts:47), `StoryDocsCodePanelParameters` (code/core/src/docs-tools/storyDocsCodePanel.ts:3), `StoryDocsError` (code/core/src/shared/open-service/services/story-docs/types.ts:17), `StoryDocsPayload` (code/core/src/shared/open-service/services/story-docs/types.ts:55), `StoryDocsProvider` (code/core/src/shared/open-service/services/story-docs/types.ts:76), `StoryDocsProviderInput` (code/core/src/shared/open-service/services/story-docs/types.ts:12), `StoryDocsProviderPreset` (code/core/src/shared/open-service/services/story-docs/types.ts:91), `StoryDocsService` (code/core/src/shared/open-service/services/story-docs/definition.ts:183), `StoryFilePatterns` (code/core/src/component-meta/types.ts:43), `StoryFinishedPayload` (code/core/src/core-events/data/phases.ts:3), `StoryId` (code/core/src/csf/story.ts:11), `StoryIdentifier` (code/core/src/csf/story.ts:18), `StoryIndex` (code/core/src/types/modules/indexer.ts:185), `StoryIndexAccess` (code/core/src/shared/open-service/toolsets/stories/definition.ts:146), `StoryIndexEntry` (code/core/src/types/modules/indexer.ts:74), `StoryIndexFetchError` (code/core/src/preview-errors.ts:137), `StoryIndexGenerator` (code/core/src/core-server/utils/StoryIndexGenerator.ts:139), `StoryIndexInput` (code/core/src/types/modules/indexer.ts:158), `StoryIndexV3` (code/core/src/types/modules/indexer.ts:180), `StoryInput` (code/core/src/shared/open-service/toolsets/stories/story-input.ts:69), `StoryName` (code/core/src/csf/story.ts:14), `StoryPreparedPayload` (code/core/src/types/modules/channelApi.ts:31), `StoryReferenceResolver` (code/core/src/csf-tools/story-shape/resolve-members.ts:59), `StoryReferenceResolverOptions` (code/core/src/csf-tools/story-shape/reference-context.ts:10), `StoryReferences` (code/core/src/csf-tools/story-shape/resolve-members.ts:62), `StoryRenderOptions` (code/core/src/types/modules/docs.ts:19), `StoryStoreAccessedBeforeInitializationError` (code/core/src/preview-errors.ts:223), `StoryTest` (code/core/src/csf-tools/CsfFile.ts:336), `StoryTestResult` (code/core/src/shared/utils/test-result-types.ts:1), `StoryTestResultHistory` (code/core/src/shared/utils/test-result-types.ts:19), `StoryTestResultHistoryEntry` (code/core/src/shared/utils/test-result-types.ts:15), `StorybookAddon` (code/core/src/telemetry/types.ts:60), `StorybookBuilderTarget` (code/core/src/cli/angular/helpers.ts:74), `StorybookConfigOptions` (code/core/src/types/modules/core-common.ts:300), `StorybookConfigRaw` (code/core/src/types/modules/core-common.ts:765), `StorybookCoverageReporterOptions` (code/addons/vitest/src/node/coverage-reporter.ts:7), `StorybookDevServerDisconnectedError` (code/core/src/server-errors.ts:1116), `StorybookError` (code/core/src/storybook-error.ts:25), `StorybookFeatures` (code/core/src/types/modules/core-common.ts:564), `StorybookIcon` (code/core/src/components/brand/StorybookIcon.tsx:3), `StorybookInstallContext` (code/core/src/common/js-package-manager/util.ts:12), `StorybookInternalParameters` (code/core/src/types/modules/csf.ts:93), `StorybookLogo` (code/core/src/components/brand/StorybookLogo.tsx:7), `StorybookMetadata` (code/core/src/telemetry/types.ts:64), `StorybookParameters` (code/core/src/types/modules/csf.ts:72), `StorybookTypes` (code/core/src/types/modules/csf.ts:89), `StrictArgTypes` (code/core/src/csf/story.ts:159), `StrictArgs` (code/core/src/csf/story.ts:153), `StrictInputType` (code/core/src/csf/story.ts:144), `StrictParameters` (code/core/src/csf/story.ts:32), `StyledConsoleLogger` (code/core/src/node-logger/logger/console.ts:340), `SubcomponentManifest` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/manifest-types.ts:82), `SupportedBuilder` (code/core/src/types/modules/builders.ts:1), `SupportedFramework` (code/core/src/types/modules/frameworks.ts:2), `SupportedLanguage` (code/core/src/components/components/syntaxhighlighter/syntaxhighlighter-types.ts:31), `SupportedRenderer` (code/core/src/types/modules/renderers.ts:1), `SvelteViteWithSvelteKitError` (code/core/src/server-errors.ts:1000), `SyncPayload` (code/core/src/instrumenter/types.ts:66), `SyntaxHighlighter` (code/core/src/components/components/syntaxhighlighter/lazy-syntaxhighlighter.tsx:52), `SyntaxHighlighterFormatTypes` (code/core/src/components/components/syntaxhighlighter/syntaxhighlighter-types.ts:24), `SyntaxHighlighterProps` (code/core/src/components/components/syntaxhighlighter/syntaxhighlighter-types.ts:47), `SyntaxHighlighterRendererProps` (code/core/src/components/components/syntaxhighlighter/syntaxhighlighter-types.ts:5), `TELEMETRY_ERROR` (code/core/src/core-events/index.ts:163), `TOGGLE_WHATS_NEW_NOTIFICATIONS` (code/core/src/core-events/index.ts:162), `TT` (code/core/src/components/components/typography/elements/TT.tsx:5), `TabList` (code/core/src/components/components/Tabs/TabList.tsx:150), `TabListProps` (code/core/src/components/components/Tabs/TabList.tsx:146), `TabPanel` (code/core/src/components/components/Tabs/TabPanel.tsx:34), `TabPanelProps` (code/core/src/components/components/Tabs/TabPanel.tsx:12), `TabProps` (code/core/src/components/components/Tabs/TabsView.tsx:14), `Table` (code/core/src/components/components/typography/elements/Table.tsx:5), `TabsView` (code/core/src/components/components/Tabs/TabsView.tsx:105), `TabsViewProps` (code/core/src/components/components/Tabs/TabsView.tsx:63), `TagAttribute` (code/core/src/docs-tools/snippetLayout.ts:15), `TagOptions` (code/core/src/types/modules/core-common.ts:466), `TagPosition` (code/core/src/docs-tools/snippetLayout.ts:27), `TagsOptions` (code/core/src/types/modules/core-common.ts:483), `Task` (code/addons/vitest/src/vitest-plugin/setup-file.ts:22), `TaskLogInstance` (code/core/src/node-logger/prompts/prompt-provider-base.ts:61), `TeardownRenderToCanvas` (code/core/src/types/modules/story.ts:37), `TelemetryData` (code/core/src/telemetry/types.ts:158), `TelemetryEvent` (code/core/src/telemetry/types.ts:164), `TemplateHole` (code/core/src/docs-tools/snippetTemplate.ts:43), `TemplateParts` (code/core/src/csf-tools/story-shape/utils.ts:21), `TestBuildConfig` (code/core/src/types/modules/core-common.ts:460), `TestBuildFlags` (code/core/src/types/modules/core-common.ts:438), `TestFunction` (code/core/src/csf/story.ts:299), `TestProviderId` (code/core/src/shared/test-provider-store/index.ts:16), `TestProviderState` (code/core/src/shared/test-provider-store/index.ts:11), `TestProviderStateByProviderId` (code/core/src/shared/test-provider-store/index.ts:17), `TestProviderStoreById` (code/core/src/shared/test-provider-store/index.ts:199), `TestTypes` (code/core/src/test/preview.ts:156), `ToggleButton` (code/core/src/components/components/ToggleButton/ToggleButton.tsx:16), `ToolAvailability` (code/core/src/cli/skills/availability.ts:8), `Toolbar` (code/core/src/components/components/Toolbar/Toolbar.tsx:37), `Tools` (code/core/src/cli/tools/sdk/types.ts:158), `ToolsAttachGateReason` (code/core/src/cli/tools/sdk/errors.ts:134), `ToolsCallOptions` (code/core/src/cli/tools/sdk/types.ts:99), `ToolsClientInfo` (code/core/src/cli/tools/sdk/types.ts:19), `ToolsDescribeOptions` (code/core/src/cli/tools/sdk/types.ts:94), `ToolsHostKind` (code/core/src/cli/tools/sdk/types.ts:16), `ToolsMode` (code/core/src/cli/tools/sdk/types.ts:14), `ToolsRuntime` (code/core/src/cli/tools/sdk/local-runtime.ts:30), `ToolsRuntimeError` (code/core/src/cli/tools/sdk/errors.ts:99), `ToolsRuntimeErrorReason` (code/core/src/cli/tools/sdk/errors.ts:83), `ToolsSiblingInstance` (code/core/src/cli/tools/sdk/types.ts:41), `ToolsStorybookInfo` (code/core/src/cli/tools/sdk/types.ts:50), `ToolsetCatalog` (code/core/src/cli/tools/sdk/types.ts:89), `ToolsetCatalogEntry` (code/core/src/cli/tools/sdk/types.ts:82), `ToolsetCatalogMethod` (code/core/src/cli/tools/sdk/types.ts:69), `ToolsetCtx` (code/core/src/shared/open-service/toolset-definition.ts:18), `ToolsetDefinition` (code/core/src/shared/open-service/toolset-definition.ts:149), `ToolsetGetService` (code/core/src/shared/open-service/toolset-definition.ts:14), `ToolsetJsonSchema` (code/core/src/cli/tools/sdk/json-schema.ts:6), `ToolsetMethod` (code/core/src/shared/open-service/toolset-definition.ts:104), `ToolsetMethodDescription` (code/core/src/shared/open-service/toolset-definition.ts:44), `ToolsetMethodId` (code/core/src/shared/open-service/toolset-names.ts:5), `ToolsetMethodReport` (code/core/src/shared/open-service/toolset-definition.ts:249), `ToolsetObjectOutputSchema` (code/core/src/shared/open-service/toolset-definition.ts:85), `ToolsetOutcome` (code/core/src/shared/open-service/toolset-definition.ts:62), `ToolsetTelemetryReport` (code/core/src/shared/open-service/toolset-definition.ts:34), `ToolsetTransport` (code/core/src/shared/open-service/toolset-definition.ts:8), `Tooltip` (code/core/src/components/components/tooltip/Tooltip.tsx:7), `TooltipNote` (code/core/src/components/components/tooltip/TooltipNote.tsx:42), `TooltipNoteProps` (code/core/src/components/components/tooltip/TooltipNote.tsx:33), `TooltipProps` (code/core/src/components/components/tooltip/Tooltip.tsx:5), `TooltipProvider` (code/core/src/components/components/tooltip/TooltipProvider.tsx:180), `TooltipProviderProps` (code/core/src/components/components/tooltip/TooltipProvider.tsx:11), `TsconfigParserModule` (code/core/src/component-meta/parse-tsconfig.ts:9), `TypeScriptDocgenApi` (code/core/src/common/utils/typescript-for-docgen.ts:38), `TypeScriptMissingForDocgenError` (code/core/src/server-errors.ts:451), `TypeScriptPackageForDocgen` (code/core/src/common/utils/typescript-for-docgen.ts:124), `TypeScriptSpecifierForDocgen` (code/core/src/common/utils/typescript-for-docgen.ts:77), `TypeScriptWithoutCompilerApiError` (code/core/src/server-errors.ts:474), `TypeSystem` (code/core/src/docs-tools/argTypes/docgen/types.ts:51), `TypedMetaArgKeys` (code/core/src/csf/csf-factories.ts:167), `TypescriptOptions` (code/core/src/types/modules/core-common.ts:370), `UL` (code/core/src/components/components/typography/elements/UL.tsx:15), `UNHANDLED_ERRORS_WHILE_PLAYING` (code/core/src/core-events/index.ts:124), `UPDATE_GLOBALS` (code/core/src/core-events/index.ts:156), `UPDATE_QUERY_PARAMS` (code/core/src/core-events/index.ts:157), `UPDATE_STORY_ARGS` (code/core/src/core-events/index.ts:158), `UncaughtManagerError` (code/core/src/manager-errors.ts:35), `UniversalStore` (code/core/src/shared/universal-store/index.ts:82), `UnknownArgTypesError` (code/core/src/preview-errors.ts:378), `UnprintableArgError` (code/core/src/docs-tools/snippetTemplate.ts:81), `UnsupportedViewportDimensionError` (code/core/src/preview-errors.ts:409), `UpgradeStorybookConfigDirNotFoundError` (code/core/src/server-errors.ts:1288), `UpgradeStorybookToLowerVersionError` (code/core/src/server-errors.ts:1252), `UpgradeStorybookUnknownCurrentVersionError` (code/core/src/server-errors.ts:1273), `UseCopyButtonOptions` (code/core/src/shared/useCopyButton.ts:13), `UseCopyButtonResult` (code/core/src/shared/useCopyButton.ts:30), `UseStatusStore` (code/core/src/shared/status-store/index.ts:136), `UseTestProviderStore` (code/core/src/shared/test-provider-store/index.ts:330), `V3CompatIndexEntry` (code/core/src/types/modules/indexer.ts:174), `VersionCheck` (code/core/src/types/modules/core-common.ts:190), `ViewMode` (code/core/src/csf/story.ts:249), `ViteModuleGraphSubscriptionError` (code/core/src/server-errors.ts:1331), `WebRenderer` (code/core/src/types/modules/story.ts:28), `WebpackCompilationError` (code/core/src/server-errors.ts:800), `WebpackInvocationError` (code/core/src/server-errors.ts:781), `WebpackMissingPreviewTemplateError` (code/core/src/server-errors.ts:832), `WebpackMissingStatsError` (code/core/src/server-errors.ts:764), `WebsocketTransport` (code/core/src/channels/websocket/index.ts:38), `WhatsNewCache` (code/core/src/core-events/data/whats-new.ts:1), `WhatsNewData` (code/core/src/core-events/data/whats-new.ts:6), `WithRenderArgs` (code/core/src/csf/csf-factories.ts:176), `WorkerGatedStoryDocsProviderOptions` (code/core/src/shared/open-service/services/story-docs/provider.ts:15), `WrittenTag` (code/core/src/docs-tools/snippetLayout.ts:84), `YarnNodeLinker` (code/core/src/telemetry/types.ts:139), `YarnPnpNotSupportedError` (code/core/src/server-errors.ts:1301), `Zoom` (code/core/src/components/components/Zoom/Zoom.tsx:4), `__STORYBOOK_GLOBAL_THIS_ACCESSOR__` (code/core/src/mocking-utils/automock.ts:13), `_clearGlobalSettings` (code/core/src/cli/globalSettings.ts:98), `adaptCoreComponent` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/adapt-core-manifest.ts:47), `adaptCoreDoc` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/adapt-core-manifest.ts:42), `adaptCoreStories` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/adapt-core-manifest.ts:31), `addExtensionsToRelativeImports` (code/core/src/bin/loader.ts:113), `addReactDocgenFallback` (code/core/src/common/utils/typescript-7-react-docgen-fallback.ts:10), `addToDevDependenciesIfNotPresent` (code/core/src/cli/helpers.ts:51), `addToGlobalContext` (code/core/src/telemetry/telemetry.ts:20), `adjustTemplate` (code/core/src/cli/helpers.ts:177), `analyzeMdx` (code/core/src/core-server/utils/analyze-mdx.ts:292), `analyzeTestResults` (code/core/src/shared/utils/analyze-test-results.ts:124), `anyKey` (code/core/src/csf-tools/CsfObjectPath.ts:42), `appendStatement` (code/core/src/csf-tools/estree/editor.ts:1559), `appendToList` (code/core/src/csf-tools/estree/editor.ts:1187), `applyDecorators` (code/renderers/react/src/docs/applyDecorators.ts:7), `argChanges` (code/core/src/docs-tools/snippetTemplate.ts:120), `argTypesEnhancers` (code/renderers/react/src/entry-preview-argtypes.ts:14), `argumentList` (code/core/src/csf-tools/estree/editor.ts:770), `arrayList` (code/core/src/csf-tools/estree/editor.ts:750), `attachGateReasonFromError` (code/core/src/cli/tools/sdk/errors.ts:139), `authoredSource` (code/core/src/csf-tools/story-shape/authored-source.ts:22), `beforeAll` (code/renderers/react/src/entry-preview.tsx:52), `buildArgsParam` (code/core/src/router/utils.ts:189), `buildDevStandalone` (code/core/src/core-server/build-dev.ts:75), `buildImportStatements` (code/core/src/csf-tools/story-shape/import-statements.ts:236), `buildIndex` (code/core/src/core-server/build-index.ts:12), `buildIndexStandalone` (code/core/src/core-server/build-index.ts:42), `buildServerInstructions` (code/core/src/cli/skills/content/build-workflow-instructions.ts:106), `buildStaticStandalone` (code/core/src/core-server/build-static.ts:40), `builderPackages` (code/core/src/common/utils/framework.ts:232), `builderRegistry` (code/core/src/common/utils/framework.ts:58), `cache` (code/core/src/common/utils/cache.ts:4), `canInstallLatestVitest` (code/core/src/cli/AddonVitestService.ts:41), `canUpdateVitestConfigFile` (code/core/src/cli/vitest-config.ts:150), `checkAddonOrder` (code/core/src/common/utils/check-addon-order.ts:39), `checkBuilderDocgenPackages` (code/core/src/common/utils/typescript-for-docgen.ts:347), `checkRef` (code/core/src/common/utils/get-storybook-refs.ts:51), `checkRefs` (code/core/src/common/utils/get-storybook-refs.ts:125), `cleanPaths` (code/core/src/telemetry/sanitize.ts:28), `clearChannel` (code/core/src/channels/channel-slot.ts:60), `clearDirectoryCache` (code/core/src/bin/loader.ts:39), `clearToolsetRegistry` (code/core/src/shared/open-service/toolset-registry.ts:124), `cliStoriesTargetPath` (code/core/src/cli/helpers.ts:107), `codeCommon` (code/core/src/components/components/typography/lib/common.tsx:22), `collectImportBindings` (code/core/src/csf-tools/story-shape/imports.ts:20), `colors` (code/core/src/node-logger/index.ts:45), `combineTags` (code/core/src/csf/csf-utils.ts:98), `commonGlobOptions` (code/core/src/common/utils/common-glob-options.ts:4), `compilerPackages` (code/core/src/common/utils/get-storybook-info.ts:28), `componentPathFromStory` (code/core/src/common/utils/component-path-from-story.ts:14), `componentTransform` (code/core/src/csf-tools/vitest-plugin/component-transformer.ts:214), `components` (code/core/src/components/index.ts:125), `computeStorybookMetadata` (code/core/src/telemetry/storybook-metadata.ts:113), `configureEslintPlugin` (code/core/src/cli/eslintPlugin.ts:389), `configureFlatConfig` (code/core/src/cli/eslintPlugin.ts:244), `controlOrMetaKey` (code/core/src/manager-api/lib/shortcut.ts:7), `controlOrMetaSymbol` (code/core/src/manager-api/lib/shortcut.ts:6), `convertToFilePath` (code/addons/vitest/src/vitest-plugin/test-utils.ts:23), `convertToReactAriaPlacement` (code/core/src/components/components/shared/overlayHelpers.tsx:27), `copyTemplate` (code/core/src/cli/helpers.ts:67), `copyTemplateFiles` (code/core/src/cli/helpers.ts:114), `core` (code/frameworks/react-vite/src/preset.ts:10), `createBrowserChannel` (code/core/src/channels/index.ts:38), `createComponentNodeResolver` (code/core/src/common/utils/resolve-meta-component.ts:113), `createCompositionDocsSources` (code/core/src/shared/open-service/toolsets/docs/multi-source.ts:53), `createCopyToClipboardFunction` (code/core/src/components/components/syntaxhighlighter/clipboard.ts:24), `createDocgenProvider` (code/renderers/react/src/docgen/docgen-worker.ts:36), `createDocsModuleResolver` (code/core/src/common/utils/declaration-docs.ts:28), `createDocsToolset` (code/core/src/shared/open-service/toolsets/docs/definition.ts:423), `createFileSystemCache` (code/core/src/common/utils/file-cache.ts:160), `createFirstSeenRecord` (code/core/src/common/utils/project-record/project-record.ts:230), `createHoleMarks` (code/core/src/docs-tools/snippetTemplate.ts:301), `createHyperlink` (code/core/src/node-logger/wrap-utils.ts:151), `createLazyDocgenMiddleware` (code/core/src/common/utils/lazy-docgen-middleware.ts:99), `createLocalDocsAccess` (code/core/src/shared/open-service/toolsets/docs/access-local.ts:28), `createLogStream` (code/core/src/common/utils/cli.ts:114), `createManifestDocsAccess` (code/core/src/shared/open-service/toolsets/docs/access-manifest.ts:76), `createMetaComponentResolver` (code/core/src/common/utils/resolve-meta-component.ts:239), `createModuleResolver` (code/core/src/common/utils/module-resolver.ts:33), `createProviderDocsAccess` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:442), `createServiceDocsAccess` (code/core/src/shared/open-service/toolsets/docs/access-service.ts:79), `createStoriesToolset` (code/core/src/shared/open-service/toolsets/stories/definition.ts:298), `createStoryArgsResolver` (code/core/src/csf-tools/story-shape/resolve-story-args.ts:44), `createStoryReferenceResolver` (code/core/src/csf-tools/story-shape/reference-context.ts:35), `createSummaryValue` (code/core/src/docs-tools/argTypes/utils.ts:14), `createTools` (code/core/src/cli/tools/sdk/create-tools.ts:99), `createWorkerGatedStoryDocsProvider` (code/core/src/shared/open-service/services/story-docs/provider.ts:34), `csfFactoryReceiver` (code/core/src/csf-tools/estree/nodes.ts:142), `declaratorList` (code/core/src/csf-tools/estree/editor.ts:781), `deepDiff` (code/core/src/router/utils.ts:47), `deepMerge` (code/core/src/common/utils/deep-merge.ts:8), `defaultResolveConditionNames` (code/core/src/common/utils/module-resolver.ts:31), `definePreviewAddon` (code/core/src/csf/csf-factories.ts:95), `defineService` (code/core/src/shared/open-service/service-definition.ts:94), `defineToolset` (code/core/src/shared/open-service/toolset-definition.ts:216), `deprecate` (code/core/src/client-logger/index.ts:69), `describeService` (code/core/src/shared/open-service/service-registry.ts:396), `describeUnknownStoryIds` (code/core/src/server-errors.ts:583), `detachedTextOf` (code/core/src/csf-tools/estree/editor.ts:934), `detectAgent` (code/core/src/telemetry/detect-agent.ts:14), `detectBlockedNetwork` (code/core/src/common/utils/blocked-network.ts:16), `detectIncompatiblePackageVersions` (code/core/src/cli/detectLanguage.ts:44), `detectLanguage` (code/core/src/cli/detectLanguage.ts:14), `detectRunEnvironment` (code/core/src/telemetry/run-environment.ts:18), `disposeOxcParsePool` (code/core/src/oxc-parser/worker-pool.ts:260), `doTelemetry` (code/core/src/core-server/utils/doTelemetry.ts:12), `docs` (code/addons/docs/src/preset.ts:256), `doesVariableOrFunctionDeclarationExist` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:19), `editJsonText` (code/core/src/cli/angular/helpers.ts:70), `emptyManifests` (code/core/src/shared/open-service/toolsets/docs/access.ts:69), `enhanceArgTypes` (code/core/src/docs-tools/argTypes/enhanceArgTypes.ts:5), `enrichCsf` (code/core/src/csf-tools/enrichCsf.ts:99), `enrichCsfMeta` (code/core/src/csf-tools/enrichCsf.ts:78), `enrichCsfStory` (code/core/src/csf-tools/enrichCsf.ts:19), `ensureChannel` (code/core/src/channels/channel-slot.ts:75), `ensureNamedImport` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:178), `esmWalker` (code/core/src/mocking-utils/esmWalker.ts:71), `estimateTokens` (code/core/src/shared/open-service/toolsets/estimate-tokens.ts:37), `eventMatchesShortcut` (code/core/src/manager-api/lib/shortcut.ts:124), `eventToShortcut` (code/core/src/manager-api/lib/shortcut.ts:21), `executeCommand` (code/core/src/common/utils/command.ts:77), `executeCommandSync` (code/core/src/common/utils/command.ts:95), `executeNodeCommand` (code/core/src/common/utils/command.ts:112), `experimental_MockUniversalStore` (code/core/src/shared/universal-store/mock.ts:40), `experimental_defineService` (code/core/src/shared/open-service/service-definition.ts:94), `experimental_docgenProvider` (code/renderers/react/src/docgen/preset.ts:20), `experimental_enrichCsf` (code/renderers/react/src/preset.ts:39), `experimental_getChangeDetectionReadiness` (code/core/src/core-server/change-detection/readiness.ts:39), `experimental_getStatusStore` (code/core/src/core-server/stores/status.ts:27), `experimental_getTestProviderStore` (code/core/src/core-server/stores/test-provider.ts:27), `experimental_loadStorybook` (code/core/src/core-server/load.ts:26), `experimental_manifests` (code/addons/docs/src/manifest.ts:184), `experimental_registerService` (code/core/src/shared/open-service/server.ts:45), `experimental_requestResponse` (code/core/src/manager-api/lib/request-response.ts:13), `experimental_resetChangeDetectionReadiness` (code/core/src/core-server/change-detection/readiness.ts:65), `experimental_resetServicesPresetOnce` (code/core/src/core-server/utils/apply-services-preset-once.ts:19), `experimental_serverChannel` (code/addons/vitest/src/preset.ts:85), `experimental_setChangeDetectionHost` (code/core/src/core-server/change-detection/readiness.ts:34), `experimental_storyDocsProvider` (code/renderers/react/src/docgen/story-docs-preset.ts:20), `experimental_useStatusStore` (code/core/src/manager-api/stores/status.ts:15), `experimental_useTestProviderStore` (code/core/src/manager-api/stores/test-provider.ts:17), `extractComponentDescription` (code/core/src/csf-tools/jsdoc.ts:243), `extractComponentProps` (code/core/src/docs-tools/argTypes/docgen/extractDocgenProps.ts:70), `extractComponentSectionArray` (code/core/src/docs-tools/argTypes/docgen/extractDocgenProps.ts:35), `extractComponentSectionObject` (code/core/src/docs-tools/argTypes/docgen/extractDocgenProps.ts:54), `extractDeclarationJSDocInfo` (code/core/src/csf-tools/jsdoc.ts:218), `extractDeclaredSubcomponents` (code/core/src/common/utils/subcomponents.ts:17), `extractDescription` (code/core/src/csf-tools/enrichCsf.ts:133), `extractDocsSummary` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/extract-docs-summary.ts:17), `extractEslintInfo` (code/core/src/cli/eslintPlugin.ts:338), `extractFrameworkPackageName` (code/core/src/common/utils/get-framework-name.ts:36), `extractJSDocInfo` (code/core/src/csf-tools/jsdoc.ts:41), `extractMockCalls` (code/core/src/mocking-utils/extract.ts:115), `extractPackageManagerErrorCode` (code/core/src/common/js-package-manager/util.ts:382), `extractRenderer` (code/core/src/common/utils/get-renderer-name.ts:37), `extractSource` (code/core/src/csf-tools/enrichCsf.ts:108), `extractStoryJSDocInfo` (code/core/src/csf-tools/story-shape/jsdoc.ts:23), `extractSubcomponents` (code/core/src/common/utils/subcomponents.ts:26), `features` (code/core/src/core-server/presets/common-override-preset.ts:5), `fetchManifests` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:146), `fillTemplate` (code/core/src/docs-tools/snippetTemplate.ts:150), `filterPresetsConfig` (code/core/src/common/presets.ts:37), `filterSourceFilePaths` (code/core/src/component-meta/ProjectFileTracker.ts:9), `findConfigFile` (code/core/src/common/utils/get-storybook-info.ts:60), `findEslintFile` (code/core/src/cli/eslintPlugin.ts:33), `findExportDefault` (code/core/src/cli/vitest-config.ts:141), `findFilesUp` (code/core/src/common/utils/paths.ts:64), `findInstallationsInDependencyTree` (code/core/src/common/js-package-manager/util.ts:73), `findPackageManagerForInstallHint` (code/core/src/common/utils/builder-docgen-packages.ts:95), `findStoryIds` (code/core/src/shared/open-service/toolsets/stories/find-story-ids.ts:139), `findStorybookPackageRoot` (code/core/src/common/utils/find-storybook-package-root.ts:16), `findTsconfigPath` (code/core/src/common/utils/tsconfig.ts:43), `findTsconfigPathForFile` (code/core/src/common/utils/tsconfig.ts:64), `findTsconfigPathForPath` (code/core/src/common/utils/tsconfig.ts:85), `fitsOnLine` (code/core/src/docs-tools/snippetLayout.ts:8), `followBinding` (code/core/src/common/utils/follow-export.ts:133), `followExport` (code/core/src/common/utils/follow-export.ts:34), `formatBlockedNetwork` (code/core/src/common/utils/blocked-network.ts:41), `formatComponentManifest` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/markdown.ts:364), `formatConfig` (code/core/src/csf-tools/ConfigFile.ts:1136), `formatCsf` (code/core/src/csf-tools/CsfFile.ts:1449), `formatDocsManifest` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/markdown.ts:479), `formatExecaCommand` (code/core/src/server-errors.ts:1440), `formatExecaFailureDetails` (code/core/src/server-errors.ts:1444), `formatExistingFile` (code/core/src/common/utils/formatter.ts:111), `formatFileContent` (code/core/src/common/utils/formatter.ts:67), `formatManifestsToLists` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/markdown.ts:493), `formatMinVersion` (code/core/src/common/node-version.ts:23), `formatMultiInstanceNotice` (code/core/src/cli/tools/sdk/attach-messages.ts:99), `formatRecordDate` (code/core/src/common/utils/project-record/project-record.ts:154), `formatRequiresOwnMcpNotice` (code/core/src/shared/open-service/toolsets/docs/sources.ts:50), `formatStoryDocumentation` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/markdown.ts:597), `formatTemplate` (code/core/src/docs-tools/snippetTemplate.ts:254), `framework` (code/core/src/core-server/presets/common-override-preset.ts:8), `frameworkPackages` (code/core/src/common/utils/framework.ts:222), `frameworkRegistry` (code/core/src/common/utils/framework.ts:70), `frameworkToBuilder` (code/core/src/common/utils/framework.ts:218), `frameworkToRenderer` (code/core/src/common/utils/framework.ts:205), `generateUid` (code/core/src/csf-tools/estree/scope.ts:885), `getAbsolutePathCall` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:53), `getAbsolutePathWrapperDeclaration` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:136), `getAbsolutePathWrapperName` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:34), `getAddDevDependenciesCommand` (code/core/src/common/utils/builder-docgen-packages.ts:139), `getAddonNames` (code/core/src/common/utils/get-addon-names.ts:39), `getAgeInMinutes` (code/core/src/common/js-package-manager/util.ts:238), `getArbitraryModuleIdentifier` (code/core/src/mocking-utils/esmWalker.ts:341), `getAutoRefs` (code/core/src/common/utils/get-storybook-refs.ts:11), `getAutomockCode` (code/core/src/mocking-utils/automock.ts:16), `getBabelPresetEnvMajor` (code/core/src/common/utils/babel.ts:23), `getBuilderOptions` (code/core/src/common/utils/get-builder-options.ts:7), `getBuilders` (code/core/src/core-server/utils/get-builders.ts:27), `getBundledVersion` (code/core/src/common/js-package-manager/PackageJson.ts:16), `getChannel` (code/core/src/channels/channel-slot.ts:26), `getComponentCandidates` (code/core/src/core-server/utils/ghost-stories/get-candidates.ts:103), `getComponentIdFromEntry` (code/core/src/common/utils/component-id.ts:11), `getConfigInfo` (code/core/src/common/utils/get-storybook-info.ts:66), `getConfigObjectFromMergeArg` (code/core/src/cli/vitest-config.ts:69), `getCoreAnnotations` (code/core/src/csf/core-annotations.ts:71), `getDirectoryFromWorkingDir` (code/core/src/common/utils/normalize-stories.ts:25), `getDocgenDescription` (code/core/src/docs-tools/argTypes/docgen/utils/docgenInfo.ts:18), `getDocgenSection` (code/core/src/docs-tools/argTypes/docgen/utils/docgenInfo.ts:14), `getDocgenTypeScriptOptions` (code/core/src/common/utils/typescript-for-docgen.ts:86), `getEffectiveMergeConfigCall` (code/core/src/cli/vitest-config.ts:87), `getEffectiveToolAvailability` (code/core/src/cli/skills/availability.ts:38), `getEnvConfig` (code/core/src/common/utils/cli.ts:69), `getErrorHash` (code/core/src/telemetry/sanitize.ts:123), `getErrorLevel` (code/core/src/core-server/withTelemetry.ts:51), `getErrorLogs` (code/core/src/common/js-package-manager/util.ts:332), `getFieldsForGetAbsolutePathWrapper` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:110), `getFrameworkAndBuilder` (code/addons/vitest/src/postinstall.ts:77), `getFrameworkName` (code/core/src/common/utils/get-framework-name.ts:11), `getFrameworkPackageName` (code/core/src/common/utils/get-framework-name.ts:46), `getInstallErrorTail` (code/core/src/common/js-package-manager/util.ts:371), `getInterpretedFile` (code/core/src/common/utils/interpret-files.ts:16), `getIsExternal` (code/core/src/mocking-utils/resolve.ts:38), `getLastEvents` (code/core/src/telemetry/event-cache.ts:41), `getLatestStableVersionAdheringToMinimumAgeGate` (code/core/src/common/js-package-manager/util.ts:242), `getManifestStatus` (code/core/src/cli/skills/manifest-status.ts:27), `getMatch` (code/core/src/router/utils.ts:236), `getMockerRuntime` (code/core/src/mocking-utils/runtime.ts:8), `getMswInitCommand` (code/core/src/common/js-package-manager/util.ts:307), `getPackageDetails` (code/core/src/common/js-package-manager/JsPackageManager.ts:78), `getPkgPrNewPackageSpecifier` (code/core/src/common/utils/get-pkg-pr-new-package-specifier.ts:27), `getPrecedingUpgrade` (code/core/src/telemetry/event-cache.ts:68), `getPresets` (code/core/src/common/presets.ts:347), `getPrettier` (code/core/src/common/utils/formatter.ts:29), `getPrettyPackageManagerName` (code/core/src/common/js-package-manager/JsPackageManager.ts:63), `getPrintHole` (code/core/src/docs-tools/snippetTemplate.ts:77), `getProcessAncestry` (code/core/src/common/utils/process-ancestry.ts:87), `getProjectRoot` (code/core/src/common/utils/paths.ts:11), `getReactBuilderDocgenPackages` (code/renderers/react/src/builder-docgen.ts:37), `getRealPath` (code/core/src/mocking-utils/resolve.ts:104), `getRefsFromConfig` (code/core/src/core-server/utils/get-refs-from-config.ts:19), `getRegisteredToolsets` (code/core/src/shared/open-service/toolset-registry.ts:119), `getRemotePackageRunnerArgs` (code/core/src/common/js-package-manager/util.ts:277), `getRendererDir` (code/core/src/cli/dirs.ts:69), `getRendererName` (code/core/src/common/utils/get-renderer-name.ts:11), `getResolvedPackageVersion` (code/core/src/common/utils/builder-docgen-packages.ts:31), `getServerChannel` (code/core/src/core-server/utils/get-server-channel.ts:180), `getServerPort` (code/core/src/core-server/utils/server-address.ts:117), `getService` (code/core/src/shared/open-service/server.ts:34), `getServiceSubcomponentArgTypes` (code/core/src/docs-tools/argTypes/docgenServiceArgTypes.ts:59), `getSessionId` (code/core/src/telemetry/session-id.ts:19), `getSkillCommand` (code/core/src/shared/open-service/toolset-names.ts:87), `getSourceMcpEndpoint` (code/core/src/shared/open-service/toolsets/docs/sources.ts:40), `getSourceSnippetRuntime` (code/core/src/docs-tools/storyDocsCodePanel.ts:23), `getStoriesPathsFromConfig` (code/core/src/core-server/utils/get-stories-paths-from-config.ts:19), `getStoryChildren` (code/core/src/csf/csf-factories.ts:379), `getStoryHref` (code/core/src/components/components/utils/getStoryHref.ts:15), `getStoryImportPathFromEntry` (code/core/src/common/utils/select-component-entry.ts:40), `getStoryTitle` (code/core/src/common/utils/get-story-id.ts:50), `getStorybookConfiguration` (code/core/src/common/utils/get-storybook-configuration.ts:7), `getStorybookData` (code/core/src/cli/getStorybookData.ts:23), `getStorybookInfo` (code/core/src/common/utils/get-storybook-info.ts:94), `getStorybookMetadata` (code/core/src/telemetry/storybook-metadata.ts:364), `getStorybookRerunCommand` (code/core/src/common/js-package-manager/util.ts:311), `getStorybookRerunInstruction` (code/core/src/common/js-package-manager/util.ts:326), `getTargetConfigObject` (code/core/src/cli/vitest-config.ts:109), `getTemplateConfigDir` (code/addons/vitest/src/postinstall.ts:60), `getTemplatePackageName` (code/core/src/cli/dirs.ts:59), `getToolAvailability` (code/core/src/cli/skills/availability.ts:80), `getToolName` (code/core/src/shared/open-service/toolset-names.ts:65), `getToolset` (code/core/src/shared/open-service/toolset-registry.ts:106), `getTsconfigPathsBaseDir` (code/core/src/common/utils/tsconfig.ts:94), `getTypeScriptDocgenApi` (code/core/src/common/utils/typescript-for-docgen.ts:61), `getTypeScriptForDocgenError` (code/core/src/common/utils/typescript-for-docgen.ts:166), `getTypeScriptUpgradeForDocgen` (code/core/src/common/utils/typescript-for-docgen.ts:56), `getUncheckedRefs` (code/core/src/common/utils/get-storybook-refs.ts:94), `getVersionSafe` (code/core/src/cli/helpers.ts:91), `getVitestStorybookRunCommand` (code/core/src/common/js-package-manager/util.ts:299), `getWorkingDir` (code/core/src/cli/getStorybookData.ts:14), `globToRegexp` (code/core/src/common/utils/glob-to-regexp.ts:3), `globalPackages` (code/core/src/manager/globals/globals.ts:28), `globalSettings` (code/core/src/cli/globalSettings.ts:66), `globalsNameReferenceMap` (code/core/src/manager/globals/globals.ts:2), `groupBy` (code/core/src/common/utils/utils.ts:2), `hasAddonVitest` (code/core/src/cli/skills/addon-vitest.ts:30), `hasCoreAnnotations` (code/core/src/csf/core-annotations.ts:63), `hasDocgen` (code/core/src/docs-tools/argTypes/docgen/utils/docgenInfo.ts:4), `hasStorybookDependencies` (code/core/src/cli/helpers.ts:189), `hasStorybookMinimumAgeExclusionNames` (code/core/src/common/js-package-manager/util.ts:41), `hasStorybookMinimumAgeExclusions` (code/core/src/common/js-package-manager/util.ts:32), `hasStorybookSkills` (code/core/src/cli/installSkills.ts:100), `importMetaResolve` (code/core/src/shared/utils/module.ts:18), `importModule` (code/core/src/shared/utils/module.ts:100), `importedName` (code/core/src/csf-tools/story-shape/imports.ts:16), `includeConditionalArg` (code/core/src/csf/includeConditionalArg.ts:31), `initTransport` (code/addons/vitest/src/vitest-plugin/setup-file.ts:28), `insertAfterImports` (code/core/src/csf-tools/estree/editor.ts:1445), `installNoopChannel` (code/core/src/channels/channel-slot.ts:65), `installSkills` (code/core/src/cli/installSkills.ts:113), `instrument` (code/core/src/instrumenter/instrumenter.ts:752), `interleaveSeparators` (code/core/src/components/components/Bar/Separator.tsx:29), `internal_UniversalStore` (code/core/src/shared/universal-store/index.ts:82), `internal_checklistStore` (code/core/src/manager-api/stores/checklist.ts:14), `internal_fullStatusStore` (code/core/src/core-server/stores/status.ts:37), `internal_fullTestProviderStore` (code/core/src/core-server/stores/test-provider.ts:30), `internal_getArgTypesData` (code/renderers/react/src/preset.ts:140), `internal_universalChecklistStore` (code/core/src/manager-api/stores/checklist.ts:9), `internal_universalStatusStore` (code/core/src/core-server/stores/status.ts:48), `internal_universalTestProviderStore` (code/core/src/core-server/stores/test-provider.ts:41), `internal_useUniversalStore` (code/core/src/shared/universal-store/use-universal-store-manager.ts:18), `interpolate` (code/core/src/common/utils/interpolate.ts:10), `invalidateProjectRootCache` (code/core/src/common/utils/paths.ts:59), `invariant` (code/core/src/common/utils/utils.ts:18), `invokeToolsetMethod` (code/core/src/shared/open-service/toolset-definition.ts:264), `isAddonA11yEnabled` (code/addons/a11y/src/preset.ts:3), `isAddonVitestEnabled` (code/addons/vitest/src/preset.ts:34), `isAttachGateError` (code/core/src/cli/tools/sdk/errors.ts:125), `isCI` (code/core/src/common/utils/envs.ts:79), `isCanonicalCsf2BindCall` (code/core/src/csf-tools/estree/nodes.ts:110), `isConfigAlreadySetup` (code/addons/vitest/src/postinstall.ts:386), `isCorePackage` (code/core/src/common/utils/cli.ts:141), `isCsfFactoryCall` (code/core/src/csf-tools/estree/nodes.ts:133), `isCsfFactoryPreview` (code/core/src/csf-tools/ConfigFile.ts:1165), `isDefaultValueBlacklisted` (code/core/src/docs-tools/argTypes/docgen/utils/defaultValue.ts:3), `isDocgenProviderEnabled` (code/renderers/react/src/preset.ts:47), `isDocgenServerDisabledInMainConfig` (code/core/src/common/utils/typescript-for-docgen.ts:242), `isDocsShowError` (code/core/src/shared/open-service/toolsets/docs/definition.ts:189), `isDocsShowStoryError` (code/core/src/shared/open-service/toolsets/docs/definition.ts:195), `isEligibleStoryEntry` (code/core/src/common/utils/select-component-entry.ts:28), `isExampleStoryId` (code/core/src/telemetry/index.ts:44), `isExportStory` (code/core/src/csf/export-story.ts:21), `isExternal` (code/core/src/mocking-utils/resolve.ts:92), `isFileInDir` (code/core/src/component-meta/ComponentMetaManager.ts:796), `isFunction` (code/core/src/csf-tools/estree/nodes.ts:40), `isFunctionNode` (code/core/src/mocking-utils/esmWalker.ts:320), `isGetAbsolutePathWrapperNecessary` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:64), `isIdentifier` (code/core/src/csf-tools/estree/nodes.ts:32), `isInDestructuringAssignment` (code/core/src/mocking-utils/esmWalker.ts:333), `isInNodeModules` (code/core/src/shared/utils/paths.ts:13), `isMacLike` (code/core/src/manager-api/lib/platform.ts:3), `isManifestEntry` (code/core/src/common/utils/select-component-entry.ts:32), `isMeta` (code/core/src/csf/csf-factories.ts:206), `isModuleDirectory` (code/core/src/mocking-utils/extract.ts:17), `isModuleGraphSupported` (code/core/src/cli/skills/availability.ts:61), `isModuleMock` (code/core/src/csf-tools/CsfFile.ts:202), `isModuleNotFoundError` (code/core/src/common/utils/builder-docgen-packages.ts:74), `isNodeInPattern` (code/core/src/mocking-utils/esmWalker.ts:66), `isNodeVersionSupported` (code/core/src/common/node-version.ts:53), `isNpmPeerResolutionError` (code/core/src/common/js-package-manager/util.ts:396), `isPackageInstalledInRange` (code/core/src/common/utils/builder-docgen-packages.ts:61), `isPkgPrNewVersionSpecifier` (code/core/src/common/utils/get-pkg-pr-new-package-specifier.ts:24), `isPnpmWorkspaceRoot` (code/core/src/common/utils/builder-docgen-packages.ts:123), `isPreservingSymlinks` (code/core/src/shared/utils/symlinks.ts:2), `isPreview` (code/core/src/csf/csf-factories.ts:101), `isReactBuilderDocgenPackageInstalled` (code/renderers/react/src/builder-docgen.ts:56), `isSatelliteAddon` (code/core/src/common/utils/cli.ts:143), `isSelfContained` (code/core/src/csf-tools/story-shape/resolve-arg-value.ts:83), `isShortcutTaken` (code/core/src/manager-api/lib/shortcut.ts:10), `isSkillId` (code/core/src/cli/skills/content/skills.ts:37), `isSnippetTemplate` (code/core/src/docs-tools/snippetTemplate.ts:236), `isStaticProperty` (code/core/src/mocking-utils/esmWalker.ts:311), `isStaticPropertyKey` (code/core/src/mocking-utils/esmWalker.ts:315), `isStory` (code/core/src/csf/csf-factories.ts:268), `isStoryCreatedByAISetup` (code/core/src/telemetry/ai-setup-utils.ts:8), `isStorybookTarget` (code/core/src/cli/angular/helpers.ts:91), `isStringLiteral` (code/core/src/csf-tools/estree/nodes.ts:12), `isTSWrapper` (code/core/src/csf-tools/estree/nodes.ts:54), `isTelemetryModuleEnabled` (code/core/src/telemetry/index.ts:112), `isTelemetryStateResolved` (code/core/src/telemetry/index.ts:117), `isTooLongForDefaultValueSummary` (code/core/src/docs-tools/argTypes/utils.ts:10), `isTooLongForTypeSummary` (code/core/src/docs-tools/argTypes/utils.ts:6), `isTypeScript71Stable` (code/core/src/common/utils/typescript-7-1-stable.ts:1), `isTypeScriptReadyForDocgen` (code/core/src/common/utils/typescript-for-docgen.ts:259), `isTypeScriptUsableForDocgen` (code/core/src/common/utils/typescript-for-docgen.ts:69), `isTypeSpecifier` (code/core/src/csf-tools/story-shape/imports.ts:11), `isValidDocgenSection` (code/core/src/docs-tools/argTypes/docgen/utils/docgenInfo.ts:10), `isValidHost` (code/core/src/core-server/utils/getHostValidationMiddleware.ts:65), `isValidPreviewPath` (code/core/src/csf/csf-utils.ts:13), `isWithinInitialSession` (code/core/src/telemetry/event-cache.ts:91), `itemText` (code/core/src/csf-tools/estree/editor.ts:979), `jsDocTagsForNode` (code/core/src/csf-tools/story-shape/jsdoc.ts:12), `jsTsSourceExtensions` (code/core/src/shared/constants/extensions.ts:11), `keyToSymbol` (code/core/src/manager-api/lib/shortcut.ts:137), `layOutWrittenTag` (code/core/src/docs-tools/snippetLayout.ts:100), `leadingDocblocks` (code/core/src/csf-tools/enrichCsf.ts:119), `lineIndent` (code/core/src/csf-tools/estree/editor.ts:798), `listServices` (code/core/src/shared/open-service/service-registry.ts:389), `listSources` (code/core/src/shared/open-service/toolsets/docs/multi-source.ts:75), `load` (code/core/src/bin/loader.ts:139), `loadAllPresets` (code/core/src/common/presets.ts:359), `loadConfig` (code/core/src/csf-tools/ConfigFile.ts:1134), `loadCsf` (code/core/src/csf-tools/CsfFile.ts:1427), `loadEnvs` (code/core/src/common/utils/envs.ts:9), `loadMainConfig` (code/core/src/common/utils/load-main-config.ts:14), `loadManagerOrAddonsFile` (code/core/src/common/utils/load-manager-or-addons-file.ts:9), `loadManifests` (code/core/src/core-server/utils/manifests/manifests.ts:150), `loadPreset` (code/core/src/common/presets.ts:187), `loadPreviewOrConfigFile` (code/core/src/common/utils/load-preview-or-config-file.ts:7), `loadTypeScriptCompilerApi` (code/core/src/common/utils/typescript-for-docgen.ts:317), `locationOf` (code/core/src/csf-tools/estree/ast.ts:236), `logConfig` (code/core/src/common/utils/log-config.ts:3), `logTracker` (code/core/src/node-logger/logger/log-tracker.ts:110), `logger` (code/core/src/client-logger/index.ts:17), `mapStaticDir` (code/core/src/core-server/utils/server-statics.ts:198), `markAsComposedWithCoreAnnotations` (code/core/src/csf/core-annotations.ts:51), `mdxManifestRef` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:102), `mdxQueryStaticPath` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:82), `mdxStaticStorePath` (code/core/src/core-server/utils/manifests/mdx-manifest.ts:87), `merge` (code/core/src/manager-api/lib/merge.ts), `mergeServiceArgTypes` (code/core/src/docs-tools/argTypes/docgenServiceArgTypes.ts:26), `metaFrameworks` (code/core/src/telemetry/storybook-metadata.ts:40), `metaObject` (code/core/src/csf-tools/story-shape/utils.ts:134), `modifyErrorMessage` (code/addons/vitest/src/vitest-plugin/setup-file.ts:53), `module.exports` (code/addons/vitest/src/node/coverage-reporter.ts:48), `moduleGraphServiceDef` (code/core/src/shared/open-service/services/module-graph/definition.ts:87), `mount` (code/renderers/react/src/mount.ts:5), `nameSpaceClassNames` (code/core/src/components/components/typography/DocumentFormatting.tsx:1), `noSnippetWarning` (code/core/src/csf-tools/story-shape/resolve-story-args.ts:109), `nodePathsToArray` (code/core/src/common/utils/paths.ts:73), `normalizeAddonName` (code/core/src/common/utils/get-addon-names.ts:11), `normalizeBasePath` (code/core/src/common/utils/base-path.ts:3), `normalizeErrorMessage` (code/core/src/telemetry/sanitize.ts:110), `normalizeExtends` (code/core/src/cli/eslintPlugin.ts:371), `normalizeLineEndings` (code/core/src/csf-tools/estree/ast.ts:134), `normalizeNewlines` (code/core/src/docs-tools/argTypes/utils.ts:21), `normalizeStories` (code/core/src/common/utils/normalize-stories.ts:108), `normalizeStoriesEntry` (code/core/src/common/utils/normalize-stories.ts:38), `normalizeStoryDeclaration` (code/core/src/csf-tools/story-shape/normalize-story.ts:38), `normalizeStoryPath` (code/core/src/common/utils/paths.ts:82), `objectList` (code/core/src/csf-tools/estree/editor.ts:733), `objectProperty` (code/core/src/csf-tools/estree/nodes.ts:97), `observeProject` (code/core/src/core-server/utils/observe-project.ts:112), `onPayloadError` (code/core/src/telemetry/index.ts:145), `once` (code/core/src/client-logger/index.ts:51), `oneLineTextOf` (code/core/src/csf-tools/story-shape/resolve-members.ts:68), `oneWayHash` (code/core/src/telemetry/one-way-hash.ts:4), `optimizeViteDeps` (code/addons/a11y/src/preset.ts:6), `optionOrAltSymbol` (code/core/src/manager-api/lib/shortcut.ts:8), `optionalEnvToBoolean` (code/core/src/common/utils/envs.ts:60), `outerSpan` (code/core/src/csf-tools/estree/ast.ts:372), `parseBarrelInfo` (code/core/src/oxc-parser/index.ts:58), `parseDefaultImports` (code/core/src/oxc-parser/index.ts:147), `parseExpression` (code/core/src/csf-tools/estree/ast.ts:468), `parseJsDoc` (code/core/src/docs-tools/argTypes/jsdocParser.ts:75), `parseJsonText` (code/core/src/cli/angular/helpers.ts:59), `parseKind` (code/core/src/csf/csf-utils.ts:51), `parseList` (code/core/src/common/utils/cli.ts:62), `parseLocalBindings` (code/core/src/oxc-parser/index.ts:103), `parseManifestRef` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:213), `parseModule` (code/core/src/csf-tools/estree/ast.ts:159), `parseModuleWithOxc` (code/core/src/oxc-parser/index.ts:20), `parsePackageData` (code/core/src/common/js-package-manager/util.ts:103), `parsePackageTimeMap` (code/core/src/common/js-package-manager/util.ts:221), `parsePath` (code/core/src/router/utils.ts:18), `parsePositiveIntegerConfigValue` (code/core/src/common/js-package-manager/util.ts:116), `parseReExports` (code/core/src/oxc-parser/index.ts:176), `parseReactComponentMeta` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/parse-react-docgen.ts:226), `parseReactDocgen` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/parse-react-docgen.ts:146), `parseReactDocgenTypescript` (code/core/src/shared/open-service/toolsets/docs/manifest-formatter/parse-react-docgen.ts:223), `parseReferenceModule` (code/core/src/csf-tools/story-shape/reference-context.ts:66), `parseReleaseTime` (code/core/src/common/js-package-manager/util.ts:203), `parseToolsetMethodId` (code/core/src/shared/open-service/toolset-names.ts:14), `parseTsconfigCommandLine` (code/core/src/component-meta/parse-tsconfig.ts:49), `parseWithOxc` (code/core/src/oxc-parser/index.ts:40), `parseYarnMinimalAgeGateMinutes` (code/core/src/common/js-package-manager/util.ts:145), `placeableTextOf` (code/core/src/csf-tools/estree/ast.ts:443), `posix` (code/core/src/common/utils/posix.ts:4), `prepareHeadlessUniversalStores` (code/core/src/core-server/utils/get-server-channel.ts:203), `prepareReactBuilderDocgen` (code/renderers/react/src/builder-docgen.ts:70), `prependImportToSnippet` (code/core/src/shared/open-service/services/story-docs/snippet.ts:10), `prependStatement` (code/core/src/csf-tools/estree/editor.ts:1469), `prependToList` (code/core/src/csf-tools/estree/editor.ts:1198), `prependToTemplate` (code/core/src/docs-tools/snippetTemplate.ts:225), `pretty` (code/core/src/client-logger/index.ts:71), `previewAnnotations` (code/renderers/react/src/preset.ts:66), `printConfig` (code/core/src/csf-tools/ConfigFile.ts:1144), `printCsf` (code/core/src/csf-tools/CsfFile.ts:1482), `printCsfPath` (code/core/src/csf-tools/CsfObjectPath.ts:58), `printMembers` (code/core/src/csf-tools/estree/editor.ts:552), `printOpeningTag` (code/core/src/docs-tools/snippetLayout.ts:49), `printString` (code/core/src/csf-tools/estree/editor.ts:529), `printValue` (code/core/src/docs-tools/snippetValues.ts:11), `probeConfigGit` (code/core/src/common/utils/project-record/probe-config-git.ts:45), `prompt` (code/core/src/node-logger/prompts/index.ts:5), `propertyValue` (code/core/src/csf-tools/story-shape/utils.ts:51), `protectUrls` (code/core/src/node-logger/wrap-utils.ts:66), `queryFromLocation` (code/core/src/router/utils.ts:225), `readConfig` (code/core/src/csf-tools/ConfigFile.ts:1149), `readCsf` (code/core/src/csf-tools/CsfFile.ts:1487), `readDeclarationDocs` (code/core/src/common/utils/declaration-docs.ts:100), `readDependencyManifest` (code/core/src/common/utils/read-dependency-manifest.ts:32), `readFileAsJson` (code/core/src/cli/helpers.ts:24), `readKnownVersion` (code/core/src/common/utils/project-record/project-record.ts:202), `readPackageVersions` (code/core/src/common/js-package-manager/util.ts:187), `readProjectRecord` (code/core/src/common/utils/project-record/project-record.ts:158), `readTemplate` (code/core/src/common/utils/readTemplate.ts:3), `readTypeScriptPackageForDocgen` (code/core/src/common/utils/typescript-for-docgen.ts:131), `recommendedTypeScriptDocgenApis` (code/core/src/common/utils/typescript-for-docgen.ts:48), `refreshAgentInstructions` (code/core/src/cli/installSkills.ts:250), `registerIndexJsonRoute` (code/core/src/core-server/utils/index-json.ts:26), `registerPrintHole` (code/core/src/docs-tools/snippetTemplate.ts:73), `registerService` (code/core/src/shared/open-service/server.ts:45), `registerToolset` (code/core/src/shared/open-service/toolset-registry.ts:88), `reindent` (code/core/src/csf-tools/estree/editor.ts:907), `removeAddon` (code/core/src/common/utils/remove.ts:25), `removeAnsiEscapeCodes` (code/core/src/telemetry/sanitize.ts:19), `removeFromList` (code/core/src/csf-tools/estree/editor.ts:1227), `removeStatement` (code/core/src/csf-tools/estree/editor.ts:1674), `removeStatements` (code/core/src/csf-tools/estree/editor.ts:1706), `render` (code/renderers/react/src/render.tsx:7), `renderToCanvas` (code/renderers/react/src/renderToCanvas.tsx:67), `rendererPackages` (code/core/src/common/utils/framework.ts:226), `rendererRegistry` (code/core/src/common/utils/framework.ts:7), `requireChannel` (code/core/src/channels/channel-slot.ts:42), `resetComponents` (code/core/src/components/index.ts:133), `resetMousePositionBeforeTests` (code/addons/vitest/src/vitest-plugin/setup-file.browser.4.ts:18), `resolveAddonName` (code/core/src/common/presets.ts:78), `resolveArgValue` (code/core/src/csf-tools/story-shape/resolve-arg-value.ts:43), `resolveArgsRecord` (code/core/src/csf-tools/story-shape/resolve-members.ts:96), `resolveBindingMembers` (code/core/src/csf-tools/story-shape/resolve-members.ts:146), `resolveChangeDetectionAdapter` (code/core/src/shared/open-service/services/module-graph/server.ts:48), `resolveComponentEntry` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:317), `resolveComponentImport` (code/core/src/csf-tools/story-shape/import-statements.ts:35), `resolveComponentStories` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:394), `resolveDocEntry` (code/core/src/shared/open-service/toolsets/docs/access-provider.ts:420), `resolveEffectiveRender` (code/core/src/csf-tools/story-shape/render.ts:80), `resolveExpression` (code/core/src/cli/vitest-config.ts:11), `resolveExternalModule` (code/core/src/mocking-utils/resolve.ts:30), `resolveFileOrUndefined` (code/core/src/common/utils/follow-export.ts:164), `resolveIdentifierInit` (code/core/src/csf-tools/story-shape/utils.ts:104), `resolveImport` (code/core/src/common/utils/interpret-files.ts:31), `resolveMock` (code/core/src/mocking-utils/resolve.ts:54), `resolveObjectMembers` (code/core/src/csf-tools/story-shape/resolve-members.ts:85), `resolveOnboardingInitialPath` (code/core/src/core-server/build-dev.ts:57), `resolvePackageDir` (code/core/src/shared/utils/module.ts:31), `resolvePathInStorybookCache` (code/core/src/common/utils/resolve-path-in-sb-cache.ts:20), `resolveReferencedValue` (code/core/src/csf-tools/story-shape/resolve-members.ts:162), `resolveRenderFunction` (code/core/src/csf-tools/story-shape/render.ts:58), `resolveReturnedObjectExpression` (code/core/src/csf-tools/story-shape/utils.ts:88), `resolveStorybookVersionSpecifier` (code/core/src/common/utils/resolve-storybook-version-specifier.ts:8), `resolveToolsetDescription` (code/core/src/shared/open-service/toolset-definition.ts:237), `resolveWithExtension` (code/core/src/bin/loader.ts:60), `resolveWithExtensions` (code/core/src/mocking-utils/resolve.ts:120), `resolvedReact` (code/addons/docs/src/preset.ts:217), `restoreDefaultChannel` (code/addons/vitest/src/vitest-plugin/setup-file.ts:42), `restoreLineEndings` (code/core/src/csf-tools/estree/ast.ts:140), `returnedExpression` (code/core/src/csf-tools/story-shape/utils.ts:67), `reviewToolset` (code/core/src/shared/open-service/toolsets/review/definition.ts:140), `rewriteSbMockImportCalls` (code/core/src/mocking-utils/extract.ts:72), `runChildHost` (code/core/src/cli/tools/sdk/child-host.ts:14), `runStoryTests` (code/core/src/core-server/utils/ghost-stories/run-story-tests.ts:18), `runStorybookInstallPrecheck` (code/core/src/common/js-package-manager/util.ts:49), `safeResolveModule` (code/core/src/shared/utils/module.ts:162), `sanitize` (code/core/src/csf/csf-utils.ts:19), `sanitizeAddonName` (code/core/src/telemetry/storybook-metadata.ts:58), `sanitizeError` (code/core/src/telemetry/sanitize.ts:68), `scanAndTransformFiles` (code/core/src/common/utils/scan-and-transform-files.ts:13), `seedQueryState` (code/core/src/shared/open-service/query-state.ts:69), `selectComponentEntriesByComponentId` (code/core/src/common/utils/select-component-entry.ts:88), `selectLiveSnippetForStory` (code/core/src/shared/open-service/services/story-docs/live-snippet.ts:85), `selectManifestStoriesByComponentId` (code/core/src/common/utils/select-component-entry.ts:66), `selectReportedManifests` (code/core/src/shared/open-service/toolsets/docs/definition.ts:101), `selectSnippetForStory` (code/core/src/shared/open-service/services/story-docs/snippet.ts:23), `selectStoryDoc` (code/core/src/shared/open-service/services/story-docs/snippet.ts:15), `selectWarningForStory` (code/core/src/shared/open-service/services/story-docs/snippet.ts:35), `sendTelemetryError` (code/core/src/core-server/withTelemetry.ts:102), `serverRequire` (code/core/src/common/utils/interpret-require.ts:17), `services` (code/addons/docs/src/preset.ts:223), `setChannel` (code/core/src/channels/channel-slot.ts:54), `setCompodocJson` (code/addons/docs/src/angular/index.ts:6), `setImportSpecifiers` (code/core/src/csf-tools/estree/editor.ts:1727), `setIsNodeInPattern` (code/core/src/mocking-utils/esmWalker.ts:63), `setJSONDoc` (code/addons/docs/src/ember/index.ts:1), `setTelemetryEnabled` (code/core/src/telemetry/index.ts:86), `setup` (code/addons/vitest/src/vitest-plugin/global-setup.ts:71), `setupAddonInConfig` (code/core/src/common/utils/setup-addon-in-config.ts:21), `shortcutMatchesShortcut` (code/core/src/manager-api/lib/shortcut.ts:102), `shortcutToAriaKeyshortcuts` (code/core/src/manager-api/lib/shortcut.ts:177), `shortcutToHumanString` (code/core/src/manager-api/lib/shortcut.ts:172), `shouldSkipStoryDocsEmit` (code/core/src/docs-tools/storyDocsCodePanel.ts:36), `shouldWaitForServiceSnippet` (code/core/src/docs-tools/storyDocsCodePanel.ts:60), `skipsSkillsInCI` (code/core/src/cli/installSkills.ts:77), `slash` (code/core/src/shared/utils/paths.ts:8), `sortTSConfigs` (code/core/src/component-meta/ComponentMetaManager.ts:772), `specifierList` (code/core/src/csf-tools/estree/editor.ts:715), `statementSpan` (code/core/src/csf-tools/estree/editor.ts:1632), `staticDirs` (code/addons/vitest/src/preset.ts:192), `staticKey` (code/core/src/csf-tools/estree/nodes.ts:73), `stories` (code/core/src/core-server/presets/common-override-preset.ts:21), `storyInputArraySchema` (code/core/src/shared/open-service/toolsets/stories/story-input.ts:67), `storyNameFromExport` (code/core/src/csf/export-story.ts:18), `storyShapeError` (code/core/src/csf-tools/story-shape/normalize-story.ts:20), `storybookPeerDependencies` (code/core/src/common/peer-dependencies.ts), `str` (code/core/src/docs-tools/argTypes/docgen/utils/string.ts:1), `stringifyEnvs` (code/core/src/common/utils/envs.ts:46), `stringifyProcessEnvs` (code/core/src/common/utils/envs.ts:52), `stringifyQuery` (code/core/src/router/utils.ts:229), `stripHoles` (code/core/src/docs-tools/snippetTemplate.ts:104), `suggestESLintPlugin` (code/core/src/cli/eslintPlugin.ts:458), `supportedExtensions` (code/core/src/bin/loader.ts:19), `supportsAiSetup` (code/core/src/cli/installSkills.ts:57), `supportsSkills` (code/core/src/cli/installSkills.ts:36), `syncPreviewAddonsWithMainConfig` (code/core/src/common/utils/sync-main-preview-addons.ts:31), `syncStorybookAddons` (code/core/src/common/utils/sync-main-preview-addons.ts:16), `teardown` (code/addons/vitest/src/vitest-plugin/global-setup.ts:77), `telemetry` (code/core/src/telemetry/index.ts:216), `templateParts` (code/core/src/csf-tools/story-shape/utils.ts:26), `temporaryDirectory` (code/core/src/common/utils/cli.ts:18), `temporaryFile` (code/core/src/common/utils/cli.ts:47), `testStory` (code/addons/vitest/src/vitest-plugin/test-utils.ts:35), `textOf` (code/core/src/csf-tools/estree/ast.ts:436), `titleToPath` (code/core/src/csf/csf-utils.ts:69), `toDevkitVersion` (code/core/src/cli/angular/helpers.ts:22), `toId` (code/core/src/csf/csf-utils.ts:38), `toMcpToolName` (code/core/src/shared/open-service/toolset-names.ts:53), `toOverrides` (code/core/src/common/js-package-manager/overrides.ts:18), `toStoryTestResult` (code/core/src/shared/utils/to-story-test-result.ts:61), `toTestId` (code/core/src/csf/csf-utils.ts:42), `toTitle` (code/core/src/common/utils/get-storybook-refs.ts:84), `transformImports` (code/core/src/common/utils/transform-imports.ts:5), `typeScriptPackageForDocgen` (code/core/src/common/utils/typescript-for-docgen.ts:52), `typescript` (code/core/src/core-server/presets/common-override-preset.ts:28), `typescriptExtensionAlias` (code/core/src/common/utils/resolve-meta-component.ts:90), `unknownHoleKind` (code/core/src/docs-tools/snippetTemplate.ts:94), `unresolvedWarning` (code/core/src/csf-tools/story-shape/resolve-story-args.ts:101), `unwrapExpression` (code/core/src/csf-tools/estree/nodes.ts:57), `unwrapNpmInfoField` (code/core/src/common/js-package-manager/util.ts:218), `updateProjectRecord` (code/core/src/common/utils/project-record/project-record.ts:256), `useCopyButton` (code/core/src/shared/useCopyButton.ts:40), `useNavigate` (code/core/src/router/router.tsx:43), `useServiceCommand` (code/core/src/shared/open-service/use-service-command.ts:37), `useServiceQuery` (code/core/src/shared/open-service/use-service-query.ts:41), `useStatics` (code/core/src/core-server/utils/server-statics.ts:74), `useTabsState` (code/core/src/components/components/Tabs/TabsView.tsx:29), `usesRegisterHooks` (code/core/src/shared/utils/module.ts:53), `validateConfigurationFiles` (code/core/src/common/utils/validate-configuration-files.ts:11), `validateFrameworkName` (code/core/src/common/utils/validate-config.ts:17), `versions` (code/core/src/common/versions.ts), `viteCorePlugins` (code/builders/builder-vite/src/preset.ts:16), `viteFinal` (code/addons/docs/src/preset.ts:156), `vitestTransform` (code/core/src/csf-tools/vitest-plugin/transformer.ts:101), `walk` (code/core/src/csf-tools/estree/ast.ts:288), `warnOnYarn1` (code/core/src/common/js-package-manager/warnOnYarn1.ts:11), `webpack` (code/addons/docs/src/preset.ts:256), `withFileLock` (code/core/src/common/utils/file-lock.ts:167), `withHoleSpace` (code/core/src/docs-tools/snippetTemplate.ts:192), `withReset` (code/core/src/components/components/typography/lib/common.tsx:36), `withTelemetry` (code/core/src/core-server/withTelemetry.ts:219), `withoutTypeCalls` (code/core/src/csf-tools/estree/nodes.ts:124), `wrapExpression` (code/core/src/csf-tools/estree/editor.ts:1814), `wrapValuesWithGetAbsolutePathWrapper` (code/core/src/common/utils/wrap-getAbsolutePath-utils.ts:156), `writeConfig` (code/core/src/csf-tools/ConfigFile.ts:1154), `writeCsf` (code/core/src/csf-tools/CsfFile.ts:1492), `writeFileAsJson` (code/core/src/cli/helpers.ts:41)
- **Extraction Gaps:** `BaseProjectAnnotations` (not located), `ImportEdge` (not located), `LogMessageOptions` (not located), `ModuleResolveConfig` (not located), `PackageJson` (not located), `buildQueries` (code/core/src/test/testing-library.ts:49), `configure` (code/core/src/test/testing-library.ts:50), `createEvent` (code/core/src/test/testing-library.ts:51), `findAllByAltText` (code/core/src/test/testing-library.ts:53), `findAllByDisplayValue` (code/core/src/test/testing-library.ts:54), `findAllByLabelText` (code/core/src/test/testing-library.ts:55), `findAllByPlaceholderText` (code/core/src/test/testing-library.ts:56), `findAllByRole` (code/core/src/test/testing-library.ts:57), `findAllByTestId` (code/core/src/test/testing-library.ts:58), `findAllByText` (code/core/src/test/testing-library.ts:59), `findAllByTitle` (code/core/src/test/testing-library.ts:60), `findByAltText` (code/core/src/test/testing-library.ts:61), `findByDisplayValue` (code/core/src/test/testing-library.ts:62), `findByLabelText` (code/core/src/test/testing-library.ts:63), `findByPlaceholderText` (code/core/src/test/testing-library.ts:64), `findByRole` (code/core/src/test/testing-library.ts:65), `findByTestId` (code/core/src/test/testing-library.ts:66), `findByText` (code/core/src/test/testing-library.ts:67), `findByTitle` (code/core/src/test/testing-library.ts:68), `findMockRedirect` (not located), `fireEvent` (code/core/src/test/testing-library.ts:52), `getAllByAltText` (code/core/src/test/testing-library.ts:69), `getAllByDisplayValue` (code/core/src/test/testing-library.ts:70), `getAllByLabelText` (code/core/src/test/testing-library.ts:71), `getAllByPlaceholderText` (code/core/src/test/testing-library.ts:72), `getAllByRole` (code/core/src/test/testing-library.ts:73), `getAllByTestId` (code/core/src/test/testing-library.ts:74), `getAllByText` (code/core/src/test/testing-library.ts:75), `getAllByTitle` (code/core/src/test/testing-library.ts:76), `getByAltText` (code/core/src/test/testing-library.ts:77), `getByDisplayValue` (code/core/src/test/testing-library.ts:78), `getByLabelText` (code/core/src/test/testing-library.ts:79), `getByPlaceholderText` (code/core/src/test/testing-library.ts:80), `getByRole` (code/core/src/test/testing-library.ts:81), `getByTestId` (code/core/src/test/testing-library.ts:82), `getByText` (code/core/src/test/testing-library.ts:83), `getByTitle` (code/core/src/test/testing-library.ts:84), `getConfig` (code/core/src/test/testing-library.ts:85), `getDefaultNormalizer` (code/core/src/test/testing-library.ts:86), `getElementError` (code/core/src/test/testing-library.ts:87), `getNodeText` (code/core/src/test/testing-library.ts:88), `getPreviewBodyTemplate` (not located), `getPreviewHeadTemplate` (not located), `getQueriesForElement` (code/core/src/test/testing-library.ts:89), `getRoles` (code/core/src/test/testing-library.ts:90), `getSuggestedQuery` (code/core/src/test/testing-library.ts:91), `isInaccessible` (code/core/src/test/testing-library.ts:92), `isWebContainer` (not located), `logDOM` (code/core/src/test/testing-library.ts:93), `logRoles` (code/core/src/test/testing-library.ts:94), `prettyDOM` (code/core/src/test/testing-library.ts:95), `prettyFormat` (code/core/src/test/testing-library.ts:120), `queries` (code/core/src/test/testing-library.ts:96), `queryAllByAltText` (code/core/src/test/testing-library.ts:97), `queryAllByAttribute` (code/core/src/test/testing-library.ts:98), `queryAllByDisplayValue` (code/core/src/test/testing-library.ts:99), `queryAllByLabelText` (code/core/src/test/testing-library.ts:100), `queryAllByPlaceholderText` (code/core/src/test/testing-library.ts:101), `queryAllByRole` (code/core/src/test/testing-library.ts:102), `queryAllByTestId` (code/core/src/test/testing-library.ts:103), `queryAllByText` (code/core/src/test/testing-library.ts:104), `queryAllByTitle` (code/core/src/test/testing-library.ts:105), `queryByAltText` (code/core/src/test/testing-library.ts:106), `queryByAttribute` (code/core/src/test/testing-library.ts:107), `queryByDisplayValue` (code/core/src/test/testing-library.ts:108), `queryByLabelText` (code/core/src/test/testing-library.ts:109), `queryByPlaceholderText` (code/core/src/test/testing-library.ts:110), `queryByRole` (code/core/src/test/testing-library.ts:111), `queryByTestId` (code/core/src/test/testing-library.ts:112), `queryByText` (code/core/src/test/testing-library.ts:113), `queryByTitle` (code/core/src/test/testing-library.ts:114), `queryHelpers` (code/core/src/test/testing-library.ts:115), `screen` (code/core/src/test/testing-library.ts:116), `userEvent` (code/core/src/test/testing-library.ts:132), `waitFor` (code/core/src/test/testing-library.ts:117), `waitForElementToBeRemoved` (code/core/src/test/testing-library.ts:118), `within` (code/core/src/test/testing-library.ts:119)

### Category Scores

| Category | Score |
|----------|-------|
| Export Coverage | 100% |
| Signature Accuracy | 100% |
| Type Coverage | 100% |

**Notes:**

- **Read by eye:** `code/core/src/test/spy.ts`, which the extractor reports with a syntax error at line 18 (`export type * from '@vitest/spy';`). Reading it added one name the extraction lacks, `isMockFunction` (line 20, passed on from `@vitest/spy`), so the `tier_a_include` set holds 378 names where the stored count is 377.
- **Unread files:** none.
- **Unresolved star re-exports** (from another package, so they add no name): `code/addons/docs/src/mdx-react-shim.ts`: `export * from '@mdx-js/react'`; `code/core/src/mocking-utils/esmWalker.ts`: `export * from 'estree'`; `code/core/src/test/spy.ts` line 18: `export type * from '@vitest/spy'`; `code/frameworks/react-vite/src/index.ts`: `export * from '@storybook/react'`.
- **Inventory:** accepted by the validator with no violation and no warning; no form is left unbound for want of a place. Split-body mismatches: 0.
- **Command surface:** the scoped source declares no command, so the export surface decides the verdict and no shadow surface is scored.
- **Provenance line check:** 818 of 818 entries checked, 4 not at their definition line (`MaybeMocked`, `MaybeMockedDeep`, `MaybePartiallyMocked`, `MaybePartiallyMockedDeep`, all recorded at `code/core/src/test/spy.ts:18`).

## Coherence Analysis

**Mode:** Naive (structural validation only)
**Coherence category:** Not scored (weight redistributed)
**Migration Section:** Section 4b verification skipped: evidence-report.md pins no `t2_future_count`. For a skill create-skill made, re-run create-skill to regenerate the report with the field (create-stack-skill does not write it).

### Structural Findings

| # | Type | Severity | Detail | Line |
|---|------|----------|--------|------|

**Structural Issues:** 0

**Async/sync consistency (coherence-naive.md §2.5):** 13 exports have an example call; no finding. One reading is left open:

- `storybookTest` (references/addons.md:234, described at references/addons.md:252): its signature returns `Promise<Plugin[]>` and its one example call is not awaited. Reading taken: the call hands its result on, since it passes the promise to Vite's `plugins`, which resolves it, as the description says ("the caller does not await it") and as Storybook's own template writes it (`code/addons/vitest/templates/vitest.config.4.template.ts:18`). Left open by: "A call hands its result on when its `chainedMember` waits for it (`then`, `catch`, `join`, `get`), the example returns it (`return fetchData(x)` in an async function) or stores it and awaits it later", which does not name a promise passed to a consumer that awaits it. The other reading gives: a High `structural` gap, `naive-coherence: \`storybookTest\` described as async but example lacks \`await\``.

### Reference Consistency (split-body)

| # | Reference File | Export | Issue | Other Side | Reference Line | Contradicted Side |
|---|---------------|--------|-------|------------|---------------|-------------------|

**Exports Cross-Checked:** 191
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

**Checked:** Export Coverage against the surface on the Coverage Analysis section's Denominator line, Signature Accuracy, Type Coverage and External Validation
**Not checked:** what the prose says a call does, other than whether it is async or sync (compared with the examples), and whether the examples run (no step runs them)

**Threshold Source:** bundled default (80%)
**Weight Distribution:** naive (redistributed)
**Tier Adjustment:** none
**External Validators:** SKF Skill Check only
**Analysis Confidence:** full
**Tooling Status:** ok

## Gap Report

**Total Gaps:** 224
**Blocking (Critical + High):** 0
**Non-blocking (Medium + Low + Info):** 224

### Remediation Summary

| Severity | Count | Estimated Effort |
|----------|-------|------------------|
| Critical | 0 | None |
| High | 0 | None |
| Medium | 68 | stale-documentation (67): check each name against the source and the brief's scope, then update or remove its documentation or fix the scope (Update Skill does not repair it); metadata-drift (1): re-run Create Skill or edit the brief's scope, as each remediation says (counts that differ only by `Type::method` entries need no fix, and a hand edit of the counts does not hold) |
| Low | 4 | provenance-line (4): point each provenance entry at the file and line that define its export, and move its citations there |
| Info | 152 | observation (151): apply each only when you agree, as its remediation says, since it is advisory (a documented extra needs no change); multi-denominator (1): none, since the barrel and the documented surface measure different sets by design |
| **Total** | **224** | |

### GAP-006: Stale documentation: API_KeyCollection

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/story-types.md:274
**Export:** API_KeyCollection

**Issue:** `references/story-types.md:274` documents `API_KeyCollection`, which the entry point `code/core/src/manager-api/index.ts` exports and `code/core/src/manager-api/modules/shortcuts.ts:101` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `API_KeyCollection` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/manager-api/modules/shortcuts.ts:101`, where it is defined, since no `scope.include` glob covers that file. To keep its documentation, widen `scope.include` to cover that file; else remove the documentation of `API_KeyCollection` at references/story-types.md:274.

### GAP-015: Stale documentation: Args

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:417
**Export:** Args

**Issue:** `references/core-api.md:417` documents `Args`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:149` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `Args` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:149`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `Args` at references/core-api.md:417.

### GAP-022: Stale documentation: BaseAnnotations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/doc-blocks.md:77
**Export:** BaseAnnotations

**Issue:** `references/doc-blocks.md:77` documents `BaseAnnotations`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:340` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `BaseAnnotations` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:340`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `BaseAnnotations` at references/doc-blocks.md:77.

### GAP-024: Stale documentation: COMPONENT_TESTING_PANEL_ID

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/addons.md:195
**Export:** COMPONENT_TESTING_PANEL_ID

**Issue:** `references/addons.md:195` documents `COMPONENT_TESTING_PANEL_ID`, which the entry point `code/addons/vitest/src/constants.ts` exports and `code/core/src/component-testing/constants.ts:2` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `COMPONENT_TESTING_PANEL_ID` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/component-testing/constants.ts:2`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/component-testing/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/component-testing/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `COMPONENT_TESTING_PANEL_ID` at references/addons.md:195.

### GAP-025: Stale documentation: CSFFile

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:434
**Export:** CSFFile

**Issue:** `references/core-api.md:434` documents `CSFFile`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:92` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `CSFFile` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:92`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `CSFFile` at references/core-api.md:434.

### GAP-026: Stale documentation: Channel

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:107
**Export:** Channel

**Issue:** `references/core-api.md:107` documents `Channel`, which the entry point `code/core/src/channels/index.ts` exports and `code/core/src/channels/main.ts:22` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `Channel` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/channels/main.ts:22`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/channels/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/channels/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `Channel` at references/core-api.md:107.

### GAP-029: Stale documentation: ComponentAnnotations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:410
**Export:** ComponentAnnotations

**Issue:** `references/core-api.md:410` documents `ComponentAnnotations`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:445` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `ComponentAnnotations` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:445`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `ComponentAnnotations` at references/core-api.md:410.

### GAP-033: Stale documentation: DEEPLY_EQUAL

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/source-declarations.md:5
**Export:** DEEPLY_EQUAL

**Issue:** `references/source-declarations.md:5` documents `DEEPLY_EQUAL`, which the entry point `code/core/src/router/index.ts` exports and `code/core/src/router/utils.ts:46` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `DEEPLY_EQUAL` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/router/utils.ts:46`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/router/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/router/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `DEEPLY_EQUAL` at references/source-declarations.md:5.

### GAP-038: Stale documentation: DocsRenderFunction

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/source-declarations.md:5
**Export:** DocsRenderFunction

**Issue:** `references/source-declarations.md:5` documents `DocsRenderFunction`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/docs.ts:125` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `DocsRenderFunction` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/docs.ts:125`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `DocsRenderFunction` at references/source-declarations.md:5.

### GAP-049: Stale documentation: Globals

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:422
**Export:** Globals

**Issue:** `references/core-api.md:422` documents `Globals`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:161` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `Globals` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:161`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `Globals` at references/core-api.md:422.

### GAP-054: Stale documentation: IncludeExcludeOptions

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:452
**Export:** IncludeExcludeOptions

**Issue:** `references/core-api.md:452` documents `IncludeExcludeOptions`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/export-story.ts:5` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `IncludeExcludeOptions` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/export-story.ts:5`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `IncludeExcludeOptions` at references/core-api.md:452.

### GAP-057: Stale documentation: JsDocParam

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/source-declarations.md:5
**Export:** JsDocParam

**Issue:** `references/source-declarations.md:5` documents `JsDocParam`, which the entry point `code/core/src/docs-tools/index.ts` exports and `code/core/src/docs-tools/argTypes/docgen/PropDef.ts:3` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `JsDocParam` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/docs-tools/argTypes/docgen/PropDef.ts:3`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/docs-tools/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/docs-tools/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `JsDocParam` at references/source-declarations.md:5.

### GAP-059: Stale documentation: JsDocReturns

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/source-declarations.md:5
**Export:** JsDocReturns

**Issue:** `references/source-declarations.md:5` documents `JsDocReturns`, which the entry point `code/core/src/docs-tools/index.ts` exports and `code/core/src/docs-tools/argTypes/docgen/PropDef.ts:8` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `JsDocReturns` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/docs-tools/argTypes/docgen/PropDef.ts:8`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/docs-tools/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/docs-tools/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `JsDocReturns` at references/source-declarations.md:5.

### GAP-060: Stale documentation: JsDocTags

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/source-declarations.md:5
**Export:** JsDocTags

**Issue:** `references/source-declarations.md:5` documents `JsDocTags`, which the entry point `code/core/src/docs-tools/index.ts` exports and `code/core/src/docs-tools/argTypes/docgen/PropDef.ts:12` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `JsDocTags` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/docs-tools/argTypes/docgen/PropDef.ts:12`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/docs-tools/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/docs-tools/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `JsDocTags` at references/source-declarations.md:5.

### GAP-062: Stale documentation: Listener

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:266
**Export:** Listener

**Issue:** `references/core-api.md:266` documents `Listener`, which the entry point `code/core/src/channels/index.ts` exports and `code/core/src/channels/types.ts:24` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `Listener` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/channels/types.ts:24`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/channels/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/channels/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `Listener` at references/core-api.md:266.

### GAP-063: Stale documentation: LoaderFunction

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:414
**Export:** LoaderFunction

**Issue:** `references/core-api.md:414` documents `LoaderFunction`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:251` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `LoaderFunction` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:251`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `LoaderFunction` at references/core-api.md:414.

### GAP-074: Stale documentation: NormalizedComponentAnnotations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:436
**Export:** NormalizedComponentAnnotations

**Issue:** `references/core-api.md:436` documents `NormalizedComponentAnnotations`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:66` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `NormalizedComponentAnnotations` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:66`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `NormalizedComponentAnnotations` at references/core-api.md:436.

### GAP-075: Stale documentation: NormalizedProjectAnnotations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:436
**Export:** NormalizedProjectAnnotations

**Issue:** `references/core-api.md:436` documents `NormalizedProjectAnnotations`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:55` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `NormalizedProjectAnnotations` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:55`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `NormalizedProjectAnnotations` at references/core-api.md:436.

### GAP-076: Stale documentation: NormalizedStoryAnnotations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:436
**Export:** NormalizedStoryAnnotations

**Issue:** `references/core-api.md:436` documents `NormalizedStoryAnnotations`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:78` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `NormalizedStoryAnnotations` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:78`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `NormalizedStoryAnnotations` at references/core-api.md:436.

### GAP-077: Stale documentation: Parameters

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:415
**Export:** Parameters

**Issue:** `references/core-api.md:415` documents `Parameters`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:28` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `Parameters` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:28`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `Parameters` at references/core-api.md:415.

### GAP-078: Stale documentation: PlayFunction

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:419
**Export:** PlayFunction

**Issue:** `references/core-api.md:419` documents `PlayFunction`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:295` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `PlayFunction` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:295`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `PlayFunction` at references/core-api.md:419.

### GAP-079: Stale documentation: PreparedStory

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:435
**Export:** PreparedStory

**Issue:** `references/core-api.md:435` documents `PreparedStory`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:99` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `PreparedStory` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:99`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `PreparedStory` at references/core-api.md:435.

### GAP-082: Stale documentation: ProjectAnnotations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** SKILL.md:225
**Export:** ProjectAnnotations

**Issue:** `SKILL.md:225` documents `ProjectAnnotations`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:414` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `ProjectAnnotations` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:414`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `ProjectAnnotations` at SKILL.md:225.

### GAP-083: Stale documentation: PropDefaultValue

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/source-declarations.md:5
**Export:** PropDefaultValue

**Issue:** `references/source-declarations.md:5` documents `PropDefaultValue`, which the entry point `code/core/src/docs-tools/index.ts` exports and `code/core/src/docs-tools/argTypes/docgen/PropDef.ts:23` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `PropDefaultValue` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/docs-tools/argTypes/docgen/PropDef.ts:23`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/docs-tools/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/docs-tools/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `PropDefaultValue` at references/source-declarations.md:5.

### GAP-084: Stale documentation: PropSummaryValue

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/source-declarations.md:5
**Export:** PropSummaryValue

**Issue:** `references/source-declarations.md:5` documents `PropSummaryValue`, which the entry point `code/core/src/docs-tools/index.ts` exports and `code/core/src/docs-tools/argTypes/docgen/PropDef.ts:17` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `PropSummaryValue` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/docs-tools/argTypes/docgen/PropDef.ts:17`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/docs-tools/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/docs-tools/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `PropSummaryValue` at references/source-declarations.md:5.

### GAP-085: Stale documentation: PropType

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/source-declarations.md:5
**Export:** PropType

**Issue:** `references/source-declarations.md:5` documents `PropType`, which the entry point `code/core/src/docs-tools/index.ts` exports and `code/core/src/docs-tools/argTypes/docgen/PropDef.ts:22` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `PropType` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/docs-tools/argTypes/docgen/PropDef.ts:22`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/docs-tools/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/docs-tools/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `PropType` at references/source-declarations.md:5.

### GAP-088: Stale documentation: RenderContext

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:437
**Export:** RenderContext

**Issue:** `references/core-api.md:437` documents `RenderContext`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:136` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `RenderContext` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:136`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `RenderContext` at references/core-api.md:437.

### GAP-089: Stale documentation: RenderToCanvas

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:433
**Export:** RenderToCanvas

**Issue:** `references/core-api.md:433` documents `RenderToCanvas`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:38` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `RenderToCanvas` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:38`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `RenderToCanvas` at references/core-api.md:433.

### GAP-097: Stale documentation: SeparatorOptions

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:453
**Export:** SeparatorOptions

**Issue:** `references/core-api.md:453` documents `SeparatorOptions`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/csf-utils.ts:45` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `SeparatorOptions` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-utils.ts:45`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `SeparatorOptions` at references/core-api.md:453.

### GAP-103: Stale documentation: Status

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/source-declarations.md:5
**Export:** Status

**Issue:** `references/source-declarations.md:5` documents `Status`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/shared/status-store/index.ts:64` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `Status` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/shared/status-store/index.ts:64`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/shared/status-store/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/shared/status-store/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `Status` at references/source-declarations.md:5.

### GAP-104: Stale documentation: StoreOptions

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/story-types.md:269
**Export:** StoreOptions

**Issue:** `references/story-types.md:269` documents `StoreOptions`, which the entry point `code/core/src/manager-api/index.ts` exports and `code/core/src/manager-api/store.ts:55` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `StoreOptions` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/manager-api/store.ts:55`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/manager-api/store.ts` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/manager-api/store.ts` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `StoreOptions` at references/story-types.md:269.

### GAP-105: Stale documentation: StoryAnnotations

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:411
**Export:** StoryAnnotations

**Issue:** `references/core-api.md:411` documents `StoryAnnotations`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:538` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `StoryAnnotations` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:538`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `StoryAnnotations` at references/core-api.md:411.

### GAP-106: Stale documentation: StoryContextForEnhancers

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/story-types.md:182
**Export:** StoryContextForEnhancers

**Issue:** `references/story-types.md:182` documents `StoryContextForEnhancers`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:221` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `StoryContextForEnhancers` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:221`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `StoryContextForEnhancers` at references/story-types.md:182.

### GAP-107: Stale documentation: StoryContextUpdate

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/story-types.md:182
**Export:** StoryContextUpdate

**Issue:** `references/story-types.md:182` documents `StoryContextUpdate`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:241` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `StoryContextUpdate` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:241`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `StoryContextUpdate` at references/story-types.md:182.

### GAP-110: Stale documentation: StoryIdentifier

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/story-types.md:182
**Export:** StoryIdentifier

**Issue:** `references/story-types.md:182` documents `StoryIdentifier`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:18` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `StoryIdentifier` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:18`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `StoryIdentifier` at references/story-types.md:182.

### GAP-114: Stale documentation: StorybookParameters

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:431
**Export:** StorybookParameters

**Issue:** `references/core-api.md:431` documents `StorybookParameters`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/csf.ts:72` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `StorybookParameters` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/csf.ts:72`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `StorybookParameters` at references/core-api.md:431.

### GAP-115: Stale documentation: StrictArgs

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/story-types.md:190
**Export:** StrictArgs

**Issue:** `references/story-types.md:190` documents `StrictArgs`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:153` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `StrictArgs` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:153`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `StrictArgs` at references/story-types.md:190.

### GAP-135: Stale documentation: ViewMode

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:430
**Export:** ViewMode

**Issue:** `references/core-api.md:430` documents `ViewMode`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/story.ts:249` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `ViewMode` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/story.ts:249`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `ViewMode` at references/core-api.md:430.

### GAP-137: Stale documentation: WebRenderer

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:432
**Export:** WebRenderer

**Issue:** `references/core-api.md:432` documents `WebRenderer`, which the entry point `code/core/src/types/index.ts` exports and `code/core/src/types/modules/story.ts:28` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `WebRenderer` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/types/modules/story.ts:28`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/types/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/types/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `WebRenderer` at references/core-api.md:432.

### GAP-140: Stale documentation: clearChannel

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:107
**Export:** clearChannel

**Issue:** `references/core-api.md:107` documents `clearChannel`, which the entry point `code/core/src/channels/index.ts` exports and `code/core/src/channels/channel-slot.ts:60` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `clearChannel` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/channels/channel-slot.ts:60`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/channels/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/channels/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `clearChannel` at references/core-api.md:107.

### GAP-142: Stale documentation: combineTags

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:450
**Export:** combineTags

**Issue:** `references/core-api.md:450` documents `combineTags`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/csf-utils.ts:98` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `combineTags` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-utils.ts:98`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `combineTags` at references/core-api.md:450.

### GAP-144: Stale documentation: controlOrMetaKey

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/source-declarations.md:5
**Export:** controlOrMetaKey

**Issue:** `references/source-declarations.md:5` documents `controlOrMetaKey`, which the entry point `code/core/src/manager-api/index.ts` exports and `code/core/src/manager-api/lib/shortcut.ts:7` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `controlOrMetaKey` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/manager-api/lib/shortcut.ts:7`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/manager-api/lib/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/manager-api/lib/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `controlOrMetaKey` at references/source-declarations.md:5.

### GAP-145: Stale documentation: core

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/framework-config.md:114
**Export:** core

**Issue:** `references/framework-config.md:114` documents `core`, which the entry point `code/frameworks/react-vite/src/preset.ts` exports and `code/frameworks/react-vite/src/preset.ts:10` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `core` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/frameworks/react-vite/src/preset.ts:10`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/frameworks/react-vite/src/preset.ts` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/frameworks/react-vite/src/preset.ts` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `core` at references/framework-config.md:114.

### GAP-148: Stale documentation: deepDiff

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/source-declarations.md:5
**Export:** deepDiff

**Issue:** `references/source-declarations.md:5` documents `deepDiff`, which the entry point `code/core/src/router/index.ts` exports and `code/core/src/router/utils.ts:47` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `deepDiff` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/router/utils.ts:47`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/router/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/router/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `deepDiff` at references/source-declarations.md:5.

### GAP-151: Stale documentation: definePreviewAddon

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/addons.md:183
**Export:** definePreviewAddon

**Issue:** `references/addons.md:183` documents `definePreviewAddon`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/csf-factories.ts:95` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `definePreviewAddon` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-factories.ts:95`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `definePreviewAddon` at references/addons.md:183.

### GAP-152: Stale documentation: ensureChannel

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:107
**Export:** ensureChannel

**Issue:** `references/core-api.md:107` documents `ensureChannel`, which the entry point `code/core/src/channels/index.ts` exports and `code/core/src/channels/channel-slot.ts:75` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `ensureChannel` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/channels/channel-slot.ts:75`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/channels/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/channels/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `ensureChannel` at references/core-api.md:107.

### GAP-153: Stale documentation: experimental_MockUniversalStore

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:246
**Export:** experimental_MockUniversalStore

**Issue:** `references/core-api.md:246` documents `experimental_MockUniversalStore`, which the entry point `code/core/src/core-server/index.ts` exports and `code/core/src/shared/universal-store/mock.ts:40` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `experimental_MockUniversalStore` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/shared/universal-store/mock.ts:40`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/shared/universal-store/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/shared/universal-store/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `experimental_MockUniversalStore` at references/core-api.md:246.

### GAP-154: Stale documentation: experimental_getStatusStore

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:247
**Export:** experimental_getStatusStore

**Issue:** `references/core-api.md:247` documents `experimental_getStatusStore`, which the entry point `code/core/src/core-server/index.ts` exports and `code/core/src/core-server/stores/status.ts:27` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `experimental_getStatusStore` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/core-server/stores/status.ts:27`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/core-server/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/core-server/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `experimental_getStatusStore` at references/core-api.md:247.

### GAP-155: Stale documentation: experimental_getTestProviderStore

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:248
**Export:** experimental_getTestProviderStore

**Issue:** `references/core-api.md:248` documents `experimental_getTestProviderStore`, which the entry point `code/core/src/core-server/index.ts` exports and `code/core/src/core-server/stores/test-provider.ts:27` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `experimental_getTestProviderStore` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/core-server/stores/test-provider.ts:27`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/core-server/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/core-server/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `experimental_getTestProviderStore` at references/core-api.md:248.

### GAP-156: Stale documentation: experimental_useStatusStore

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:247
**Export:** experimental_useStatusStore

**Issue:** `references/core-api.md:247` documents `experimental_useStatusStore`, which the entry point `code/core/src/manager-api/index.ts` exports and `code/core/src/manager-api/stores/status.ts:15` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `experimental_useStatusStore` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/manager-api/stores/status.ts:15`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/manager-api/stores/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/manager-api/stores/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `experimental_useStatusStore` at references/core-api.md:247.

### GAP-157: Stale documentation: experimental_useTestProviderStore

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:248
**Export:** experimental_useTestProviderStore

**Issue:** `references/core-api.md:248` documents `experimental_useTestProviderStore`, which the entry point `code/core/src/manager-api/index.ts` exports and `code/core/src/manager-api/stores/test-provider.ts:17` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `experimental_useTestProviderStore` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/manager-api/stores/test-provider.ts:17`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/manager-api/stores/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/manager-api/stores/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `experimental_useTestProviderStore` at references/core-api.md:248.

### GAP-162: Stale documentation: getChannel

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:107
**Export:** getChannel

**Issue:** `references/core-api.md:107` documents `getChannel`, which the entry point `code/core/src/channels/index.ts` exports and `code/core/src/channels/channel-slot.ts:26` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `getChannel` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/channels/channel-slot.ts:26`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/channels/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/channels/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `getChannel` at references/core-api.md:107.

### GAP-172: Stale documentation: installNoopChannel

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:107
**Export:** installNoopChannel

**Issue:** `references/core-api.md:107` documents `installNoopChannel`, which the entry point `code/core/src/channels/index.ts` exports and `code/core/src/channels/channel-slot.ts:65` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `installNoopChannel` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/channels/channel-slot.ts:65`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/channels/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/channels/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `installNoopChannel` at references/core-api.md:107.

### GAP-173: Stale documentation: internal_UniversalStore

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:244
**Export:** internal_UniversalStore

**Issue:** `references/core-api.md:244` documents `internal_UniversalStore`, which the entry point `code/core/src/core-server/index.ts` exports and `code/core/src/shared/universal-store/index.ts:82` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `internal_UniversalStore` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/shared/universal-store/index.ts:82`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/shared/universal-store/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/shared/universal-store/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `internal_UniversalStore` at references/core-api.md:244.

### GAP-174: Stale documentation: internal_useUniversalStore

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:245
**Export:** internal_useUniversalStore

**Issue:** `references/core-api.md:245` documents `internal_useUniversalStore`, which the entry point `code/core/src/manager-api/index.ts` exports and `code/core/src/shared/universal-store/use-universal-store-manager.ts:18` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `internal_useUniversalStore` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/shared/universal-store/use-universal-store-manager.ts:18`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/shared/universal-store/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/shared/universal-store/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `internal_useUniversalStore` at references/core-api.md:245.

### GAP-175: Stale documentation: isExportStory

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:448
**Export:** isExportStory

**Issue:** `references/core-api.md:448` documents `isExportStory`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/export-story.ts:21` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `isExportStory` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/export-story.ts:21`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `isExportStory` at references/core-api.md:448.

### GAP-176: Stale documentation: isMacLike

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/source-declarations.md:5
**Export:** isMacLike

**Issue:** `references/source-declarations.md:5` documents `isMacLike`, which the entry point `code/core/src/manager-api/index.ts` exports and `code/core/src/manager-api/lib/platform.ts:3` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `isMacLike` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/manager-api/lib/platform.ts:3`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/manager-api/lib/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/manager-api/lib/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `isMacLike` at references/source-declarations.md:5.

### GAP-177: Stale documentation: isMeta

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:148
**Export:** isMeta

**Issue:** `references/core-api.md:148` documents `isMeta`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/csf-factories.ts:206` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `isMeta` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-factories.ts:206`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `isMeta` at references/core-api.md:148.

### GAP-179: Stale documentation: isStory

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:148
**Export:** isStory

**Issue:** `references/core-api.md:148` documents `isStory`, which the entry point `code/core/src/csf/index.ts` exports and `code/core/src/csf/csf-factories.ts:268` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `isStory` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-factories.ts:268`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `isStory` at references/core-api.md:148.

### GAP-184: Stale documentation: merge

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:262
**Export:** merge

**Issue:** `references/core-api.md:262` documents `merge`, which the entry point `code/core/src/manager-api/index.ts` exports and `code/core/src/manager-api/lib/merge.ts` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `merge` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/manager-api/lib/merge.ts`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/manager-api/lib/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/manager-api/lib/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `merge` at references/core-api.md:262.

### GAP-189: Stale documentation: parseKind

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:449
**Export:** parseKind

**Issue:** `references/core-api.md:449` documents `parseKind`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/csf-utils.ts:51` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `parseKind` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-utils.ts:51`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `parseKind` at references/core-api.md:449.

### GAP-194: Stale documentation: sanitize

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:451
**Export:** sanitize

**Issue:** `references/core-api.md:451` documents `sanitize`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/csf-utils.ts:19` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `sanitize` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-utils.ts:19`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `sanitize` at references/core-api.md:451.

### GAP-195: Stale documentation: setChannel

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:107
**Export:** setChannel

**Issue:** `references/core-api.md:107` documents `setChannel`, which the entry point `code/core/src/channels/index.ts` exports and `code/core/src/channels/channel-slot.ts:54` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `setChannel` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/channels/channel-slot.ts:54`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/channels/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/channels/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `setChannel` at references/core-api.md:107.

### GAP-204: Stale documentation: storyNameFromExport

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:447
**Export:** storyNameFromExport

**Issue:** `references/core-api.md:447` documents `storyNameFromExport`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/export-story.ts:18` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `storyNameFromExport` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/export-story.ts:18`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `storyNameFromExport` at references/core-api.md:447.

### GAP-205: Stale documentation: toId

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:445
**Export:** toId

**Issue:** `references/core-api.md:445` documents `toId`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/csf-utils.ts:38` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `toId` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-utils.ts:38`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `toId` at references/core-api.md:445.

### GAP-206: Stale documentation: toTestId

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/core-api.md:446
**Export:** toTestId

**Issue:** `references/core-api.md:446` documents `toTestId`, which the entry point `code/core/src/csf/csf-utils.ts` exports and `code/core/src/csf/csf-utils.ts:42` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `toTestId` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/core/src/csf/csf-utils.ts:42`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/core/src/csf/**` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/core/src/csf/**` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `toTestId` at references/core-api.md:446.

### GAP-218: Stale documentation: viteFinal

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/framework-config.md:118
**Export:** viteFinal

**Issue:** `references/framework-config.md:118` documents `viteFinal`, which the entry point `code/addons/docs/src/preset.ts` exports and `code/addons/docs/src/preset.ts:156` defines, a file `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out (`excluded.outsideScope`)

**Remediation:** Decide whether `viteFinal` belongs on the surface: `forge-data/oms-storybook-react-vite/skill-brief.yaml` scopes out `code/addons/docs/src/preset.ts:156`, where it is defined, since no `scope.include` glob covers that file and its `scope.exclude` glob `code/addons/docs/src/preset.ts` matches it. To keep its documentation, widen `scope.include` to cover that file and narrow `code/addons/docs/src/preset.ts` so it no longer matches that file (to remove the glob instead, record a `demoted-exclude` scope-expansion amendment in the brief); else remove the documentation of `viteFinal` at references/framework-config.md:118.

### GAP-219: metadata drift: barrel export counts diverge

**Severity:** Medium
**Category:** Coverage (metadata-drift)
**Source:** skills/oms-storybook-react-vite/11.0.7/oms-storybook-react-vite/metadata.json

**Issue:** stats.exports_public_api=2167, exports[].length=421 → 81% drift

**Remediation:** Re-run Create Skill, which rebuilds `exports[]` and `stats.exports_public_api` in `skills/oms-storybook-react-vite/11.0.7/oms-storybook-react-vite/metadata.json` from the source. Update Skill does not repair this drift: each time it writes the skill it recounts `stats.exports_public_api` from the source and keeps `exports[]`, adding or dropping only the names its provenance map changes, so a metadata patch does not hold.

### GAP-221: Provenance line is not the definition of MaybeMocked

**Severity:** Low
**Category:** Coverage (provenance-line)
**Source:** code/core/src/test/spy.ts:18
**Export:** MaybeMocked

**Issue:** the provenance map records `MaybeMocked` at `code/core/src/test/spy.ts:18`, which is not the line that defines it; the lines that define it are 3.

**Remediation:** Set the provenance `source_line` of `MaybeMocked` in `code/core/src/test/spy.ts` to its definition line (3) and move its citations to that line; update-skill `--from-test-report` applies this when the file defines it on one line.

### GAP-222: Provenance line is not the definition of MaybeMockedDeep

**Severity:** Low
**Category:** Coverage (provenance-line)
**Source:** code/core/src/test/spy.ts:18
**Export:** MaybeMockedDeep

**Issue:** the provenance map records `MaybeMockedDeep` at `code/core/src/test/spy.ts:18`, which is not the line that defines it; the lines that define it are 4.

**Remediation:** Set the provenance `source_line` of `MaybeMockedDeep` in `code/core/src/test/spy.ts` to its definition line (4) and move its citations to that line; update-skill `--from-test-report` applies this when the file defines it on one line.

### GAP-223: Provenance line is not the definition of MaybePartiallyMocked

**Severity:** Low
**Category:** Coverage (provenance-line)
**Source:** code/core/src/test/spy.ts:18
**Export:** MaybePartiallyMocked

**Issue:** the provenance map records `MaybePartiallyMocked` at `code/core/src/test/spy.ts:18`, which is not the line that defines it; the lines that define it are 5.

**Remediation:** Set the provenance `source_line` of `MaybePartiallyMocked` in `code/core/src/test/spy.ts` to its definition line (5) and move its citations to that line; update-skill `--from-test-report` applies this when the file defines it on one line.

### GAP-224: Provenance line is not the definition of MaybePartiallyMockedDeep

**Severity:** Low
**Category:** Coverage (provenance-line)
**Source:** code/core/src/test/spy.ts:18
**Export:** MaybePartiallyMockedDeep

**Issue:** the provenance map records `MaybePartiallyMockedDeep` at `code/core/src/test/spy.ts:18`, which is not the line that defines it; the lines that define it are 6.

**Remediation:** Set the provenance `source_line` of `MaybePartiallyMockedDeep` in `code/core/src/test/spy.ts` to its definition line (6) and move its citations to that line; update-skill `--from-test-report` applies this when the file defines it on one line.

### GAP-001: Not checked by script: A11yParameters

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/addons.md:50
**Export:** A11yParameters

**Issue:** the skill documents `A11yParameters` at `references/addons.md:50` otherwise than the source: The field `a11y?` recorded for A11yParameters is not a member of the exported interface at params.ts:20 (context, options, config, disable, test). The documenting line says it is the field of the same-named, unexported wrapper in types.ts, and code/addons/a11y/src/types.ts:7 does declare `a11y?: A11yParams`, so the line is accurate for that other declaration. (`code/addons/a11y/src/params.ts:20`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-002: Not checked by script: ArgTypes

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/story-types.md:196
**Export:** ArgTypes

**Issue:** the skill documents `ArgTypes` at `references/story-types.md:196` otherwise than the source: The mapped member `[name in keyof TArgs]: InputType` is not a member of the ArgTypes doc block at ArgTypes.tsx:214 (props of, include, exclude, sort). The documenting line writes the CSF type of the same name, and code/core/src/csf/story.ts:158 declares it exactly so, so the line is accurate for that other declaration. (`code/addons/docs/src/blocks/blocks/ArgTypes.tsx:214`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-003: Not checked by script: EVENTS

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/source-declarations.md:17
**Export:** EVENTS

**Issue:** the skill documents `EVENTS` at `references/source-declarations.md:17` otherwise than the source: the members RESULT, REQUEST, RUNNING, ERROR and MANUAL are not in the declaration the check gives, which declares only UPDATE; they are the members of the a11y addon's own EVENTS, code/addons/a11y/src/constants.ts:17, the declaration this row cites (`code/core/src/backgrounds/constants.ts:5`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-004: Not checked by script: StorybookTheme

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:299
**Export:** StorybookTheme

**Issue:** the skill documents `StorybookTheme` at `references/core-api.md:299` otherwise than the source: lists `button` and `boolean` among StorybookTheme's members, but the interface declares neither: only its index signature `[key: string]: any` admits them, and `convert` sets them on the object it returns (code/core/src/theming/convert.ts:152, :157). The other seven names listed (`color`, `background`, `typography`, `animation`, `easing`, `input`, `brand`) are declared. (`code/core/src/theming/types.ts:71`)

**Remediation:** Correct the documentation to match the source; no script checks this.

### GAP-005: Documented extra: API_Action

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/manager-api/modules/shortcuts.ts:132
**Export:** API_Action

**Issue:** `references/source-declarations.md:292` documents `API_Action`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `API_Action` is a documented extra, a name the source still declares at `code/core/src/manager-api/modules/shortcuts.ts:132` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-007: Documented extra: API_MatchableAction

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/manager-api/modules/shortcuts.ts:139
**Export:** API_MatchableAction

**Issue:** `references/source-declarations.md:293` documents `API_MatchableAction`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `API_MatchableAction` is a documented extra, a name the source still declares at `code/core/src/manager-api/modules/shortcuts.ts:139` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-008: Documented extra: API_Shortcuts

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/manager-api/modules/shortcuts.ts:103
**Export:** API_Shortcuts

**Issue:** `references/source-declarations.md:291` documents `API_Shortcuts`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `API_Shortcuts` is a documented extra, a name the source still declares at `code/core/src/manager-api/modules/shortcuts.ts:103` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-009: Documented extra: ArgControl

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/ArgControl.tsx:48
**Export:** ArgControl

**Issue:** `references/source-declarations.md:103` documents `ArgControl`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ArgControl` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/ArgControl.tsx:48` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-010: Documented extra: ArgControlProps

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/ArgControl.tsx:19
**Export:** ArgControlProps

**Issue:** `references/source-declarations.md:102` documents `ArgControlProps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ArgControlProps` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/ArgControl.tsx:19` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-011: Documented extra: ArgJsDoc

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/ArgJsDoc.tsx:86
**Export:** ArgJsDoc

**Issue:** `references/source-declarations.md:109` documents `ArgJsDoc`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ArgJsDoc` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/ArgJsDoc.tsx:86` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-012: Documented extra: ArgRow

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/ArgRow.tsx:107
**Export:** ArgRow

**Issue:** `references/source-declarations.md:115` documents `ArgRow`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ArgRow` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/ArgRow.tsx:107` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-013: Documented extra: ArgType

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/types.ts:39
**Export:** ArgType

**Issue:** `references/source-declarations.md:171` documents `ArgType`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ArgType` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/types.ts:39` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-014: Documented extra: ArgValue

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/ArgValue.tsx:229
**Export:** ArgValue

**Issue:** `references/source-declarations.md:121` documents `ArgValue`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ArgValue` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/ArgValue.tsx:229` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-016: Documented extra: ArgsStore

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/ArgsStore.ts:28
**Export:** ArgsStore

**Issue:** `references/source-declarations.md:386` documents `ArgsStore`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ArgsStore` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/ArgsStore.ts:28` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-017: Documented extra: ArgsTableError

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:194
**Export:** ArgsTableError

**Issue:** `references/source-declarations.md:128` documents `ArgsTableError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ArgsTableError` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:194` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-018: Documented extra: ArgsTableLoadingProps

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:235
**Export:** ArgsTableLoadingProps

**Issue:** `references/source-declarations.md:130` documents `ArgsTableLoadingProps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ArgsTableLoadingProps` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:235` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-019: Documented extra: ArgsTableOptionProps

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:211
**Export:** ArgsTableOptionProps

**Issue:** `references/source-declarations.md:129` documents `ArgsTableOptionProps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ArgsTableOptionProps` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:211` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-020: Documented extra: ArgsTableProps

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:239
**Export:** ArgsTableProps

**Issue:** `references/source-declarations.md:131` documents `ArgsTableProps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ArgsTableProps` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:239` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-021: Documented extra: BUILT_IN_FILTERS

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/shared/constants/tags.ts:33
**Export:** BUILT_IN_FILTERS

**Issue:** `references/source-declarations.md:476` documents `BUILT_IN_FILTERS`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `BUILT_IN_FILTERS` is a documented extra, a name the source still declares at `code/core/src/shared/constants/tags.ts:33` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-023: Documented extra: Box

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/highlight/types.ts:85
**Export:** Box

**Issue:** `references/source-declarations.md:280` documents `Box`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Box` is a documented extra, a name the source still declares at `code/core/src/highlight/types.ts:85` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-027: Documented extra: CheckboxControl

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/options/Checkbox.tsx:57
**Export:** CheckboxControl

**Issue:** `references/doc-blocks.md:286` documents `CheckboxControl`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CheckboxControl` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/options/Checkbox.tsx:57` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-028: Documented extra: ColorControlProps

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/Color.tsx:366
**Export:** ColorControlProps

**Issue:** `references/doc-blocks.md:264` documents `ColorControlProps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ColorControlProps` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/Color.tsx:366` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-030: Documented extra: ContentResizeBroadcast

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:407
**Export:** ContentResizeBroadcast

**Issue:** `references/source-declarations.md:371` documents `ContentResizeBroadcast`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ContentResizeBroadcast` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:407` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-031: Documented extra: ContentResizeBroadcastOptions

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:402
**Export:** ContentResizeBroadcastOptions

**Issue:** `references/source-declarations.md:370` documents `ContentResizeBroadcastOptions`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ContentResizeBroadcastOptions` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:402` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-032: Documented extra: ControlsMatchers

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/inferControls.ts:15
**Export:** ControlsMatchers

**Issue:** `references/source-declarations.md:469` documents `ControlsMatchers`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ControlsMatchers` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/inferControls.ts:15` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-034: Documented extra: DOCUMENTATION_DISCREPANCY_LINK

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/a11y/src/constants.ts:13
**Export:** DOCUMENTATION_DISCREPANCY_LINK

**Issue:** `references/source-declarations.md:16` documents `DOCUMENTATION_DISCREPANCY_LINK`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DOCUMENTATION_DISCREPANCY_LINK` is a documented extra, a name the source still declares at `code/addons/a11y/src/constants.ts:13` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-035: Documented extra: DocgenServiceRows

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/argTypesShared.ts:36
**Export:** DocgenServiceRows

**Issue:** `references/source-declarations.md:51` documents `DocgenServiceRows`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DocgenServiceRows` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/argTypesShared.ts:36` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-036: Documented extra: DocsContent

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/DocsPage.tsx:60
**Export:** DocsContent

**Issue:** `references/source-declarations.md:183` documents `DocsContent`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DocsContent` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/DocsPage.tsx:60` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-037: Documented extra: DocsPageWrapper

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/DocsPage.tsx:457
**Export:** DocsPageWrapper

**Issue:** `references/source-declarations.md:185` documents `DocsPageWrapper`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DocsPageWrapper` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/DocsPage.tsx:457` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-039: Documented extra: DocsSlugger

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/DocsSluggerContext.ts:6
**Export:** DocsSlugger

**Issue:** `references/source-declarations.md:41` documents `DocsSlugger`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DocsSlugger` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/DocsSluggerContext.ts:6` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-040: Documented extra: DocsSluggerContext

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/DocsSluggerContext.ts:10
**Export:** DocsSluggerContext

**Issue:** `references/source-declarations.md:43` documents `DocsSluggerContext`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DocsSluggerContext` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/DocsSluggerContext.ts:10` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-041: Documented extra: DocsWrapper

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/DocsPage.tsx:438
**Export:** DocsWrapper

**Issue:** `references/source-declarations.md:184` documents `DocsWrapper`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DocsWrapper` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/DocsPage.tsx:438` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-042: Documented extra: Empty

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/Empty.tsx:33
**Export:** Empty

**Issue:** `references/source-declarations.md:137` documents `Empty`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Empty` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/Empty.tsx:33` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-043: Documented extra: EmptyBlock

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/EmptyBlock.tsx:23
**Export:** EmptyBlock

**Issue:** `references/source-declarations.md:191` documents `EmptyBlock`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `EmptyBlock` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/EmptyBlock.tsx:23` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-044: Documented extra: EnhancedNodeResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/a11y/src/types.ts:41
**Export:** EnhancedNodeResult

**Issue:** `references/source-declarations.md:26` documents `EnhancedNodeResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `EnhancedNodeResult` is a documented extra, a name the source still declares at `code/addons/a11y/src/types.ts:41` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-045: Documented extra: EnhancedResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/a11y/src/types.ts:45
**Export:** EnhancedResult

**Issue:** `references/source-declarations.md:27` documents `EnhancedResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `EnhancedResult` is a documented extra, a name the source still declares at `code/addons/a11y/src/types.ts:45` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-046: Documented extra: EnhancedResults

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/a11y/src/types.ts:49
**Export:** EnhancedResults

**Issue:** `references/source-declarations.md:28` documents `EnhancedResults`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `EnhancedResults` is a documented extra, a name the source still declares at `code/addons/a11y/src/types.ts:49` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-047: Documented extra: EventMap

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/addons/hooks.ts:509
**Export:** EventMap

**Issue:** `references/source-declarations.md:302` documents `EventMap`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `EventMap` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/addons/hooks.ts:509` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-048: Documented extra: ExtractedStory

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/StoryStore.ts:66
**Export:** ExtractedStory

**Issue:** `references/source-declarations.md:406` documents `ExtractedStory`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ExtractedStory` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/StoryStore.ts:66` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-050: Documented extra: GlobalsStore

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/GlobalsStore.ts:6
**Export:** GlobalsStore

**Issue:** `references/source-declarations.md:392` documents `GlobalsStore`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `GlobalsStore` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/GlobalsStore.ts:6` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-051: Documented extra: Highlight

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/highlight/types.ts:75
**Export:** Highlight

**Issue:** `references/source-declarations.md:279` documents `Highlight`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Highlight` is a documented extra, a name the source still declares at `code/core/src/highlight/types.ts:75` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-052: Documented extra: HighlightParameters

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/highlight/types.ts:7
**Export:** HighlightParameters

**Issue:** `references/source-declarations.md:278` documents `HighlightParameters`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `HighlightParameters` is a documented extra, a name the source still declares at `code/core/src/highlight/types.ts:7` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-053: Documented extra: IFrame

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/IFrame.tsx:22
**Export:** IFrame

**Issue:** `references/source-declarations.md:197` documents `IFrame`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `IFrame` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/IFrame.tsx:22` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-055: Documented extra: InferArgTypesContext

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/inferArgTypes.ts:15
**Export:** InferArgTypesContext

**Issue:** `references/source-declarations.md:463` documents `InferArgTypesContext`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `InferArgTypesContext` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/inferArgTypes.ts:15` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-056: Documented extra: InferControlsContext

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/inferControls.ts:21
**Export:** InferControlsContext

**Issue:** `references/core-api.md:130` documents `InferControlsContext`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `InferControlsContext` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/inferControls.ts:21` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-058: Documented extra: JsDocParamDeprecated

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/types.ts:9
**Export:** JsDocParamDeprecated

**Issue:** `references/source-declarations.md:164` documents `JsDocParamDeprecated`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `JsDocParamDeprecated` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/types.ts:9` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-061: Documented extra: JsonNodeAccordion

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/react-editable-json-tree/JsonNodeAccordion.tsx:70
**Export:** JsonNodeAccordion

**Issue:** `references/source-declarations.md:258` documents `JsonNodeAccordion`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `JsonNodeAccordion` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/react-editable-json-tree/JsonNodeAccordion.tsx:70` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-064: Documented extra: MAX_Z_INDEX

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/highlight/constants.ts:9
**Export:** MAX_Z_INDEX

**Issue:** `references/source-declarations.md:271` documents `MAX_Z_INDEX`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MAX_Z_INDEX` is a documented extra, a name the source still declares at `code/core/src/highlight/constants.ts:9` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-065: Documented extra: MIN_TOUCH_AREA_SIZE

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/highlight/constants.ts:10
**Export:** MIN_TOUCH_AREA_SIZE

**Issue:** `references/source-declarations.md:272` documents `MIN_TOUCH_AREA_SIZE`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MIN_TOUCH_AREA_SIZE` is a documented extra, a name the source still declares at `code/core/src/highlight/constants.ts:10` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-066: Documented extra: MakeDecoratorOptions

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/addons/make-decorator.ts:9
**Export:** MakeDecoratorOptions

**Issue:** `references/source-declarations.md:309` documents `MakeDecoratorOptions`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MakeDecoratorOptions` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/addons/make-decorator.ts:9` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-067: Documented extra: MakeDecoratorResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/addons/make-decorator.ts:7
**Export:** MakeDecoratorResult

**Issue:** `references/source-declarations.md:308` documents `MakeDecoratorResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MakeDecoratorResult` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/addons/make-decorator.ts:7` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-068: Not checked by script: MaybeMocked (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:71
**Export:** MaybeMocked

**Issue:** `references/core-api.md:71` documents `MaybeMocked`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:18`), which no script resolves

**Remediation:** No change unless the other package does not export `MaybeMocked`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:18`), and no script reads them, so check by hand that the package exports `MaybeMocked`.

### GAP-069: Not checked by script: MaybeMockedDeep (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:72
**Export:** MaybeMockedDeep

**Issue:** `references/core-api.md:72` documents `MaybeMockedDeep`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:18`), which no script resolves

**Remediation:** No change unless the other package does not export `MaybeMockedDeep`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:18`), and no script reads them, so check by hand that the package exports `MaybeMockedDeep`.

### GAP-070: Not checked by script: MaybePartiallyMocked (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:73
**Export:** MaybePartiallyMocked

**Issue:** `references/core-api.md:73` documents `MaybePartiallyMocked`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:18`), which no script resolves

**Remediation:** No change unless the other package does not export `MaybePartiallyMocked`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:18`), and no script reads them, so check by hand that the package exports `MaybePartiallyMocked`.

### GAP-071: Not checked by script: MaybePartiallyMockedDeep (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:74
**Export:** MaybePartiallyMockedDeep

**Issue:** `references/core-api.md:74` documents `MaybePartiallyMockedDeep`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:18`), which no script resolves

**Remediation:** No change unless the other package does not export `MaybePartiallyMockedDeep`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:18`), and no script reads them, so check by hand that the package exports `MaybePartiallyMockedDeep`.

### GAP-072: Documented extra: MaybePromise

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/Preview.tsx:58
**Export:** MaybePromise

**Issue:** `references/source-declarations.md:315` documents `MaybePromise`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MaybePromise` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/Preview.tsx:58` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-073: Not checked by script: MockInstance (another package's export *)

**Severity:** Info
**Category:** Structural (observation)
**Source:** references/core-api.md:70
**Export:** MockInstance

**Issue:** `references/core-api.md:70` documents `MockInstance`, which the enumerated source API surface lacks; a file the skill cites passes on another package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:18`), which no script resolves

**Remediation:** No change unless the other package does not export `MockInstance`: a file the skill cites passes on that package's names through `export type * from '@vitest/spy';` (`code/core/src/test/spy.ts:18`), and no script reads them, so check by hand that the package exports `MockInstance`.

### GAP-080: Documented extra: PreviewProps

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/Preview.tsx:24
**Export:** PreviewProps

**Issue:** `references/source-declarations.md:203` documents `PreviewProps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PreviewProps` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/Preview.tsx:24` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-081: Documented extra: PreviewSkeleton

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/Preview.tsx:307
**Export:** PreviewSkeleton

**Issue:** `references/source-declarations.md:204` documents `PreviewSkeleton`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PreviewSkeleton` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/Preview.tsx:307` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-086: Documented extra: RadioControl

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/options/Radio.tsx:57
**Export:** RadioControl

**Issue:** `references/doc-blocks.md:287` documents `RadioControl`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RadioControl` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/options/Radio.tsx:57` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-087: Documented extra: ReactParameters

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/renderers/react/src/types.ts:19
**Export:** ReactParameters

**Issue:** `references/story-types.md:355` documents `ReactParameters`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ReactParameters` is a documented extra, a name the source still declares at `code/renderers/react/src/types.ts:19` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-090: Documented extra: RuleType

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/a11y/src/types.ts:33
**Export:** RuleType

**Issue:** `references/source-declarations.md:25` documents `RuleType`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RuleType` is a documented extra, a name the source still declares at `code/addons/a11y/src/types.ts:33` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-091: Documented extra: SNIPPET_WARNING_LABEL

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/SnippetWarning.tsx:9
**Export:** SNIPPET_WARNING_LABEL

**Issue:** `references/source-declarations.md:210` documents `SNIPPET_WARNING_LABEL`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SNIPPET_WARNING_LABEL` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/SnippetWarning.tsx:9` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-092: Documented extra: SectionRow

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/SectionRow.tsx:112
**Export:** SectionRow

**Issue:** `references/source-declarations.md:144` documents `SectionRow`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SectionRow` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/SectionRow.tsx:112` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-093: Documented extra: SectionRowProps

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/SectionRow.tsx:11
**Export:** SectionRowProps

**Issue:** `references/source-declarations.md:143` documents `SectionRowProps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SectionRowProps` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/SectionRow.tsx:11` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-094: Documented extra: SelectControl

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/options/Select.tsx:194
**Export:** SelectControl

**Issue:** `references/doc-blocks.md:288` documents `SelectControl`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SelectControl` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/options/Select.tsx:194` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-095: Documented extra: Selection

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/SelectionStore.ts:12
**Export:** Selection

**Issue:** `references/source-declarations.md:322` documents `Selection`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Selection` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/SelectionStore.ts:12` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-096: Documented extra: SelectionSpecifier

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/SelectionStore.ts:5
**Export:** SelectionSpecifier

**Issue:** `references/source-declarations.md:321` documents `SelectionSpecifier`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SelectionSpecifier` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/SelectionStore.ts:5` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-098: Documented extra: ShowErrorArgs

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/renderers/react/src/types.ts:14
**Export:** ShowErrorArgs

**Issue:** `references/source-declarations.md:509` documents `ShowErrorArgs`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ShowErrorArgs` is a documented extra, a name the source still declares at `code/renderers/react/src/types.ts:14` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-099: Documented extra: Skeleton

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/Skeleton.tsx:69
**Export:** Skeleton

**Issue:** `references/source-declarations.md:150` documents `Skeleton`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Skeleton` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/Skeleton.tsx:69` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-100: Documented extra: SnippetWarning

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/SnippetWarning.tsx:26
**Export:** SnippetWarning

**Issue:** `references/source-declarations.md:212` documents `SnippetWarning`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SnippetWarning` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/SnippetWarning.tsx:26` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-101: Documented extra: SnippetWarningProps

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/SnippetWarning.tsx:20
**Export:** SnippetWarningProps

**Issue:** `references/source-declarations.md:211` documents `SnippetWarningProps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SnippetWarningProps` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/SnippetWarning.tsx:20` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-102: Documented extra: SourceError

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/Source.tsx:35
**Export:** SourceError

**Issue:** `references/source-declarations.md:218` documents `SourceError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SourceError` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/Source.tsx:35` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-108: Documented extra: StoryFnReactReturnType

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/renderers/react/src/types.ts:37
**Export:** StoryFnReactReturnType

**Issue:** `references/source-declarations.md:510` documents `StoryFnReactReturnType`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `StoryFnReactReturnType` is a documented extra, a name the source still declares at `code/renderers/react/src/types.ts:37` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-109: Documented extra: StoryFreezerOptions

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/setupStoryFreezer.ts:277
**Export:** StoryFreezerOptions

**Issue:** `references/source-declarations.md:379` documents `StoryFreezerOptions`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `StoryFreezerOptions` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/setupStoryFreezer.ts:277` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-111: Documented extra: StoryIndexStore

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/StoryIndexStore.ts:19
**Export:** StoryIndexStore

**Issue:** `references/source-declarations.md:399` documents `StoryIndexStore`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `StoryIndexStore` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/StoryIndexStore.ts:19` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-112: Documented extra: StorySkeleton

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/Story.tsx:153
**Export:** StorySkeleton

**Issue:** `references/source-declarations.md:226` documents `StorySkeleton`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `StorySkeleton` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/Story.tsx:153` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-113: Documented extra: StorySpecifier

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/StoryIndexStore.ts:7
**Export:** StorySpecifier

**Issue:** `references/source-declarations.md:398` documents `StorySpecifier`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `StorySpecifier` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/StoryIndexStore.ts:7` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-116: Documented extra: StyledSyntaxHighlighter

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/Source.tsx:19
**Export:** StyledSyntaxHighlighter

**Issue:** `references/source-declarations.md:219` documents `StyledSyntaxHighlighter`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `StyledSyntaxHighlighter` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/Source.tsx:19` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-117: Documented extra: SubAPI

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/manager-api/modules/shortcuts.ts:36
**Export:** SubAPI

**Issue:** `references/core-api.md:264` documents `SubAPI`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SubAPI` is a documented extra, a name the source still declares at `code/core/src/manager-api/modules/shortcuts.ts:36` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-118: Documented extra: SubState

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/manager-api/modules/shortcuts.ts:32
**Export:** SubState

**Issue:** `references/source-declarations.md:289` documents `SubState`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SubState` is a documented extra, a name the source still declares at `code/core/src/manager-api/modules/shortcuts.ts:32` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-119: Documented extra: TRAILING_INSET

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/Toolbar.tsx:35
**Export:** TRAILING_INSET

**Issue:** `references/source-declarations.md:239` documents `TRAILING_INSET`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TRAILING_INSET` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/Toolbar.tsx:35` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-120: Documented extra: TabbedArgsTable

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/TabbedArgsTable.tsx:21
**Export:** TabbedArgsTable

**Issue:** `references/source-declarations.md:157` documents `TabbedArgsTable`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TabbedArgsTable` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/TabbedArgsTable.tsx:21` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-121: Documented extra: TabbedArgsTableProps

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/TabbedArgsTable.tsx:13
**Export:** TabbedArgsTableProps

**Issue:** `references/source-declarations.md:156` documents `TabbedArgsTableProps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TabbedArgsTableProps` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/TabbedArgsTable.tsx:13` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-122: Documented extra: TableAnnotation

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/types.ts:32
**Export:** TableAnnotation

**Issue:** `references/source-declarations.md:170` documents `TableAnnotation`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TableAnnotation` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/types.ts:32` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-123: Documented extra: TableWrapper

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:22
**Export:** TableWrapper

**Issue:** `references/source-declarations.md:127` documents `TableWrapper`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TableWrapper` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:22` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-124: Documented extra: TagList

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/examples/TagList.tsx:9
**Export:** TagList

**Issue:** `references/source-declarations.md:265` documents `TagList`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TagList` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/examples/TagList.tsx:9` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-125: Documented extra: TagListProps

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/examples/TagList.tsx:3
**Export:** TagListProps

**Issue:** `references/source-declarations.md:264` documents `TagListProps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TagListProps` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/examples/TagList.tsx:3` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-126: Documented extra: ThemeAddonState

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/themes/src/types.ts:1
**Export:** ThemeAddonState

**Issue:** `references/addons.md:114` documents `ThemeAddonState`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ThemeAddonState` is a documented extra, a name the source still declares at `code/addons/themes/src/types.ts:1` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-127: Documented extra: ThemesParameters

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/themes/src/types.ts:6
**Export:** ThemesParameters

**Issue:** `references/addons.md:115` documents `ThemesParameters`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ThemesParameters` is a documented extra, a name the source still declares at `code/addons/themes/src/types.ts:6` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-128: Documented extra: TocParameters

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/TableOfContents.tsx:24
**Export:** TocParameters

**Issue:** `references/source-declarations.md:232` documents `TocParameters`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TocParameters` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/TableOfContents.tsx:24` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-129: Documented extra: ToolbarProps

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/Toolbar.tsx:33
**Export:** ToolbarProps

**Issue:** `references/source-declarations.md:238` documents `ToolbarProps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ToolbarProps` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/Toolbar.tsx:33` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-130: Documented extra: TypesetProps

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/Typeset.tsx:39
**Export:** TypesetProps

**Issue:** `references/source-declarations.md:245` documents `TypesetProps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TypesetProps` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/Typeset.tsx:39` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-131: Documented extra: UI_STATE_ID

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/a11y/src/constants.ts:5
**Export:** UI_STATE_ID

**Issue:** `references/source-declarations.md:14` documents `UI_STATE_ID`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `UI_STATE_ID` is a documented extra, a name the source still declares at `code/addons/a11y/src/constants.ts:5` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-132: Documented extra: UNTARGETED

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/args.ts:202
**Export:** UNTARGETED

**Issue:** `references/source-declarations.md:416` documents `UNTARGETED`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `UNTARGETED` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/args.ts:202` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-133: Documented extra: USER_TAG_FILTER

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/shared/constants/tags.ts:50
**Export:** USER_TAG_FILTER

**Issue:** `references/source-declarations.md:477` documents `USER_TAG_FILTER`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `USER_TAG_FILTER` is a documented extra, a name the source still declares at `code/core/src/shared/constants/tags.ts:50` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-134: Documented extra: VISION_GLOBAL_KEY

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/a11y/src/constants.ts:4
**Export:** VISION_GLOBAL_KEY

**Issue:** `references/source-declarations.md:13` documents `VISION_GLOBAL_KEY`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `VISION_GLOBAL_KEY` is a documented extra, a name the source still declares at `code/addons/a11y/src/constants.ts:4` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-136: Documented extra: WebProjectAnnotations

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/index.ts:3
**Export:** WebProjectAnnotations

**Issue:** `references/source-declarations.md:349` documents `WebProjectAnnotations`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `WebProjectAnnotations` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/index.ts:3` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-138: Documented extra: chromeDark

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/theming/modules/syntax.ts:12
**Export:** chromeDark

**Issue:** `references/source-declarations.md:496` documents `chromeDark`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `chromeDark` is a documented extra, a name the source still declares at `code/core/src/theming/modules/syntax.ts:12` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-139: Documented extra: chromeLight

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/theming/modules/syntax.ts:59
**Export:** chromeLight

**Issue:** `references/source-declarations.md:497` documents `chromeLight`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `chromeLight` is a documented extra, a name the source still declares at `code/core/src/theming/modules/syntax.ts:59` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-141: Documented extra: combineStorySorts

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/shared/story-index/sortStories.ts:27
**Export:** combineStorySorts

**Issue:** `references/source-declarations.md:483` documents `combineStorySorts`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `combineStorySorts` is a documented extra, a name the source still declares at `code/core/src/shared/story-index/sortStories.ts:27` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-143: Documented extra: composeProjectAnnotationsWithCore

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/csf/composeProjectAnnotationsWithCore.ts:30
**Export:** composeProjectAnnotationsWithCore

**Issue:** `references/source-declarations.md:433` documents `composeProjectAnnotationsWithCore`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `composeProjectAnnotationsWithCore` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/csf/composeProjectAnnotationsWithCore.ts:30` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-146: Documented extra: createDocsSlugger

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/DocsSluggerContext.ts:8
**Export:** createDocsSlugger

**Issue:** `references/source-declarations.md:42` documents `createDocsSlugger`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `createDocsSlugger` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/DocsSluggerContext.ts:8` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-147: Documented extra: createExpect

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/test/expect.ts:100
**Export:** createExpect

**Issue:** `references/source-declarations.md:490` documents `createExpect`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `createExpect` is a documented extra, a name the source still declares at `code/core/src/test/expect.ts:100` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-149: Documented extra: defaultComponents

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/DocsRenderer.tsx:18
**Export:** defaultComponents

**Issue:** `references/source-declarations.md:35` documents `defaultComponents`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `defaultComponents` is a documented extra, a name the source still declares at `code/addons/docs/src/DocsRenderer.tsx:18` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-150: Documented extra: defaultShortcuts

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/manager-api/modules/shortcuts.ts:152
**Export:** defaultShortcuts

**Issue:** `references/source-declarations.md:294` documents `defaultShortcuts`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `defaultShortcuts` is a documented extra, a name the source still declares at `code/core/src/manager-api/modules/shortcuts.ts:152` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-158: Documented extra: extractComponentArgTypes

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/argTypesShared.ts:12
**Export:** extractComponentArgTypes

**Issue:** `references/source-declarations.md:49` documents `extractComponentArgTypes`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `extractComponentArgTypes` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/argTypesShared.ts:12` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-159: Documented extra: extractSubcomponentArgTypes

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/argTypesShared.ts:24
**Export:** extractSubcomponentArgTypes

**Issue:** `references/source-declarations.md:50` documents `extractSubcomponentArgTypes`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `extractSubcomponentArgTypes` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/argTypesShared.ts:24` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-160: Documented extra: getArrayField

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/csf/composeConfigs.ts:16
**Export:** getArrayField

**Issue:** `references/source-declarations.md:425` documents `getArrayField`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `getArrayField` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/csf/composeConfigs.ts:16` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-161: Documented extra: getBlockBackgroundStyle

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/BlockBackgroundStyles.tsx:3
**Export:** getBlockBackgroundStyle

**Issue:** `references/source-declarations.md:177` documents `getBlockBackgroundStyle`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `getBlockBackgroundStyle` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/BlockBackgroundStyles.tsx:3` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-163: Documented extra: getControlId

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/helpers.ts:14
**Export:** getControlId

**Issue:** `references/source-declarations.md:251` documents `getControlId`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `getControlId` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/helpers.ts:14` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-164: Documented extra: getControlSetterButtonId

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/controls/helpers.ts:40
**Export:** getControlSetterButtonId

**Issue:** `references/source-declarations.md:252` documents `getControlSetterButtonId`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `getControlSetterButtonId` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/controls/helpers.ts:40` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-165: Documented extra: getEmbedResizeViewport

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/getEmbedResizeViewport.ts:14
**Export:** getEmbedResizeViewport

**Issue:** `references/source-declarations.md:343` documents `getEmbedResizeViewport`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `getEmbedResizeViewport` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/getEmbedResizeViewport.ts:14` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-166: Documented extra: getField

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/csf/composeConfigs.ts:9
**Export:** getField

**Issue:** `references/source-declarations.md:424` documents `getField`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `getField` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/csf/composeConfigs.ts:9` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-167: Documented extra: getObjectField

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/csf/composeConfigs.ts:26
**Export:** getObjectField

**Issue:** `references/source-declarations.md:426` documents `getObjectField`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `getObjectField` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/csf/composeConfigs.ts:26` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-168: Documented extra: getSelectionSpecifierFromPath

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/UrlStore.ts:80
**Export:** getSelectionSpecifierFromPath

**Issue:** `references/source-declarations.md:330` documents `getSelectionSpecifierFromPath`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `getSelectionSpecifierFromPath` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/UrlStore.ts:80` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-169: Documented extra: getSingletonField

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/csf/composeConfigs.ts:33
**Export:** getSingletonField

**Issue:** `references/source-declarations.md:427` documents `getSingletonField`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `getSingletonField` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/csf/composeConfigs.ts:33` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-170: Documented extra: groupArgsByTarget

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/args.ts:203
**Export:** groupArgsByTarget

**Issue:** `references/source-declarations.md:417` documents `groupArgsByTarget`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `groupArgsByTarget` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/args.ts:203` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-171: Documented extra: init

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/manager-api/modules/shortcuts.ts:199
**Export:** init

**Issue:** `references/source-declarations.md:295` documents `init`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `init` is a documented extra, a name the source still declares at `code/core/src/manager-api/modules/shortcuts.ts:199` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-178: Documented extra: isPassThroughContainer

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:198
**Export:** isPassThroughContainer

**Issue:** `references/source-declarations.md:369` documents `isPassThroughContainer`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `isPassThroughContainer` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:198` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-180: Documented extra: isTestEnvironment

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/render/animation-utils.ts:5
**Export:** isTestEnvironment

**Issue:** `references/source-declarations.md:362` documents `isTestEnvironment`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `isTestEnvironment` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/render/animation-utils.ts:5` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-181: Documented extra: isViewportOverlayUnderlay

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:180
**Export:** isViewportOverlayUnderlay

**Issue:** `references/source-declarations.md:368` documents `isViewportOverlayUnderlay`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `isViewportOverlayUnderlay` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:180` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-182: Documented extra: keys

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/manager-api/modules/shortcuts.ts:28
**Export:** keys

**Issue:** `references/source-declarations.md:288` documents `keys`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `keys` is a documented extra, a name the source still declares at `code/core/src/manager-api/modules/shortcuts.ts:28` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-183: Documented extra: mapArgsToTypes

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/args.ts:76
**Export:** mapArgsToTypes

**Issue:** `references/source-declarations.md:412` documents `mapArgsToTypes`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `mapArgsToTypes` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/args.ts:76` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-185: Documented extra: mkColor

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/theming/utils.ts:5
**Export:** mkColor

**Issue:** `references/source-declarations.md:503` documents `mkColor`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `mkColor` is a documented extra, a name the source still declares at `code/core/src/theming/utils.ts:5` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-186: Documented extra: noTargetArgs

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/args.ts:217
**Export:** noTargetArgs

**Issue:** `references/source-declarations.md:418` documents `noTargetArgs`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `noTargetArgs` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/args.ts:217` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-187: Documented extra: normalizeComponentAnnotations

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/csf/normalizeComponentAnnotations.ts:7
**Export:** normalizeComponentAnnotations

**Issue:** `references/source-declarations.md:445` documents `normalizeComponentAnnotations`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `normalizeComponentAnnotations` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/csf/normalizeComponentAnnotations.ts:7` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-188: Documented extra: parseArgsParam

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/parseArgsParam.ts:103
**Export:** parseArgsParam

**Issue:** `references/source-declarations.md:356` documents `parseArgsParam`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `parseArgsParam` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/parseArgsParam.ts:103` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-190: Documented extra: pathToId

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/UrlStore.ts:19
**Export:** pathToId

**Issue:** `references/source-declarations.md:328` documents `pathToId`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `pathToId` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/UrlStore.ts:19` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-191: Documented extra: picky

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/StoryStore.ts:41
**Export:** picky

**Issue:** `references/source-declarations.md:405` documents `picky`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `picky` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/StoryStore.ts:41` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-192: Documented extra: prepareContext

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/csf/prepareStory.ts:302
**Export:** prepareContext

**Issue:** `references/source-declarations.md:451` documents `prepareContext`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `prepareContext` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/csf/prepareStory.ts:302` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-193: Documented extra: processCSFFile

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/csf/processCSFFile.ts:36
**Export:** processCSFFile

**Issue:** `references/source-declarations.md:457` documents `processCSFFile`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `processCSFFile` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/csf/processCSFFile.ts:36` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-196: Documented extra: setPath

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/UrlStore.ts:48
**Export:** setPath

**Issue:** `references/source-declarations.md:329` documents `setPath`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `setPath` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/UrlStore.ts:48` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-197: Documented extra: setupContentResizeBroadcast

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:418
**Export:** setupContentResizeBroadcast

**Issue:** `references/source-declarations.md:372` documents `setupContentResizeBroadcast`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `setupContentResizeBroadcast` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:418` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-198: Documented extra: setupStoryFreezer

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/setupStoryFreezer.ts:282
**Export:** setupStoryFreezer

**Issue:** `references/source-declarations.md:380` documents `setupStoryFreezer`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `setupStoryFreezer` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/setupStoryFreezer.ts:282` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-199: Documented extra: shouldAutoplay

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/embedMode.ts:6
**Export:** shouldAutoplay

**Issue:** `references/source-declarations.md:337` documents `shouldAutoplay`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `shouldAutoplay` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/embedMode.ts:6` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-200: Documented extra: shouldEmbed

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/embedMode.ts:1
**Export:** shouldEmbed

**Issue:** `references/source-declarations.md:336` documents `shouldEmbed`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `shouldEmbed` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/embedMode.ts:1` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-201: Documented extra: shouldFreeze

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/preview-web/setupStoryFreezer.ts:30
**Export:** shouldFreeze

**Issue:** `references/source-declarations.md:378` documents `shouldFreeze`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `shouldFreeze` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/preview-web/setupStoryFreezer.ts:30` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-202: Documented extra: sortStoriesV6

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/shared/story-index/sortStories.ts:86
**Export:** sortStoriesV6

**Issue:** `references/source-declarations.md:484` documents `sortStoriesV6`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `sortStoriesV6` is a documented extra, a name the source still declares at `code/core/src/shared/story-index/sortStories.ts:86` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-203: Documented extra: storyBlockIdFromId

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/components/Story.tsx:35
**Export:** storyBlockIdFromId

**Issue:** `references/source-declarations.md:225` documents `storyBlockIdFromId`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `storyBlockIdFromId` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/components/Story.tsx:35` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-207: Documented extra: useDocgenServiceRows

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/argTypesShared.ts:52
**Export:** useDocgenServiceRows

**Issue:** `references/source-declarations.md:52` documents `useDocgenServiceRows`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `useDocgenServiceRows` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/argTypesShared.ts:52` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-208: Documented extra: useDocsStories

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/useDocsStories.ts:11
**Export:** useDocsStories

**Issue:** `references/source-declarations.md:78` documents `useDocsStories`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `useDocsStories` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/useDocsStories.ts:11` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-209: Documented extra: usePrimaryStory

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/usePrimaryStory.ts:13
**Export:** usePrimaryStory

**Issue:** `references/doc-blocks.md:33` documents `usePrimaryStory`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `usePrimaryStory` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/usePrimaryStory.ts:13` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-210: Documented extra: useQuerySubscription

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/use-query-subscription.ts:28
**Export:** useQuerySubscription

**Issue:** `references/source-declarations.md:58` documents `useQuerySubscription`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `useQuerySubscription` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/use-query-subscription.ts:28` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-211: Documented extra: useServiceDocgen

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/use-service-docgen.ts:21
**Export:** useServiceDocgen

**Issue:** `references/source-declarations.md:64` documents `useServiceDocgen`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `useServiceDocgen` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/use-service-docgen.ts:21` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-212: Documented extra: useServiceStory

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/use-service-story-docs.ts:23
**Export:** useServiceStory

**Issue:** `references/source-declarations.md:70` documents `useServiceStory`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `useServiceStory` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/use-service-story-docs.ts:23` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-213: Documented extra: useServiceStoryDoc

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/use-service-story-docs.ts:48
**Export:** useServiceStoryDoc

**Issue:** `references/source-declarations.md:71` documents `useServiceStoryDoc`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `useServiceStoryDoc` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/use-service-story-docs.ts:48` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-214: Documented extra: useServiceStoryLiveSnippet

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/use-service-story-docs.ts:54
**Export:** useServiceStoryLiveSnippet

**Issue:** `references/source-declarations.md:72` documents `useServiceStoryLiveSnippet`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `useServiceStoryLiveSnippet` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/use-service-story-docs.ts:54` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-215: Documented extra: useSyncExternalStoreShim

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/useSyncExternalStoreShim.ts:20
**Export:** useSyncExternalStoreShim

**Issue:** `references/source-declarations.md:90` documents `useSyncExternalStoreShim`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `useSyncExternalStoreShim` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/useSyncExternalStoreShim.ts:20` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-216: Documented extra: useTransformCode

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/addons/docs/src/blocks/blocks/useTransformCode.tsx:16
**Export:** useTransformCode

**Issue:** `references/source-declarations.md:96` documents `useTransformCode`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `useTransformCode` is a documented extra, a name the source still declares at `code/addons/docs/src/blocks/blocks/useTransformCode.tsx:16` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-217: Documented extra: validateOptions

**Severity:** Info
**Category:** Structural (observation)
**Source:** code/core/src/preview-api/modules/store/args.ts:116
**Export:** validateOptions

**Issue:** `references/source-declarations.md:413` documents `validateOptions`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validateOptions` is a documented extra, a name the source still declares at `code/core/src/preview-api/modules/store/args.ts:116` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-220: multi-denominator reporting: barrel vs documented surface

**Severity:** Info
**Category:** Coverage (multi-denominator)
**Source:** skills/oms-storybook-react-vite/11.0.7/oms-storybook-react-vite/metadata.json

**Issue:** barrel=2167, documented=818

**Remediation:** No action required: the barrel and the documented surface measure different sets by design, and the report records both counts.

### Discovery Quality

**Discovery Test:** PASS (3/3)

| # | Prompt | Selected Skill | Result |
|---|--------|----------------|--------|
| 1 | hey, can you write up isolated examples for our button component, one per variant, and make one of them actually click the button and check that the handler got called? | oms-storybook-react-vite (high) | PASS |
| 2 | in our component workshop I'd like a light/dark switch in the toolbar so every example re-renders in the theme I pick, how do I wire that up for all of them at once? | oms-storybook-react-vite (high) | PASS |
| 3 | I need a docs page for our card component, mostly prose in markdown, but with the live examples embedded and a table of its props people can play with. can you put that together? | oms-storybook-react-vite (medium) | PASS |

Catalog: 4 skills (oms-cocoindex, oms-cognee, oms-storybook-react-vite, oms-uitripled). The prompts are synthesized, since the skill's own examples name exports. Each router had no file or shell tool and used no tool.

## Claim Checks (advisory)

Deterministic checks of the package against itself: no model ran and nothing was fetched. They are advice: no finding here changes the score, the verdict, the hard gate or the exit code, and none is in the Gap Report.

- **Checked:** package disagrees with itself (tier count, item total, T2 annotations, list count, corrected count); doc provenance not pinned (moving branch in doc_sources, moving branch in a citation, unversioned docs page); history stated as present (older version stated as current, contradicted by a later note)
- **Findings:** package disagrees with itself 0, doc provenance not pinned 2, history stated as present 0

| # | Where | Shape | Finding |
|---|---|---|---|
| 1 | `SKILL.md:40` | doc provenance not pinned | [EXT:https://storybook.js.org/docs/get-started/frameworks/react-vite/] (3 citations) cites a docs page whose URL names no version, and no doc_sources entry records it with a content hash and fetch date: the claim cannot be re-checked at v11.0.7 |
| 2 | `references/framework-config.md:248` | doc provenance not pinned | [EXT:https://storybook.js.org/docs/api] cites a docs page whose URL names no version, and no doc_sources entry records it with a content hash and fetch date: the claim cannot be re-checked at v11.0.7 |
