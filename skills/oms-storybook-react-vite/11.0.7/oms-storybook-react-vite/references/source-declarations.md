# Source Declarations Not Exported by Any Package Entry

These names are declared with `export` in the source files this skill covers, but no package entry point re-exports these declarations at v11.0.7, so **you cannot import them**, apart from the names listed next. They are listed to help when you read a stack trace, a type error or Storybook's own source. If a snippet imports any other name below, the import is wrong.

An entry does export something under these names, so an import from that entry is valid: `hideArgTypes` (`storybook/internal/docs-tools`), `DEEPLY_EQUAL` (`storybook/internal/router`), `DOCUMENTATION_LINK` (`@storybook/addon-vitest/constants`), `DocsRenderFunction` (`storybook/internal/types`), `EVENTS` (`storybook/backgrounds`, `storybook/internal/instrumenter`), `JsDocParam` (`storybook/internal/docs-tools`), `JsDocReturns` (`storybook/internal/docs-tools`), `JsDocTags` (`storybook/internal/docs-tools`), `Listener` (`storybook/internal/channels`), `PropDefaultValue` (`storybook/internal/docs-tools`), `PropSummaryValue` (`storybook/internal/docs-tools`), `PropType` (`storybook/internal/docs-tools`), `STATUS_TYPE_ID_A11Y` (`@storybook/addon-vitest/constants`), `STATUS_TYPE_ID_COMPONENT_TEST` (`@storybook/addon-vitest/constants`), `Status` (`storybook/internal/types`), `controlOrMetaKey` (`storybook/manager-api`), `deepDiff` (`storybook/internal/router`), `isMacLike` (`storybook/manager-api`).

153 declarations, grouped by file. Each row quotes the source on one line, without comments. It leaves out `export` in most rows, the `type` or `interface` keyword that the Kind column gives, the `type` keyword of the two `re-export` rows, the body of a function or of a styled component, and the members of a class. Every other constant, type, interface and enum is written in full. `useQuerySubscription` lists its two overloads and then the implementation's signature, separated by `|`. `PreviewProps`, `SectionRow` and `storyBlockIdFromId` write out a type that the source refers to by name, and `SectionRow` also leaves out its parameter list.

## `code/addons/a11y/src/constants.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `VISION_GLOBAL_KEY` | const | `` const VISION_GLOBAL_KEY = `vision` `` | `[AST:code/addons/a11y/src/constants.ts:L4]` |
| `UI_STATE_ID` | const | `` const UI_STATE_ID = `${ADDON_ID}/ui` `` | `[AST:code/addons/a11y/src/constants.ts:L5]` |
| `DOCUMENTATION_LINK` | const | `const DOCUMENTATION_LINK = 'writing-tests/accessibility-testing'` | `[AST:code/addons/a11y/src/constants.ts:L12]` |
| `DOCUMENTATION_DISCREPANCY_LINK` | const | `` const DOCUMENTATION_DISCREPANCY_LINK = `${DOCUMENTATION_LINK}#why-are-my-tests-failing-in-different-environments` `` | `[AST:code/addons/a11y/src/constants.ts:L13]` |
| `EVENTS` | const | `const EVENTS = { RESULT, REQUEST, RUNNING, ERROR, MANUAL }` | `[AST:code/addons/a11y/src/constants.ts:L17]` |
| `STATUS_TYPE_ID_COMPONENT_TEST` | const | `const STATUS_TYPE_ID_COMPONENT_TEST = 'storybook/component-test'` | `[AST:code/addons/a11y/src/constants.ts:L19]` |
| `STATUS_TYPE_ID_A11Y` | const | `const STATUS_TYPE_ID_A11Y = 'storybook/a11y'` | `[AST:code/addons/a11y/src/constants.ts:L20]` |

## `code/addons/a11y/src/types.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `RuleType` | const | `const RuleType = { VIOLATION: 'violations', PASS: 'passes', INCOMPLETION: 'incomplete', } as const` | `[AST:code/addons/a11y/src/types.ts:L33]` |
| `EnhancedNodeResult` | type | `EnhancedNodeResult = NodeResult & { linkPath: string; };` | `[AST:code/addons/a11y/src/types.ts:L41]` |
| `EnhancedResult` | type | `EnhancedResult = Omit<Result, 'nodes'> & { nodes: EnhancedNodeResult[]; };` | `[AST:code/addons/a11y/src/types.ts:L45]` |
| `EnhancedResults` | type | `EnhancedResults = Omit<AxeResults, 'incomplete' \| 'passes' \| 'violations'> & { incomplete: EnhancedResult[]; passes: EnhancedResult[]; violations: EnhancedResult[]; };` | `[AST:code/addons/a11y/src/types.ts:L49]` |
| `Status` | type | `Status = \| 'initial' \| 'manual' \| 'running' \| 'error' \| 'component-test-error' \| 'ran' \| 'ready';` | `[AST:code/addons/a11y/src/types.ts:L60]` |

## `code/addons/docs/src/DocsRenderer.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `defaultComponents` | const | `const defaultComponents: Record<string, any> = { code: CodeOrSourceMdx, a: AnchorMdx, ...HeadersMdx, }` | `[AST:code/addons/docs/src/DocsRenderer.tsx:L18]` |

## `code/addons/docs/src/blocks/blocks/DocsSluggerContext.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `DocsSlugger` | type | `DocsSlugger = GithubSlugger;` | `[AST:code/addons/docs/src/blocks/blocks/DocsSluggerContext.ts:L6]` |
| `createDocsSlugger` | function | `const createDocsSlugger = () =>` | `[AST:code/addons/docs/src/blocks/blocks/DocsSluggerContext.ts:L8]` |
| `DocsSluggerContext` | const | `const DocsSluggerContext: Context<DocsSlugger \| null> = createContext<DocsSlugger \| null>( null )` | `[AST:code/addons/docs/src/blocks/blocks/DocsSluggerContext.ts:L10]` |

## `code/addons/docs/src/blocks/blocks/argTypesShared.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `extractComponentArgTypes` | function | `export function extractComponentArgTypes( component: Renderer['component'], parameters: Parameters ): StrictArgTypes`: Runs the renderer's docgen extractor against a component, throwing when it is unavailable | `[AST:code/addons/docs/src/blocks/blocks/argTypesShared.ts:L12]` |
| `extractSubcomponentArgTypes` | function | `export function extractSubcomponentArgTypes( subcomponents: Record<string, Renderer['component']> \| undefined, parameters: Parameters ): Record<string, StrictArgTypes>`: Extracts argTypes for each declared subcomponent via the renderer's docgen extractor | `[AST:code/addons/docs/src/blocks/blocks/argTypesShared.ts:L24]` |
| `DocgenServiceRows` | type | `DocgenServiceRows = { serviceComponentName: string; mainRows: StrictArgTypes; subcomponentRows: Record<string, StrictArgTypes>; };` | `[AST:code/addons/docs/src/blocks/blocks/argTypesShared.ts:L36]` |
| `useDocgenServiceRows` | function | `export function useDocgenServiceRows({ componentId, storyId, parameters, initialArgs, customArgTypes, }: { componentId: string; storyId?: string; parameters?: Parameters; initialArgs?: Args; customArgTypes?: StrictArgTypes; }): { rows: DocgenServiceRows \| null; isInitialLoading: boolean }`: Shared docgen-service recipe for the ArgTypes and Controls blocks behind `docgenServer` | `[AST:code/addons/docs/src/blocks/blocks/argTypesShared.ts:L52]` |

## `code/addons/docs/src/blocks/blocks/use-query-subscription.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `useQuerySubscription` | function | `export function useQuerySubscription<TInput, TOutput>( cacheKey: string, query: Query<TInput, TOutput>, input: TInput ): QueryState<TOutput>; \| export function useQuerySubscription<TInput, TOutput, TSelected>( cacheKey: string, query: Query<TInput, TOutput>, input: TInput, selector: (value: TOutput) => TSelected ): QueryState<TSelected>; \| export function useQuerySubscription<TInput, TOutput, TSelected>( cacheKey: string, query: Query<TInput, TOutput>, input: TInput, selector?: (value: TOutput) => TSelected ): QueryState<TOutput \| TSelected>`: React 16/17-safe subscription to a single open-service query, shared by the preview-side docs hooks | `[AST:code/addons/docs/src/blocks/blocks/use-query-subscription.ts:L28]` |

## `code/addons/docs/src/blocks/blocks/use-service-docgen.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `useServiceDocgen` | function | `export function useServiceDocgen(id: string): QueryState<DocgenPayload \| undefined>`: Subscribes docs blocks to the preview's local `core/docgen` runtime | `[AST:code/addons/docs/src/blocks/blocks/use-service-docgen.ts:L21]` |

## `code/addons/docs/src/blocks/blocks/use-service-story-docs.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `useServiceStory` | function | `export function useServiceStory<TSelected>( storyId: string, selector: (payload: StoryDocsPayload \| undefined, storyId: string) => TSelected ): QueryState<TSelected>`: Subscribes docs blocks to one story in the preview's local `core/story-docs` runtime | `[AST:code/addons/docs/src/blocks/blocks/use-service-story-docs.ts:L23]` |
| `useServiceStoryDoc` | function | `export function useServiceStoryDoc(storyId: string): QueryState<StoryDoc \| undefined>`: Convenience hook for the common case: the story-docs entry for one story | `[AST:code/addons/docs/src/blocks/blocks/use-service-story-docs.ts:L48]` |
| `useServiceStoryLiveSnippet` | function | `export function useServiceStoryLiveSnippet( story: PreparedStory, args: StoryArgs ): QueryState<{ snippet?: string; warning?: string }>` | `[AST:code/addons/docs/src/blocks/blocks/use-service-story-docs.ts:L54]` |

## `code/addons/docs/src/blocks/blocks/useDocsStories.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `useDocsStories` | function | `const useDocsStories = ({ includePrimary = true } = {}): PreparedStory[] =>` | `[AST:code/addons/docs/src/blocks/blocks/useDocsStories.ts:L11]` |

## `code/addons/docs/src/blocks/blocks/usePrimaryStory.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `usePrimaryStory` | function | `const usePrimaryStory = (): PreparedStory \| undefined =>`: Returns the primary story for the current docs page | `[AST:code/addons/docs/src/blocks/blocks/usePrimaryStory.ts:L13]` |

## `code/addons/docs/src/blocks/blocks/useSyncExternalStoreShim.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `useSyncExternalStoreShim` | function | `export function useSyncExternalStoreShim<T>( subscribe: (onStoreChange: () => void) => () => void, getSnapshot: () => T ): T`: Inlined fallback for React's `useSyncExternalStore` | `[AST:code/addons/docs/src/blocks/blocks/useSyncExternalStoreShim.ts:L20]` |

## `code/addons/docs/src/blocks/blocks/useTransformCode.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `useTransformCode` | function | `export function useTransformCode( source: TransformedSource, transform: \| ((code: string, storyContext: ReducedStoryContext) => string \| Promise<string>) \| undefined, storyContext: ReducedStoryContext ): TransformedSource` | `[AST:code/addons/docs/src/blocks/blocks/useTransformCode.tsx:L16]` |

## `code/addons/docs/src/blocks/components/ArgsTable/ArgControl.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `ArgControlProps` | interface | `ArgControlProps { row: ArgType; arg: any; updateArgs: (args: Args) => void; isRequired: boolean; storyId?: string; controlsId?: string; }` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/ArgControl.tsx:L19]` |
| `ArgControl` | function | `const ArgControl: FC<ArgControlProps> = ({ row, arg, updateArgs, isRequired, storyId, controlsId, }) =>` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/ArgControl.tsx:L48]` |

## `code/addons/docs/src/blocks/components/ArgsTable/ArgJsDoc.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `ArgJsDoc` | function | `const ArgJsDoc: FC<ArgJsDocArgs> = ({ tags }) =>` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/ArgJsDoc.tsx:L86]` |

## `code/addons/docs/src/blocks/components/ArgsTable/ArgRow.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `ArgRow` | function | `const ArgRow: FC<ArgRowProps> = (props) =>` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/ArgRow.tsx:L107]` |

## `code/addons/docs/src/blocks/components/ArgsTable/ArgValue.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `ArgValue` | function | `const ArgValue: FC<ArgValueProps> = ({ value, initialExpandedArgs }) =>` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/ArgValue.tsx:L229]` |

## `code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `TableWrapper` | const | `const TableWrapper = styled.table<{ compact?: boolean; inAddonPanel?: boolean; inTabPanel?: boolean; isLoading?: boolean; }>(({ theme, compact, inAddonPanel, inTabPanel }) =>` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:L22]` |
| `ArgsTableError` | enum | `` export enum ArgsTableError { NO_COMPONENT = 'No component found.', ARGS_UNSUPPORTED = 'Args unsupported. See Args documentation for your framework.', NOT_A_STORY_COMPONENT = 'No docs found for this component on this page. Import the story file whose meta.component is this component, or pass `of={ComponentStories}`.', } `` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:L194]` |
| `ArgsTableOptionProps` | interface | `ArgsTableOptionProps { children?: React.ReactNode; updateArgs?: (args: Args) => void; resetArgs?: (argNames?: string[]) => void; compact?: boolean; inAddonPanel?: boolean; inTabPanel?: boolean; initialExpandedArgs?: boolean; isLoading?: boolean; sort?: SortType; storyId?: string; controlsId?: string; docsLang?: string; }` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:L211]` |
| `ArgsTableLoadingProps` | interface | `ArgsTableLoadingProps { isLoading: boolean; }` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:L235]` |
| `ArgsTableProps` | type | `ArgsTableProps = ArgsTableOptionProps & (ArgsTableDataProps \| ArgsTableErrorProps \| ArgsTableLoadingProps);` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/ArgsTable.tsx:L239]` |

## `code/addons/docs/src/blocks/components/ArgsTable/Empty.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `Empty` | function | `const Empty: FC<EmptyProps> = ({ inAddonPanel }) =>` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/Empty.tsx:L33]` |

## `code/addons/docs/src/blocks/components/ArgsTable/SectionRow.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `SectionRowProps` | interface | `SectionRowProps { children?: React.ReactNode; label: string; level: Level; initialExpanded?: boolean; colSpan: number; }` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/SectionRow.tsx:L11]` |
| `SectionRow` | function | `const SectionRow: FC<{ children?: React.ReactNode; label: string; level: Level; initialExpanded?: boolean; colSpan: number }>`, the props `SectionRowProps` declares: `level` and `colSpan` are required, although the component itself falls back to the section level, an expanded row and a span of three columns | `[AST:code/addons/docs/src/blocks/components/ArgsTable/SectionRow.tsx:L112]` |

## `code/addons/docs/src/blocks/components/ArgsTable/Skeleton.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `Skeleton` | function | `const Skeleton: FC = () =>` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/Skeleton.tsx:L69]` |

## `code/addons/docs/src/blocks/components/ArgsTable/TabbedArgsTable.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `TabbedArgsTableProps` | type | `TabbedArgsTableProps = DistributiveOmit<ArgsTableProps, 'rows'> & { tabs: Record<string, ArgsTableProps>; };` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/TabbedArgsTable.tsx:L13]` |
| `TabbedArgsTable` | function | `const TabbedArgsTable: FC<TabbedArgsTableProps> = ({ tabs, ...props }) =>` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/TabbedArgsTable.tsx:L21]` |

## `code/addons/docs/src/blocks/components/ArgsTable/types.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `JsDocParam` | interface | `JsDocParam { name: string; description?: string; }` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/types.ts:L4]` |
| `JsDocParamDeprecated` | interface | `JsDocParamDeprecated { deprecated?: string; }` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/types.ts:L9]` |
| `JsDocReturns` | interface | `JsDocReturns { description?: string; }` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/types.ts:L13]` |
| `JsDocTags` | interface | `JsDocTags { params?: JsDocParam[]; deprecated?: JsDocParamDeprecated; returns?: JsDocReturns; }` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/types.ts:L17]` |
| `PropSummaryValue` | interface | `PropSummaryValue { summary: string \| undefined; detail?: string \| undefined; required?: boolean; }` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/types.ts:L23]` |
| `PropType` | type | `PropType = PropSummaryValue;` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/types.ts:L29]` |
| `PropDefaultValue` | type | `PropDefaultValue = PropSummaryValue;` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/types.ts:L30]` |
| `TableAnnotation` | interface | `TableAnnotation { type: PropType; jsDocTags?: JsDocTags; defaultValue?: PropDefaultValue; category?: string; }` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/types.ts:L32]` |
| `ArgType` | interface | `ArgType { name?: string; description?: string; if?: Conditional; table?: { category?: string; disable?: boolean; subcategory?: string; defaultValue?: { summary?: string \| undefined; detail?: string \| undefined; }; type?: { summary?: string \| undefined; detail?: string \| undefined; }; readonly?: boolean; [key: string]: any; }; [key: string]: any; }` | `[AST:code/addons/docs/src/blocks/components/ArgsTable/types.ts:L39]` |

## `code/addons/docs/src/blocks/components/BlockBackgroundStyles.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `getBlockBackgroundStyle` | function | `const getBlockBackgroundStyle: (theme: Theme) => object = (theme: Theme) =>` | `[AST:code/addons/docs/src/blocks/components/BlockBackgroundStyles.tsx:L3]` |

## `code/addons/docs/src/blocks/components/DocsPage.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `DocsContent` | const | `const DocsContent = styled.div(({ theme }) =>` | `[AST:code/addons/docs/src/blocks/components/DocsPage.tsx:L60]` |
| `DocsWrapper` | const | `const DocsWrapper = styled.div(({ theme }) =>` | `[AST:code/addons/docs/src/blocks/components/DocsPage.tsx:L438]` |
| `DocsPageWrapper` | function | `const DocsPageWrapper: FC<DocsPageWrapperProps> = ({ children, toc, lang = 'en' }) =>` | `[AST:code/addons/docs/src/blocks/components/DocsPage.tsx:L457]` |

## `code/addons/docs/src/blocks/components/EmptyBlock.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `EmptyBlock` | function | `const EmptyBlock: FC< React.DetailedHTMLProps<React.HTMLAttributes<HTMLDivElement>, HTMLDivElement> > = (props) =>` | `[AST:code/addons/docs/src/blocks/components/EmptyBlock.tsx:L23]` |

## `code/addons/docs/src/blocks/components/IFrame.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `IFrame` | class | `export class IFrame extends Component<IFrameProps>` | `[AST:code/addons/docs/src/blocks/components/IFrame.tsx:L22]` |

## `code/addons/docs/src/blocks/components/Preview.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `PreviewProps` | type | `PreviewProps = PropsWithChildren<{ isLoading?: true; layout?: Layout; inline?: boolean; isColumn?: boolean; columns?: number; withSource?: SourceCodeProps & { isLoading?: boolean; error?: SourceError; warning?: string }; isExpanded?: boolean; withToolbar?: boolean; className?: string; additionalActions?: ActionItem[]; onReloadStory?: () => void; }>;`, where `withSource` takes the `SourceProps` interface of `components/Source.tsx`, written out here, not the `Source` block's exported `SourceProps` of `doc-blocks.md` | `[AST:code/addons/docs/src/blocks/components/Preview.tsx:L24]` `[AST:code/addons/docs/src/blocks/components/Source.tsx:L53]` |
| `PreviewSkeleton` | function | `const PreviewSkeleton = () =>` | `[AST:code/addons/docs/src/blocks/components/Preview.tsx:L307]` |

## `code/addons/docs/src/blocks/components/SnippetWarning.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `SNIPPET_WARNING_LABEL` | const | `const SNIPPET_WARNING_LABEL = 'Incomplete code snippet'` | `[AST:code/addons/docs/src/blocks/components/SnippetWarning.tsx:L9]` |
| `SnippetWarningProps` | interface | `SnippetWarningProps { warning?: string; className?: string; }` | `[AST:code/addons/docs/src/blocks/components/SnippetWarning.tsx:L20]` |
| `SnippetWarning` | function | `const SnippetWarning: FC<SnippetWarningProps> = ({ warning, className }) =>` | `[AST:code/addons/docs/src/blocks/components/SnippetWarning.tsx:L26]` |

## `code/addons/docs/src/blocks/components/Source.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `SourceError` | enum | `export enum SourceError { NO_STORY = 'There\u2019s no story here.', SOURCE_UNAVAILABLE = 'Oh no! The source is not available.', }` | `[AST:code/addons/docs/src/blocks/components/Source.tsx:L35]` |
| `StyledSyntaxHighlighter` | const | `const StyledSyntaxHighlighter: React.FunctionComponent<SyntaxHighlighterProps> = styled( SyntaxHighlighter )(({ theme }) =>` | `[AST:code/addons/docs/src/blocks/components/Source.tsx:L164]` |

## `code/addons/docs/src/blocks/components/Story.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `storyBlockIdFromId` | function | `const storyBlockIdFromId = ({ story, primary }: InlineStoryProps \| IFrameStoryProps) =>` | `[AST:code/addons/docs/src/blocks/components/Story.tsx:L35]` |
| `StorySkeleton` | function | `const StorySkeleton = () =>` | `[AST:code/addons/docs/src/blocks/components/Story.tsx:L155]` |

## `code/addons/docs/src/blocks/components/TableOfContents.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `TocParameters` | interface | `TocParameters { contentsSelector?: string; disable?: boolean; headingSelector?: string; ignoreSelector?: string; title?: ReactElement \| string \| null; unsafeTocbotOptions?: Omit<TocbotOptions, 'onClick' \| 'scrollEndCallback'>; }` | `[AST:code/addons/docs/src/blocks/components/TableOfContents.tsx:L24]` |

## `code/addons/docs/src/blocks/components/Toolbar.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `ToolbarProps` | type | `ToolbarProps = BarProps & ZoomProps & EjectProps & LoadingProps & ReloadProps;` | `[AST:code/addons/docs/src/blocks/components/Toolbar.tsx:L33]` |
| `TRAILING_INSET` | const | `const TRAILING_INSET = 10` | `[AST:code/addons/docs/src/blocks/components/Toolbar.tsx:L35]` |

## `code/addons/docs/src/blocks/components/Typeset.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `TypesetProps` | interface | `TypesetProps { fontFamily?: string; fontSizes: (string \| number)[]; fontWeight?: number; sampleText?: string; }` | `[AST:code/addons/docs/src/blocks/components/Typeset.tsx:L39]` |

## `code/addons/docs/src/blocks/controls/helpers.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `getControlId` | function | `const getControlId = (value: string, storyId?: string, controlsId?: string) =>`: Adds `control` prefix to make ID attribute more specific | `[AST:code/addons/docs/src/blocks/controls/helpers.ts:L14]` |
| `getControlSetterButtonId` | function | `const getControlSetterButtonId = (value: string, storyId?: string, controlsId?: string) =>`: Adds `set` prefix to make ID attribute more specific | `[AST:code/addons/docs/src/blocks/controls/helpers.ts:L40]` |

## `code/addons/docs/src/blocks/controls/react-editable-json-tree/JsonNodeAccordion.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `JsonNodeAccordion` | function | `export function JsonNodeAccordion({ children, name, collapsed, keyPath, deep, ...props }: AccordionProps)` | `[AST:code/addons/docs/src/blocks/controls/react-editable-json-tree/JsonNodeAccordion.tsx:L70]` |

## `code/addons/docs/src/blocks/examples/TagList.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `TagListProps` | interface | `TagListProps { label: string; tags: Set<string> \| string[]; onSelect?: (tag: string) => void; }` | `[AST:code/addons/docs/src/blocks/examples/TagList.tsx:L3]` |
| `TagList` | function | `const TagList = ({ label, tags }: TagListProps) =>`; `TagListProps` also has an optional `onSelect`, which this component does not use | `[AST:code/addons/docs/src/blocks/examples/TagList.tsx:L9]` |

## `code/core/src/highlight/constants.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `MAX_Z_INDEX` | const | `const MAX_Z_INDEX = 2147483647` | `[AST:code/core/src/highlight/constants.ts:L9]` |
| `MIN_TOUCH_AREA_SIZE` | const | `const MIN_TOUCH_AREA_SIZE = 28` | `[AST:code/core/src/highlight/constants.ts:L10]` |

## `code/core/src/highlight/types.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `HighlightParameters` | interface | `HighlightParameters { highlight?: { disable?: boolean; }; }` | `[AST:code/core/src/highlight/types.ts:L7]` |
| `Highlight` | type | `Highlight = { id: string; priority: number; selectors: string[]; styles: Record<string, string>; hoverStyles?: Record<string, string>; focusStyles?: Record<string, string>; menu?: HighlightMenuItem[][]; };` | `[AST:code/core/src/highlight/types.ts:L75]` |
| `Box` | type | `Box = { element: HTMLElement; id: Highlight['id']; selectors: Highlight['selectors']; styles: Highlight['styles']; hoverStyles?: Highlight['hoverStyles']; focusStyles?: Highlight['focusStyles']; menu?: Highlight['menu']; top: number; left: number; width: number; height: number; };` | `[AST:code/core/src/highlight/types.ts:L85]` |

## `code/core/src/manager-api/modules/shortcuts.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `isMacLike` | function | `const isMacLike = () =>` | `[AST:code/core/src/manager-api/modules/shortcuts.ts:L24]` |
| `controlOrMetaKey` | function | `const controlOrMetaKey = () =>` | `[AST:code/core/src/manager-api/modules/shortcuts.ts:L26]` |
| `keys` | function | `export function keys<O>(o: O)` | `[AST:code/core/src/manager-api/modules/shortcuts.ts:L28]` |
| `SubState` | interface | `SubState { shortcuts: API_Shortcuts; }` | `[AST:code/core/src/manager-api/modules/shortcuts.ts:L32]` |
| `SubAPI` | interface | `SubAPI { getShortcutKeys(): API_Shortcuts; getDefaultShortcuts(): API_Shortcuts \| API_AddonShortcutDefaults; getAddonsShortcuts(): API_AddonShortcuts; getAddonsShortcutLabels(): API_AddonShortcutLabels; getAddonsShortcutDefaults(): API_AddonShortcutDefaults; setShortcuts( update: API_Shortcuts \| ((shortcuts: API_Shortcuts) => API_Shortcuts) ): Promise<API_Shortcuts>; setShortcut(action: API_Action, value: API_KeyCollection): Promise<API_KeyCollection>; setAddonShortcut(addon: string, shortcut: API_AddonShortcut): Promise<API_AddonShortcut>; restoreAllDefaultShortcuts(): Promise<API_Shortcuts>; restoreDefaultShortcut(action: API_Action): Promise<API_KeyCollection>; handleKeydownEvent(event: KeyboardEventLike): API_MatchableAction \| undefined; handleShortcutFeature(feature: API_MatchableAction, event: KeyboardEventLike): void; }` | `[AST:code/core/src/manager-api/modules/shortcuts.ts:L36]` |
| `API_Shortcuts` | interface | `API_Shortcuts { fullScreen: API_KeyCollection; togglePanel: API_KeyCollection; panelPosition: API_KeyCollection; toggleNav: API_KeyCollection; toolbar: API_KeyCollection; search: API_KeyCollection; focusNav: API_KeyCollection; focusIframe: API_KeyCollection; focusPanel: API_KeyCollection; prevComponent: API_KeyCollection; nextComponent: API_KeyCollection; prevStory: API_KeyCollection; nextStory: API_KeyCollection; shortcutsPage: API_KeyCollection; aboutPage: API_KeyCollection; collapseAll: API_KeyCollection; expandAll: API_KeyCollection; remount: API_KeyCollection; openInEditor: API_KeyCollection; openInIsolation: API_KeyCollection; copyStoryLink: API_KeyCollection; goToPreviousLandmark: API_KeyCollection; goToNextLandmark: API_KeyCollection; contextMenu: API_KeyCollection; }` | `[AST:code/core/src/manager-api/modules/shortcuts.ts:L103]` |
| `API_Action` | type | `API_Action = keyof API_Shortcuts;` | `[AST:code/core/src/manager-api/modules/shortcuts.ts:L132]` |
| `API_MatchableAction` | type | `API_MatchableAction = API_Action \| (string & {});`: A built-in shortcut action, or the id of a shortcut that `setAddonShortcut` registers (`` `${addon}-${actionName}` ``) | `[AST:code/core/src/manager-api/modules/shortcuts.ts:L139]` |
| `defaultShortcuts` | const | `const defaultShortcuts: API_Shortcuts = Object.freeze({ fullScreen: ['alt', 'F'], togglePanel: ['alt', 'A'], panelPosition: ['alt', 'D'], toggleNav: ['alt', 'S'], toolbar: ['alt', 'T'], search: [controlOrMetaKey(), 'K'], focusNav: ['1'], focusIframe: ['2'], focusPanel: ['3'], prevComponent: ['alt', 'ArrowUp'], nextComponent: ['alt', 'ArrowDown'], prevStory: ['alt', 'ArrowLeft'], nextStory: ['alt', 'ArrowRight'], shortcutsPage: [controlOrMetaKey(), 'shift', ','], aboutPage: [controlOrMetaKey(), ','], collapseAll: [controlOrMetaKey(), 'shift', 'ArrowUp'], expandAll: [controlOrMetaKey(), 'shift', 'ArrowDown'], remount: ['alt', 'R'], openInEditor: ['alt', 'shift', 'E'], openInIsolation: ['alt', 'shift', 'I'], copyStoryLink: ['alt', 'shift', 'L'], goToPreviousLandmark: ['shift', 'F6'], goToNextLandmark: ['F6'], contextMenu: [controlOrMetaKey(), 'shift', 'U'], })` | `[AST:code/core/src/manager-api/modules/shortcuts.ts:L152]` |
| `init` | function | `const init: ModuleFn = ({ store, fullAPI, provider }) =>` | `[AST:code/core/src/manager-api/modules/shortcuts.ts:L199]` |

## `code/core/src/preview-api/modules/addons/hooks.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `Listener` | interface | `Listener { (...args: any[]): void; }` | `[AST:code/core/src/preview-api/modules/addons/hooks.ts:L505]` |
| `EventMap` | interface | `EventMap { [eventId: string]: Listener; }` | `[AST:code/core/src/preview-api/modules/addons/hooks.ts:L509]` |

## `code/core/src/preview-api/modules/addons/make-decorator.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `MakeDecoratorResult` | type | `MakeDecoratorResult = (...args: any) => any;` | `[AST:code/core/src/preview-api/modules/addons/make-decorator.ts:L7]` |
| `MakeDecoratorOptions` | interface | `MakeDecoratorOptions { name: string; parameterName: string; skipIfNoParametersOrOptions?: boolean; wrapper: Addon_StoryWrapper; }` | `[AST:code/core/src/preview-api/modules/addons/make-decorator.ts:L9]` |

## `code/core/src/preview-api/modules/preview-web/Preview.tsx`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `MaybePromise` | type | `MaybePromise<T> = Promise<T> \| T;` | `[AST:code/core/src/preview-api/modules/preview-web/Preview.tsx:L58]` |

## `code/core/src/preview-api/modules/preview-web/SelectionStore.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `SelectionSpecifier` | interface | `SelectionSpecifier { storySpecifier: StorySpecifier; viewMode: ViewMode; args?: Args; globals?: Args; }` | `[AST:code/core/src/preview-api/modules/preview-web/SelectionStore.ts:L5]` |
| `Selection` | interface | `Selection { storyId: StoryId; viewMode: ViewMode; }` | `[AST:code/core/src/preview-api/modules/preview-web/SelectionStore.ts:L12]` |

## `code/core/src/preview-api/modules/preview-web/UrlStore.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `pathToId` | function | `export function pathToId(path: string)` | `[AST:code/core/src/preview-api/modules/preview-web/UrlStore.ts:L19]` |
| `setPath` | function | `const setPath = (selection?: Selection) =>` | `[AST:code/core/src/preview-api/modules/preview-web/UrlStore.ts:L48]` |
| `getSelectionSpecifierFromPath` | function | `const getSelectionSpecifierFromPath: () => SelectionSpecifier \| null = () =>` | `[AST:code/core/src/preview-api/modules/preview-web/UrlStore.ts:L80]` |

## `code/core/src/preview-api/modules/preview-web/embedMode.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `shouldEmbed` | function | `const shouldEmbed = ({ search }: { search: string }) =>` | `[AST:code/core/src/preview-api/modules/preview-web/embedMode.ts:L1]` |
| `shouldAutoplay` | function | `const shouldAutoplay = ({ search }: { search: string }) =>`: Embedded review thumbnails are too narrow for manager interaction plays | `[AST:code/core/src/preview-api/modules/preview-web/embedMode.ts:L6]` |

## `code/core/src/preview-api/modules/preview-web/getEmbedResizeViewport.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `getEmbedResizeViewport` | function | `const getEmbedResizeViewport = <TRenderer extends Renderer>( storyStore: StoryStore<TRenderer> \| undefined, render: StoryRender<TRenderer> \| undefined, reference: { width: number; height: number } ): ResolvedViewportDimensions \| undefined =>` | `[AST:code/core/src/preview-api/modules/preview-web/getEmbedResizeViewport.ts:L14]` |

## `code/core/src/preview-api/modules/preview-web/index.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `WebProjectAnnotations` | re-export | `{ ProjectAnnotations as WebProjectAnnotations } from 'storybook/internal/types'` | `[AST:code/core/src/preview-api/modules/preview-web/index.ts:L3]` |
| `DocsRenderFunction` | re-export | `{ DocsRenderFunction } from './docs-context/DocsRenderFunction.ts'` | `[AST:code/core/src/preview-api/modules/preview-web/index.ts:L18]` |

## `code/core/src/preview-api/modules/preview-web/parseArgsParam.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `parseArgsParam` | function | `const parseArgsParam = (argsString: string): Args =>` | `[AST:code/core/src/preview-api/modules/preview-web/parseArgsParam.ts:L103]` |

## `code/core/src/preview-api/modules/preview-web/render/animation-utils.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `isTestEnvironment` | function | `export function isTestEnvironment()` | `[AST:code/core/src/preview-api/modules/preview-web/render/animation-utils.ts:L5]` |

## `code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `isViewportOverlayUnderlay` | function | `const isViewportOverlayUnderlay = (element: Element): boolean =>`: Full-viewport fixed underlays (e.g. Select/Popover dismiss layers) are tracked on `document.body` but should not inflate embed thumbnail dimensions | `[AST:code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:L180]` |
| `isPassThroughContainer` | function | `const isPassThroughContainer = (element: Element): boolean =>`: Layout-only wrappers that stretch to their parent without painting anything visible | `[AST:code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:L198]` |
| `ContentResizeBroadcastOptions` | type | `ContentResizeBroadcastOptions = { getViewport?: () => ResolvedViewportDimensions \| undefined; };` | `[AST:code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:L402]` |
| `ContentResizeBroadcast` | type | `ContentResizeBroadcast = { onContentFrozen?: () => void; cleanup?: () => void; };` | `[AST:code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:L407]` |
| `setupContentResizeBroadcast` | function | `const setupContentResizeBroadcast = ( options: ContentResizeBroadcastOptions = {} ): ContentResizeBroadcast =>`: When `embed=true`, measure story content and notify the parent frame via postMessage so embedded thumbnails can size themselves to the content | `[AST:code/core/src/preview-api/modules/preview-web/setupContentResizeBroadcast.ts:L418]` |

## `code/core/src/preview-api/modules/preview-web/setupStoryFreezer.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `shouldFreeze` | function | `const shouldFreeze = ({ search }: { search: string }) =>` | `[AST:code/core/src/preview-api/modules/preview-web/setupStoryFreezer.ts:L30]` |
| `StoryFreezerOptions` | type | `StoryFreezerOptions = { onFrozen?: () => void; };` | `[AST:code/core/src/preview-api/modules/preview-web/setupStoryFreezer.ts:L277]` |
| `setupStoryFreezer` | function | `const setupStoryFreezer = ( channel: Pick<Channel, 'on'>, options: StoryFreezerOptions = {} ) =>` | `[AST:code/core/src/preview-api/modules/preview-web/setupStoryFreezer.ts:L282]` |

## `code/core/src/preview-api/modules/store/ArgsStore.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `ArgsStore` | class | `export class ArgsStore` | `[AST:code/core/src/preview-api/modules/store/ArgsStore.ts:L28]` |

## `code/core/src/preview-api/modules/store/GlobalsStore.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `GlobalsStore` | class | `export class GlobalsStore` | `[AST:code/core/src/preview-api/modules/store/GlobalsStore.ts:L6]` |

## `code/core/src/preview-api/modules/store/StoryIndexStore.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `StorySpecifier` | type | `StorySpecifier = StoryId \| { name: StoryName; title: ComponentTitle } \| '*';` | `[AST:code/core/src/preview-api/modules/store/StoryIndexStore.ts:L7]` |
| `StoryIndexStore` | class | `export class StoryIndexStore` | `[AST:code/core/src/preview-api/modules/store/StoryIndexStore.ts:L19]` |

## `code/core/src/preview-api/modules/store/StoryStore.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `picky` | function | `export function picky<T extends Record<string, any>, K extends keyof T>( obj: T, keys: K[] ): Partial<Pick<T, K>>` | `[AST:code/core/src/preview-api/modules/store/StoryStore.ts:L41]` |
| `ExtractedStory` | type | `ExtractedStory<TRenderer extends Renderer = Renderer> = StoryContextForEnhancers<TRenderer> & { kind: ComponentTitle; story: StoryName; };`: The serialized story an external tool (such as the Chromatic CLI) reads via `extract()` | `[AST:code/core/src/preview-api/modules/store/StoryStore.ts:L66]` |

## `code/core/src/preview-api/modules/store/args.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `mapArgsToTypes` | function | `const mapArgsToTypes = (args: Args, argTypes: ArgTypes): Args =>` | `[AST:code/core/src/preview-api/modules/store/args.ts:L76]` |
| `validateOptions` | function | `const validateOptions = (args: Args, argTypes: ArgTypes): Args =>` | `[AST:code/core/src/preview-api/modules/store/args.ts:L116]` |
| `DEEPLY_EQUAL` | const | `const DEEPLY_EQUAL = Symbol('Deeply equal')` | `[AST:code/core/src/preview-api/modules/store/args.ts:L169]` |
| `deepDiff` | function | `const deepDiff = (value: any, update: any): any =>` | `[AST:code/core/src/preview-api/modules/store/args.ts:L170]` |
| `UNTARGETED` | const | `const UNTARGETED = 'UNTARGETED'` | `[AST:code/core/src/preview-api/modules/store/args.ts:L202]` |
| `groupArgsByTarget` | function | `export function groupArgsByTarget<TArgs extends Args = Args>({ args, argTypes, }: Pick<StoryContext<Renderer, TArgs>, 'args' \| 'argTypes'>)` | `[AST:code/core/src/preview-api/modules/store/args.ts:L203]` |
| `noTargetArgs` | function | `export function noTargetArgs<TArgs extends Args = Args>( context: Pick<StoryContext<Renderer, TArgs>, 'args' \| 'argTypes'> )` | `[AST:code/core/src/preview-api/modules/store/args.ts:L217]` |

## `code/core/src/preview-api/modules/store/csf/composeConfigs.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `getField` | function | `export function getField<TFieldType = any>( moduleExportList: ModuleExports[], field: string ): TFieldType \| TFieldType[]` | `[AST:code/core/src/preview-api/modules/store/csf/composeConfigs.ts:L9]` |
| `getArrayField` | function | `export function getArrayField<TFieldType = any>( moduleExportList: ModuleExports[], field: string ): TFieldType[]` | `[AST:code/core/src/preview-api/modules/store/csf/composeConfigs.ts:L16]` |
| `getObjectField` | function | `export function getObjectField<TFieldType = Record<string, any>>( moduleExportList: ModuleExports[], field: string ): TFieldType` | `[AST:code/core/src/preview-api/modules/store/csf/composeConfigs.ts:L26]` |
| `getSingletonField` | function | `export function getSingletonField<TFieldType = any>( moduleExportList: ModuleExports[], field: string ): TFieldType` | `[AST:code/core/src/preview-api/modules/store/csf/composeConfigs.ts:L33]` |

## `code/core/src/preview-api/modules/store/csf/composeProjectAnnotationsWithCore.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `composeProjectAnnotationsWithCore` | function | `export function composeProjectAnnotationsWithCore<TRenderer extends Renderer = Renderer>( annotations: ModuleExports[] ): NormalizedProjectAnnotations<TRenderer>` | `[AST:code/core/src/preview-api/modules/store/csf/composeProjectAnnotationsWithCore.ts:L30]` |

## `code/core/src/preview-api/modules/store/csf/hideArgTypes.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `hideArgTypes` | function | `export function hideArgTypes<TRenderer extends Renderer>( context: StoryContextWithArgTypes<TRenderer> \| StoryContext<TRenderer> ): StoryContext<TRenderer>`: Wraps a story context so that reading `argTypes` throws | `[AST:code/core/src/preview-api/modules/store/csf/hideArgTypes.ts:L12]` |

## `code/core/src/preview-api/modules/store/csf/normalizeComponentAnnotations.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `normalizeComponentAnnotations` | function | `export function normalizeComponentAnnotations<TRenderer extends Renderer>( defaultExport: ModuleExports['default'], title: string = defaultExport.title, importPath?: string ): NormalizedComponentAnnotations<TRenderer>` | `[AST:code/core/src/preview-api/modules/store/csf/normalizeComponentAnnotations.ts:L7]` |

## `code/core/src/preview-api/modules/store/csf/prepareStory.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `prepareContext` | function | `export function prepareContext< TRenderer extends Renderer, TContext extends Pick<StoryContext<TRenderer>, 'args' \| 'globals'> & { argTypes: StrictArgTypes; }, >( context: TContext ): TContext & Pick<StoryContext<TRenderer>, 'allArgs' \| 'argsByTarget' \| 'unmappedArgs'>` | `[AST:code/core/src/preview-api/modules/store/csf/prepareStory.ts:L302]` |

## `code/core/src/preview-api/modules/store/csf/processCSFFile.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `processCSFFile` | function | `export function processCSFFile<TRenderer extends Renderer>( moduleExports: ModuleExports, importPath: Path, title: ComponentTitle ): CSFFile<TRenderer>` | `[AST:code/core/src/preview-api/modules/store/csf/processCSFFile.ts:L36]` |

## `code/core/src/preview-api/modules/store/inferArgTypes.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `InferArgTypesContext` | type | `InferArgTypesContext<TRenderer extends Renderer = Renderer> = Pick< StoryContextForEnhancers<TRenderer>, 'id' \| 'argTypes' \| 'initialArgs' >;`: The fields inferArgTypes reads; the full enhancer context is structurally assignable | `[AST:code/core/src/preview-api/modules/store/inferArgTypes.ts:L15]` |

## `code/core/src/preview-api/modules/store/inferControls.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `ControlsMatchers` | type | `ControlsMatchers = { date: RegExp; color: RegExp; };` | `[AST:code/core/src/preview-api/modules/store/inferControls.ts:L15]` |
| `InferControlsContext` | type | `InferControlsContext<TRenderer extends Renderer = Renderer> = Pick< StoryContextForEnhancers<TRenderer>, 'argTypes' \| 'parameters' >;`: The fields inferControls reads; the full enhancer context is structurally assignable | `[AST:code/core/src/preview-api/modules/store/inferControls.ts:L21]` |

## `code/core/src/shared/constants/tags.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `BUILT_IN_FILTERS` | const | `const BUILT_IN_FILTERS = { _docs: (entry: API_PreparedIndexEntry, excluded?: boolean) => excluded ? entry.type !== 'docs' : entry.type === 'docs', _play: (entry: API_PreparedIndexEntry, excluded?: boolean) => excluded ? entry.type !== 'story' \|\| !entry.tags?.includes(Tag.PLAY_FN) : entry.type === 'story' && !!entry.tags?.includes(Tag.PLAY_FN), _test: (entry: API_PreparedIndexEntry, excluded?: boolean) => excluded ? entry.type !== 'story' \|\| entry.subtype !== 'test' : entry.type === 'story' && entry.subtype === 'test', }`: Built-in story filters that extend beyond simple tag inclusion/exclusion | `[AST:code/core/src/shared/constants/tags.ts:L33]` |
| `USER_TAG_FILTER` | function | `const USER_TAG_FILTER = (tag: Tag) =>`: Logic to resolve whether a tag filters a given entry, based on whether the tag is excluded or included | `[AST:code/core/src/shared/constants/tags.ts:L50]` |

## `code/core/src/shared/story-index/sortStories.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `combineStorySorts` | function | `const combineStorySorts = ( storySorts: Addon_StorySortParameterV7[] ): Addon_StorySortParameterV7 \| undefined =>` | `[AST:code/core/src/shared/story-index/sortStories.ts:L27]` |
| `sortStoriesV6` | function | `const sortStoriesV6 = <TRenderer extends Renderer>( stories: [string, PreparedStory<TRenderer>, Parameters, Parameters][], storySortParameter: Addon_StorySortParameter, fileNameOrder: Path[] ) =>` | `[AST:code/core/src/shared/story-index/sortStories.ts:L86]` |

## `code/core/src/test/expect.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `createExpect` | function | `export function createExpect()` | `[AST:code/core/src/test/expect.ts:L100]` |

## `code/core/src/theming/modules/syntax.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `chromeDark` | const | `const chromeDark = { BASE_FONT_FAMILY: 'Menlo, monospace', BASE_FONT_SIZE: '11px', BASE_LINE_HEIGHT: 1.2, BASE_BACKGROUND_COLOR: 'rgb(36, 36, 36)', BASE_COLOR: 'rgb(213, 213, 213)', OBJECT_PREVIEW_ARRAY_MAX_PROPERTIES: 10, OBJECT_PREVIEW_OBJECT_MAX_PROPERTIES: 5, OBJECT_NAME_COLOR: 'rgb(227, 110, 236)', OBJECT_VALUE_NULL_COLOR: 'rgb(127, 127, 127)', OBJECT_VALUE_UNDEFINED_COLOR: 'rgb(127, 127, 127)', OBJECT_VALUE_REGEXP_COLOR: 'rgb(233, 63, 59)', OBJECT_VALUE_STRING_COLOR: 'rgb(233, 63, 59)', OBJECT_VALUE_SYMBOL_COLOR: 'rgb(233, 63, 59)', OBJECT_VALUE_NUMBER_COLOR: 'hsl(252, 100%, 75%)', OBJECT_VALUE_BOOLEAN_COLOR: 'hsl(252, 100%, 75%)', OBJECT_VALUE_FUNCTION_PREFIX_COLOR: 'rgb(85, 106, 242)', HTML_TAG_COLOR: 'rgb(93, 176, 215)', HTML_TAGNAME_COLOR: 'rgb(93, 176, 215)', HTML_TAGNAME_TEXT_TRANSFORM: 'lowercase', HTML_ATTRIBUTE_NAME_COLOR: 'rgb(155, 187, 220)', HTML_ATTRIBUTE_VALUE_COLOR: 'rgb(242, 151, 102)', HTML_COMMENT_COLOR: 'rgb(137, 137, 137)', HTML_DOCTYPE_COLOR: 'rgb(192, 192, 192)', ARROW_COLOR: 'rgb(145, 145, 145)', ARROW_MARGIN_RIGHT: 3, ARROW_FONT_SIZE: 12, ARROW_ANIMATION_DURATION: '0', TREENODE_FONT_FAMILY: 'Menlo, monospace', TREENODE_FONT_SIZE: '11px', TREENODE_LINE_HEIGHT: 1.2, TREENODE_PADDING_LEFT: 12, TABLE_BORDER_COLOR: 'rgb(85, 85, 85)', TABLE_TH_BACKGROUND_COLOR: 'rgb(44, 44, 44)', TABLE_TH_HOVER_COLOR: 'rgb(48, 48, 48)', TABLE_SORT_ICON_COLOR: 'black', TABLE_DATA_BACKGROUND_IMAGE: 'linear-gradient(rgba(255, 255, 255, 0), rgba(255, 255, 255, 0) 50%, rgba(51, 139, 255, 0.0980392) 50%, rgba(51, 139, 255, 0.0980392))', TABLE_DATA_BACKGROUND_SIZE: '128px 32px', }` | `[AST:code/core/src/theming/modules/syntax.ts:L12]` |
| `chromeLight` | const | `const chromeLight = { BASE_FONT_FAMILY: 'Menlo, monospace', BASE_FONT_SIZE: '11px', BASE_LINE_HEIGHT: 1.2, BASE_BACKGROUND_COLOR: 'white', BASE_COLOR: 'black', OBJECT_PREVIEW_ARRAY_MAX_PROPERTIES: 10, OBJECT_PREVIEW_OBJECT_MAX_PROPERTIES: 5, OBJECT_NAME_COLOR: 'rgb(136, 19, 145)', OBJECT_VALUE_NULL_COLOR: 'rgb(128, 128, 128)', OBJECT_VALUE_UNDEFINED_COLOR: 'rgb(128, 128, 128)', OBJECT_VALUE_REGEXP_COLOR: 'rgb(196, 26, 22)', OBJECT_VALUE_STRING_COLOR: 'rgb(196, 26, 22)', OBJECT_VALUE_SYMBOL_COLOR: 'rgb(196, 26, 22)', OBJECT_VALUE_NUMBER_COLOR: 'rgb(28, 0, 207)', OBJECT_VALUE_BOOLEAN_COLOR: 'rgb(28, 0, 207)', OBJECT_VALUE_FUNCTION_PREFIX_COLOR: 'rgb(13, 34, 170)', HTML_TAG_COLOR: 'rgb(168, 148, 166)', HTML_TAGNAME_COLOR: 'rgb(136, 18, 128)', HTML_TAGNAME_TEXT_TRANSFORM: 'lowercase', HTML_ATTRIBUTE_NAME_COLOR: 'rgb(153, 69, 0)', HTML_ATTRIBUTE_VALUE_COLOR: 'rgb(26, 26, 166)', HTML_COMMENT_COLOR: 'rgb(35, 110, 37)', HTML_DOCTYPE_COLOR: 'rgb(192, 192, 192)', ARROW_COLOR: '#6e6e6e', ARROW_MARGIN_RIGHT: 3, ARROW_FONT_SIZE: 12, ARROW_ANIMATION_DURATION: '0', TREENODE_FONT_FAMILY: 'Menlo, monospace', TREENODE_FONT_SIZE: '11px', TREENODE_LINE_HEIGHT: 1.2, TREENODE_PADDING_LEFT: 12, TABLE_BORDER_COLOR: '#aaa', TABLE_TH_BACKGROUND_COLOR: '#eee', TABLE_TH_HOVER_COLOR: 'hsla(0, 0%, 90%, 1)', TABLE_SORT_ICON_COLOR: '#6e6e6e', TABLE_DATA_BACKGROUND_IMAGE: 'linear-gradient(to bottom, white, white 50%, rgb(234, 243, 255) 50%, rgb(234, 243, 255))', TABLE_DATA_BACKGROUND_SIZE: '128px 32px', }` | `[AST:code/core/src/theming/modules/syntax.ts:L59]` |

## `code/core/src/theming/utils.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `mkColor` | function | `const mkColor = (color: string) =>` | `[AST:code/core/src/theming/utils.ts:L5]` |

## `code/renderers/react/src/types.ts`

| Declaration | Kind | Signature | Source |
|---|---|---|---|
| `ShowErrorArgs` | interface | `ShowErrorArgs { title: string; description: string; }` | `[AST:code/renderers/react/src/types.ts:L14]` |
| `StoryFnReactReturnType` | type | `StoryFnReactReturnType = JSX.Element;` | `[AST:code/renderers/react/src/types.ts:L37]` |
