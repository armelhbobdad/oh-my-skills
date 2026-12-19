---
workflowType: 'test-skill'
skillName: 'oms-cocoindex'
skillDir: 'skills/oms-cocoindex/1.4.0/oms-cocoindex'
runId: '20261219T012107Z-6468cf9d'
testMode: 'naive'
forgeTier: 'Deep'
hardGate: 'passed'
testResult: 'pass'
score: '99.15%'
threshold: '80%'
thresholdSource: 'bundled default (80%)'
analysisConfidence: 'full'
docsOnly: false
toolingStatus: 'ok'
workspaceDrift: 'ok'
health_check_dispatched: true
testDate: '2026-12-19T01:21:07Z'
stepsCompleted: ['init', 'detect-mode', 'coverage-check', 'coherence-check', 'external-validators', 'hard-gate', 'score', 'report']
nextWorkflow: 'export-skill'
---

# Test Report: oms-cocoindex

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

**Skill:** oms-cocoindex
**Test Mode:** naive
**Forge Tier:** Deep

**Mode Rationale:** `metadata.json` gives `skill_type: single`, so this is an individual skill and naive mode applies: coverage of the API surface is scored, coherence is structural only, and no coherence category enters the score.

**Analysis Plan:**
- Coverage Check: the documented exports of SKILL.md (and its references when SKILL.md's `## Full` headings are absent or stubs) against the source API surface at the pinned commit `e64f3d6b` (v1.4.0); at Deep tier the recipe runner reads the source, each documented signature is judged against its declaration, and the skill's import lines and documented members are compared too (`--doc-errors`).
- Coherence Check: structural only (naive): headings, references, examples and their syntax, with no cross-reference or integration-pattern category.

## Coverage Analysis

**Tier:** Deep
**Source Access:** full
**Source Path:** /home/armel/.skf/workspace/repos/github.com/cocoindex-io/cocoindex
**Workspace Layout:** single package
**Denominator:** Specific-modules subset, denominator: in-scope reachable barrel (229 items from 52 files, after scope.include/exclude filtering)

**Files Analyzed:** 52

### Export Coverage

| Export | Type | Documented | Signature | Source Location | Status |
|--------|------|------------|-----------|-----------------|--------|
| `AnyCallable` | - | yes | - | - | WARN |
| `App` | class | yes | yes | python/cocoindex/_internal/app.py:218 | PASS |
| `AppConfig` | class | yes | yes | python/cocoindex/_internal/app.py:212 | PASS |
| `AppSpecifier` | - | yes | - | - | WARN |
| `AsyncCallable` | - | yes | - | - | WARN |
| `AsyncFunction` | - | yes | - | - | WARN |
| `AsyncTargetActionSinkFn` | - | yes | - | - | WARN |
| `AsyncTargetActionSinkWithChildrenFn` | - | yes | - | - | WARN |
| `AsyncTurbopuffer` | - | yes | yes | python/cocoindex/connectors/turbopuffer/__init__.py | PASS |
| `AzureBlobFile` | class | yes | yes | python/cocoindex/connectors/azure_blob/_source.py:177 | PASS |
| `AzureBlobFilePath` | class | yes | yes | python/cocoindex/connectors/azure_blob/_source.py:128 | PASS |
| `AzureBlobWalker` | class | yes | yes | python/cocoindex/connectors/azure_blob/_source.py:247 | PASS |
| `BatchItemFailure` | - | yes | - | - | WARN |
| `BigQueryType` | class | yes | yes | python/cocoindex/connectors/bigquery/_target.py:67 | PASS |
| `BlockEdit` | class | yes | - | python/cocoindex/connectors/google_docs/_reader.py:51 | PASS |
| `CanonicalSide` | - | yes | - | - | WARN |
| `ChildHandlerFn` | - | yes | - | - | WARN |
| `ChildSlot` | class | yes | - | python/cocoindex/_internal/target_state.py:118 | PASS |
| `ChildTargetDef` | class | yes | yes | python/cocoindex/_internal/target_state.py:141 | PASS |
| `Chunk` | - | yes | - | - | WARN |
| `CodeMatch` | - | yes | - | - | WARN |
| `CodePattern` | - | yes | yes | - | WARN |
| `CodeSource` | - | yes | yes | - | WARN |
| `CollectionSchema` | class | yes | yes | python/cocoindex/connectors/qdrant/_target.py:139 | PASS |
| `CollectionTarget` | class | yes | - | python/cocoindex/connectors/qdrant/_target.py:522 | PASS |
| `ColumnDef` | class | yes | - | python/cocoindex/connectors/bigquery/_target.py:87 | PASS |
| `ComponentContext` | class | yes | - | python/cocoindex/_internal/component_ctx.py:74 | PASS |
| `ComponentMountHandle` | class | yes | - | python/cocoindex/_internal/api.py:158 | PASS |
| `ComponentStats` | class | yes | - | python/cocoindex/_internal/update_stats.py:141 | PASS |
| `ComponentSubpath` | class | yes | yes | python/cocoindex/_internal/component_ctx.py:292 | PASS |
| `ConnectionConfig` | class | yes | yes | python/cocoindex/connectors/bigquery/_target.py:59 | PASS |
| `ConnectionFactory` | class | yes | yes | python/cocoindex/connectors/falkordb/_target.py:106 | PASS |
| `ContextKey` | class | yes | yes | python/cocoindex/_internal/context_keys.py:99 | PASS |
| `ContextProvider` | class | yes | - | python/cocoindex/_internal/context_keys.py:124 | PASS |
| `CustomLanguageConfig` | - | yes | yes | - | WARN |
| `DataDep` | class | yes | yes | python/cocoindex/_internal/data_dep.py:66 | PASS |
| `DataDepValidation` | - | yes | - | - | WARN |
| `DataDepValidator` | - | yes | - | - | WARN |
| `DeadlineContext` | - | yes | - | - | WARN |
| `DeadlineExceededError` | type | yes | - | python/cocoindex/_internal/deadline.py:15 | PASS |
| `DeletionValueFn` | type | yes | - | python/cocoindex/connectors/iggy/_target.py:225 | PASS |
| `DeserializationError` | - | yes | - | - | WARN |
| `DeserializeFn` | - | yes | - | - | WARN |
| `DirTarget` | class | yes | yes | python/cocoindex/connectors/localfs/_target.py:404 | PASS |
| `DirWalker` | class | yes | yes | python/cocoindex/connectors/localfs/_source.py:75 | PASS |
| `DiscordApp` | class | yes | yes | python/cocoindex/connectors/discord/_source.py:288 | PASS |
| `DiscordAttachment` | class | yes | - | python/cocoindex/connectors/discord/_source.py:738 | PASS |
| `DiscordChannel` | class | yes | yes | python/cocoindex/connectors/discord/_source.py:1380 | PASS |
| `DiscordChannelInfo` | class | yes | - | python/cocoindex/connectors/discord/_source.py:370 | PASS |
| `DiscordEmbed` | class | yes | - | python/cocoindex/connectors/discord/_source.py:770 | PASS |
| `DiscordMessage` | class | yes | - | python/cocoindex/connectors/discord/_source.py:796 | PASS |
| `DiscordMessageRef` | class | yes | - | python/cocoindex/connectors/discord/_source.py:786 | PASS |
| `DiscordReaction` | class | yes | - | python/cocoindex/connectors/discord/_source.py:758 | PASS |
| `DiscordThread` | class | yes | - | python/cocoindex/connectors/discord/_source.py:1108 | PASS |
| `DiscordUser` | class | yes | - | python/cocoindex/connectors/discord/_source.py:725 | PASS |
| `DisplayMode` | - | yes | - | - | WARN |
| `DistanceMetric` | type | yes | - | python/cocoindex/connectors/turbopuffer/_target.py:52 | PASS |
| `DocEdits` | class | yes | - | python/cocoindex/connectors/google_docs/_reader.py:72 | PASS |
| `Document` | class | yes | yes | python/cocoindex/connectors/valkey/_target.py:183 | PASS |
| `DorisConnectionConfig` | class | yes | yes | python/cocoindex/connectors/doris/_target.py:438 | PASS |
| `DorisConnectionError` | - | yes | yes | - | WARN |
| `DorisError` | - | yes | yes | - | WARN |
| `DorisSchemaError` | - | yes | yes | - | WARN |
| `DorisStreamLoadError` | - | yes | yes | - | WARN |
| `DorisTableTarget` | class | yes | yes | python/cocoindex/connectors/doris/_target.py:1409 | PASS |
| `DorisType` | class | yes | yes | python/cocoindex/connectors/doris/_target.py:286 | PASS |
| `DriveFile` | class | yes | yes | python/cocoindex/connectors/google_drive/_source.py:113 | PASS |
| `DriveFileInfo` | class | yes | - | python/cocoindex/connectors/google_drive/_source.py:103 | PASS |
| `DriveFilePath` | - | yes | yes | - | WARN |
| `DropHandle` | class | yes | - | python/cocoindex/_internal/app.py:159 | PASS |
| `Embedder` | - | yes | - | - | WARN |
| `EmptyContextThreadPoolExecutor` | - | yes | - | - | WARN |
| `Environment` | class | yes | yes | python/cocoindex/_internal/environment.py:210 | PASS |
| `EnvironmentBuilder` | class | yes | yes | python/cocoindex/_internal/environment.py:114 | PASS |
| `EnvironmentInfo` | - | yes | - | - | WARN |
| `ExceptionContext` | class | yes | - | python/cocoindex/_internal/component_ctx.py:62 | PASS |
| `ExceptionHandler` | type | yes | - | python/cocoindex/_internal/component_ctx.py:42 | PASS |
| `ExceptionHandlerChain` | - | yes | - | - | WARN |
| `ExistingCanonicalPolicy` | - | yes | - | - | WARN |
| `FalkorType` | class | yes | yes | python/cocoindex/connectors/falkordb/_target.py:204 | PASS |
| `FieldDef` | class | yes | yes | python/cocoindex/connectors/valkey/_target.py:83 | PASS |
| `File` | class | yes | yes | python/cocoindex/connectors/localfs/_source.py:35 | PASS |
| `FileLike` | - | yes | yes | - | WARN |
| `FileMatch` | - | yes | - | - | WARN |
| `FileMetadata` | - | yes | - | - | WARN |
| `FilePath` | class | yes | yes | python/cocoindex/connectors/localfs/_common.py:12 | PASS |
| `FilePathMatcher` | - | yes | - | - | WARN |
| `Fingerprintable` | - | yes | - | - | WARN |
| `Found` | - | yes | - | - | WARN |
| `Function` | - | yes | - | - | WARN |
| `GPU` | const | yes | yes | python/cocoindex/_internal/runner.py:527 | PASS |
| `GPURunner` | class | yes | yes | python/cocoindex/_internal/runner.py:405 | PASS |
| `GoogleDriveSource` | class | yes | yes | python/cocoindex/connectors/google_drive/_source.py:317 | PASS |
| `GoogleDriveSourceSpec` | class | yes | - | python/cocoindex/connectors/google_drive/_source.py:184 | PASS |
| `IdGenerator` | - | yes | yes | - | WARN |
| `IggyTopicTarget` | class | yes | yes | python/cocoindex/connectors/iggy/_target.py:228 | PASS |
| `IndexSchema` | class | yes | yes | python/cocoindex/connectors/valkey/_target.py:124 | PASS |
| `IndexTarget` | class | yes | - | python/cocoindex/connectors/valkey/_target.py:628 | PASS |
| `InvertedIndexDef` | class | yes | yes | python/cocoindex/connectors/doris/_target.py:747 | PASS |
| `IsDeleteFn` | type | yes | - | python/cocoindex/connectors/iggy/_source.py:45 | PASS |
| `KafkaTopicTarget` | class | yes | yes | python/cocoindex/connectors/kafka/_target.py:231 | PASS |
| `KeyFn` | type | no | - | python/cocoindex/connectors/iggy/_source.py:46 | WARN |
| `LanceType` | class | yes | yes | python/cocoindex/connectors/lancedb/_target.py:83 | PASS |
| `LazyEnvironment` | - | yes | - | - | WARN |
| `LegacyAsyncTargetActionSinkFn` | - | yes | - | - | WARN |
| `LegacyTargetActionSinkFn` | - | yes | - | - | WARN |
| `LifespanFn` | type | yes | - | python/cocoindex/_internal/environment.py:145 | PASS |
| `LiteLLMEmbedder` | - | yes | yes | - | WARN |
| `LiteLLMTranscriber` | - | yes | yes | - | WARN |
| `LiveComponent` | class | yes | - | python/cocoindex/_internal/live_component.py:203 | PASS |
| `LiveComponentOperator` | class | yes | - | python/cocoindex/_internal/live_component.py:221 | PASS |
| `LiveMap` | - | yes | - | - | WARN |
| `LiveMapFeed` | class | yes | - | python/cocoindex/_internal/live_component.py:486 | PASS |
| `LiveMapSubscriber` | class | yes | - | python/cocoindex/_internal/live_component.py:513 | PASS |
| `LiveMapView` | class | yes | - | python/cocoindex/_internal/live_component.py:502 | PASS |
| `LiveStream` | - | yes | - | - | WARN |
| `LiveStreamSubscriber` | - | yes | - | - | WARN |
| `LlmPairResolver` | - | yes | yes | - | WARN |
| `LmdbSettings` | class | yes | yes | python/cocoindex/_internal/setting.py:24 | PASS |
| `LogicDep` | class | yes | yes | python/cocoindex/_internal/logic_dep.py:29 | PASS |
| `LogicTracking` | type | yes | - | python/cocoindex/_internal/function.py:91 | PASS |
| `ManagedBy` | - | yes | - | - | WARN |
| `ManagedConnection` | class | yes | - | python/cocoindex/connectors/doris/_target.py:461 | PASS |
| `MatchAllFilePathMatcher` | - | yes | - | - | WARN |
| `MaybePendingS` | const | yes | - | python/cocoindex/_internal/pending_marker.py:115 | PASS |
| `MemoKeySpec` | - | yes | - | - | WARN |
| `MemoKeyTransform` | - | yes | - | - | WARN |
| `MemoStateOutcome` | class | yes | yes | python/cocoindex/_internal/typing.py:71 | PASS |
| `MountKind` | - | yes | - | - | WARN |
| `MultiVectorSchema` | - | yes | yes | - | WARN |
| `MultiVectorSchemaProvider` | - | yes | - | - | WARN |
| `NON_EXISTENCE` | const | yes | - | python/cocoindex/_internal/typing.py:64 | PASS |
| `NamespaceSchema` | class | yes | yes | python/cocoindex/connectors/turbopuffer/_target.py:101 | PASS |
| `NamespaceTarget` | class | yes | - | python/cocoindex/connectors/turbopuffer/_target.py:479 | PASS |
| `Neo4jType` | class | yes | yes | python/cocoindex/connectors/neo4j/_target.py:274 | PASS |
| `NodeTarget` | class | yes | - | python/cocoindex/connectors/falkordb/_target.py:1392 | PASS |
| `NonExistenceType` | class | yes | yes | python/cocoindex/_internal/typing.py:51 | PASS |
| `NotMemoKeyable` | class | yes | - | python/cocoindex/_internal/memo_fingerprint.py:336 | PASS |
| `NotSetType` | - | yes | - | - | WARN |
| `OCIFile` | class | yes | yes | python/cocoindex/connectors/oci_object_storage/_source.py:144 | PASS |
| `OCIFilePath` | class | yes | yes | python/cocoindex/connectors/oci_object_storage/_source.py:91 | PASS |
| `OCIWalker` | class | yes | yes | python/cocoindex/connectors/oci_object_storage/_source.py:258 | PASS |
| `PairDecision` | - | yes | - | - | WARN |
| `PairResolver` | - | yes | - | - | WARN |
| `PatternFilePathMatcher` | - | yes | yes | - | WARN |
| `PendingS` | class | yes | - | python/cocoindex/_internal/pending_marker.py:74 | PASS |
| `PendingTargetStateProvider` | type | yes | - | python/cocoindex/_internal/target_state.py:592 | PASS |
| `PgSourceSpec` | class | yes | - | python/cocoindex/connectors/postgres/_source.py:72 | PASS |
| `PgTableSource` | class | yes | yes | python/cocoindex/connectors/postgres/_source.py:156 | PASS |
| `PgType` | class | yes | yes | python/cocoindex/connectors/postgres/_target.py:121 | PASS |
| `PointStruct` | type | yes | yes | python/cocoindex/connectors/qdrant/_target.py:45 | PASS |
| `PreparedMemoKeySpec` | - | yes | - | - | WARN |
| `QdrantSparseVectorDef` | class | yes | - | python/cocoindex/connectors/qdrant/_target.py:74 | PASS |
| `QdrantVectorDef` | class | yes | yes | python/cocoindex/connectors/qdrant/_target.py:53 | PASS |
| `QueryParam` | - | yes | - | - | WARN |
| `ROOT_PATH` | const | yes | - | python/cocoindex/_internal/stable_path.py:59 | PASS |
| `RateLimiter` | - | yes | - | - | WARN |
| `RateLimiterSpec` | - | yes | - | - | WARN |
| `ReadyAwaitable` | - | yes | - | - | WARN |
| `RecursiveSplitter` | - | yes | yes | - | WARN |
| `RefreshedDataDep` | - | yes | - | - | WARN |
| `RelationTarget` | class | yes | - | python/cocoindex/connectors/falkordb/_target.py:1609 | PASS |
| `RelationshipTarget` | class | yes | - | python/cocoindex/connectors/falkordb/_target.py:1554 | PASS |
| `ResolutionEvent` | - | yes | - | - | WARN |
| `ResolvedEntities` | - | yes | - | - | WARN |
| `ResolvedS` | class | yes | - | python/cocoindex/_internal/pending_marker.py:89 | PASS |
| `ResolvesTo` | class | yes | - | python/cocoindex/_internal/pending_marker.py:118 | PASS |
| `RetryConfig` | class | yes | - | python/cocoindex/connectors/doris/_target.py:182 | PASS |
| `RetryOn` | - | yes | - | - | WARN |
| `RetryWithSmallerBatch` | class | yes | yes | python/cocoindex/_internal/batching.py:31 | PASS |
| `Row` | class | yes | yes | python/cocoindex/connectors/turbopuffer/_target.py:176 | PASS |
| `RowFetcher` | class | yes | yes | python/cocoindex/connectors/postgres/_source.py:80 | PASS |
| `Runner` | class | yes | - | python/cocoindex/_internal/runner.py:36 | PASS |
| `S3File` | class | yes | yes | python/cocoindex/connectors/amazon_s3/_source.py:102 | PASS |
| `S3FilePath` | class | yes | yes | python/cocoindex/connectors/amazon_s3/_source.py:66 | PASS |
| `S3Walker` | class | yes | yes | python/cocoindex/connectors/amazon_s3/_source.py:266 | PASS |
| `SentenceTransformerEmbedder` | - | yes | yes | - | WARN |
| `SeparatorSplitter` | - | yes | yes | - | WARN |
| `Settings` | class | yes | yes | python/cocoindex/_internal/setting.py:59 | PASS |
| `SignInError` | class | yes | - | python/cocoindex/connectors/google_drive/_oauth.py:88 | PASS |
| `SignInRequiredError` | class | yes | - | python/cocoindex/connectors/google_drive/_oauth.py:92 | PASS |
| `SnowflakeType` | class | yes | yes | python/cocoindex/connectors/snowflake/_target.py:68 | PASS |
| `SourceView` | - | yes | - | - | WARN |
| `SqliteType` | class | yes | yes | python/cocoindex/connectors/sqlite/_target.py:178 | PASS |
| `StableKey` | type | yes | - | python/cocoindex/_internal/stable_path.py:9 | PASS |
| `StablePath` | class | yes | - | python/cocoindex/_internal/stable_path.py:16 | PASS |
| `Stamp` | - | yes | - | - | WARN |
| `StateFnEntry` | - | yes | - | - | WARN |
| `StateHandle` | class | yes | - | python/cocoindex/_internal/api.py:806 | PASS |
| `StateMethodsResult` | - | yes | - | - | WARN |
| `StatsGroupHandle` | class | yes | - | python/cocoindex/_internal/update_stats.py:239 | PASS |
| `StoredDataDep` | - | yes | - | - | WARN |
| `SurrealType` | class | yes | yes | python/cocoindex/connectors/surrealdb/_target.py:260 | PASS |
| `Symbol` | type | yes | yes | python/cocoindex/_internal/stable_path.py:7 | PASS |
| `SyncFunction` | - | yes | - | - | WARN |
| `TableSchema` | class | yes | yes | python/cocoindex/connectors/bigquery/_target.py:108 | PASS |
| `TableTarget` | class | yes | yes | python/cocoindex/connectors/bigquery/_target.py:880 | PASS |
| `TargetActionSink` | class | yes | - | python/cocoindex/_internal/target_state.py:228 | PASS |
| `TargetActionSinkFn` | - | yes | - | - | WARN |
| `TargetActionSinkWithChildrenFn` | - | yes | - | - | WARN |
| `TargetHandler` | class | yes | - | python/cocoindex/_internal/target_state.py:526 | PASS |
| `TargetReconcileOutput` | class | yes | yes | python/cocoindex/_internal/target_state.py:508 | PASS |
| `TargetState` | class | yes | yes | python/cocoindex/_internal/target_state.py:597 | PASS |
| `TargetStateProvider` | class | yes | - | python/cocoindex/_internal/target_state.py:557 | PASS |
| `TextPosition` | - | yes | - | - | WARN |
| `TopicStream` | class | yes | yes | python/cocoindex/connectors/iggy/_source.py:231 | PASS |
| `UpdateHandle` | class | yes | - | python/cocoindex/_internal/app.py:55 | PASS |
| `UpdateSnapshot` | class | yes | - | python/cocoindex/_internal/update_stats.py:186 | PASS |
| `UpdateStats` | class | yes | - | python/cocoindex/_internal/update_stats.py:166 | PASS |
| `UpdateStatus` | class | yes | - | python/cocoindex/_internal/update_stats.py:136 | PASS |
| `UserAccount` | class | yes | yes | python/cocoindex/connectors/google_docs/_auth.py:26 | PASS |
| `UuidGenerator` | - | yes | yes | - | WARN |
| `ValueEncoder` | type | yes | - | python/cocoindex/connectors/bigquery/_target.py:52 | PASS |
| `Vec0TableDef` | class | yes | - | python/cocoindex/connectors/sqlite/_target.py:129 | PASS |
| `VectorDef` | class | yes | yes | python/cocoindex/connectors/turbopuffer/_target.py:55 | PASS |
| `VectorIndexDef` | class | yes | yes | python/cocoindex/connectors/doris/_target.py:733 | PASS |
| `VectorSchema` | - | yes | yes | - | WARN |
| `VectorSchemaProvider` | - | yes | - | - | WARN |
| `ViewSegment` | - | yes | - | - | WARN |
| `ZvecFtsType` | class | yes | yes | python/cocoindex/connectors/zvec/_target.py:248 | PASS |
| `ZvecType` | class | yes | - | python/cocoindex/connectors/zvec/_target.py:211 | PASS |
| `ZvecVectorDef` | class | yes | yes | python/cocoindex/connectors/zvec/_target.py:233 | PASS |
| `_BlobProperties` | - | yes | - | - | WARN |
| `_ContainerClient` | - | yes | - | - | WARN |
| `_EntrySpec` | - | yes | - | - | WARN |
| `_GraphHandle` | - | yes | - | - | WARN |
| `_TopicMapFeed` | - | yes | - | - | WARN |
| `_get_persisted_app_names` | - | yes | - | - | WARN |
| `_load_app` | - | yes | - | - | WARN |
| `auth_group` | - | yes | yes | - | WARN |
| `auth_sign_in_group` | - | yes | yes | - | WARN |
| `auth_sign_out_group` | - | yes | yes | - | WARN |
| `auto_refresh` | function | yes | yes | python/cocoindex/_internal/live_component.py:635 | PASS |
| `build_child_path` | - | yes | yes | - | WARN |
| `build_vector_search_query` | function | yes | yes | python/cocoindex/connectors/doris/_target.py:1476 | PASS |
| `canonical_module_name` | - | yes | yes | - | WARN |
| `check_cancellation` | function | yes | yes | python/cocoindex/_internal/deadline.py:50 | PASS |
| `check_not_in_process_live` | - | yes | yes | - | WARN |
| `cli` | - | yes | yes | - | WARN |
| `collection_target` | function | yes | yes | python/cocoindex/connectors/qdrant/_target.py:583 | PASS |
| `component_subpath` | function | yes | yes | python/cocoindex/_internal/component_ctx.py:348 | PASS |
| `configure_gpu_pool` | function | yes | yes | python/cocoindex/_internal/runner.py:373 | PASS |
| `connect` | function | yes | yes | python/cocoindex/connectors/doris/_target.py:482 | PASS |
| `connect_async` | function | yes | yes | python/cocoindex/connectors/doris/_target.py:1451 | PASS |
| `create_client` | function | yes | yes | python/cocoindex/connectors/qdrant/_target.py:355 | PASS |
| `create_client_config` | function | yes | yes | python/cocoindex/connectors/valkey/_target.py:744 | PASS |
| `create_core_component_processor` | - | yes | yes | - | WARN |
| `create_pool` | function | yes | yes | python/cocoindex/connectors/postgres/_target.py:1793 | PASS |
| `current_gpu` | function | yes | yes | python/cocoindex/_internal/runner.py:324 | PASS |
| `current_gpu_fraction` | function | yes | yes | python/cocoindex/_internal/runner.py:335 | PASS |
| `current_gpus` | function | yes | yes | python/cocoindex/_internal/runner.py:330 | PASS |
| `deadline_for_engine` | - | yes | yes | - | WARN |
| `declare_collection_target` | function | yes | yes | python/cocoindex/connectors/qdrant/_target.py:610 | PASS |
| `declare_dir_target` | function | yes | yes | python/cocoindex/connectors/localfs/_target.py:488 | PASS |
| `declare_doc` | function | yes | yes | python/cocoindex/connectors/google_docs/_target.py:457 | PASS |
| `declare_file` | function | yes | yes | python/cocoindex/connectors/localfs/_target.py:583 | PASS |
| `declare_iggy_topic_target` | function | yes | yes | python/cocoindex/connectors/iggy/_target.py:296 | PASS |
| `declare_index_target` | function | yes | yes | python/cocoindex/connectors/valkey/_target.py:694 | PASS |
| `declare_kafka_topic_target` | function | yes | yes | python/cocoindex/connectors/kafka/_target.py:295 | PASS |
| `declare_namespace_target` | function | yes | yes | python/cocoindex/connectors/turbopuffer/_target.py:543 | PASS |
| `declare_node_target` | function | yes | yes | python/cocoindex/connectors/falkordb/_target.py:1750 | PASS |
| `declare_relation_target` | function | yes | yes | python/cocoindex/connectors/falkordb/_target.py:1945 | PASS |
| `declare_relationship_target` | function | yes | yes | python/cocoindex/connectors/falkordb/_target.py:1814 | PASS |
| `declare_table_target` | function | yes | yes | python/cocoindex/connectors/bigquery/_target.py:949 | PASS |
| `declare_target_state` | function | yes | yes | python/cocoindex/_internal/target_state.py:614 | PASS |
| `declare_target_state_with_child` | function | yes | yes | python/cocoindex/_internal/target_state.py:631 | PASS |
| `declared_fingerprint` | - | yes | yes | - | WARN |
| `decode_stored_data_deps` | - | yes | yes | - | WARN |
| `default_env` | function | yes | yes | python/cocoindex/_internal/api.py:754 | PASS |
| `default_env_lazy` | - | yes | yes | - | WARN |
| `default_env_loop` | - | yes | yes | - | WARN |
| `default_env_sync` | - | yes | yes | - | WARN |
| `default_token_path` | - | yes | yes | - | WARN |
| `deserialize` | - | yes | yes | - | WARN |
| `detect_code_language` | - | yes | yes | - | WARN |
| `dir_target` | function | yes | yes | python/cocoindex/connectors/localfs/_target.py:523 | PASS |
| `display_mode` | - | yes | yes | - | WARN |
| `doc_url` | - | yes | yes | - | WARN |
| `drop` | - | yes | yes | - | WARN |
| `enable_strict_serialize` | - | yes | yes | - | WARN |
| `exception_handler` | function | yes | yes | python/cocoindex/_internal/component_ctx.py:524 | PASS |
| `execute_in_subprocess` | - | yes | yes | - | WARN |
| `exponential_backoff` | - | yes | yes | - | WARN |
| `fingerprint_call` | - | yes | yes | - | WARN |
| `fn` | - | yes | yes | python/cocoindex/_internal/function.py:2445 | PASS |
| `fn_ret_deserializer` | - | yes | yes | - | WARN |
| `generate_id` | - | yes | yes | - | WARN |
| `generate_uuid` | - | yes | yes | - | WARN |
| `get_blob` | function | yes | yes | python/cocoindex/connectors/azure_blob/_source.py:216 | PASS |
| `get_component_context` | function | yes | yes | python/cocoindex/_internal/component_ctx.py:455 | PASS |
| `get_context_from_ctx` | - | yes | yes | - | WARN |
| `get_default_db_path` | - | yes | yes | - | WARN |
| `get_deserialize_fn` | - | yes | yes | - | WARN |
| `get_event_loop_or_default` | - | yes | yes | - | WARN |
| `get_multi_vector_schema` | - | yes | yes | - | WARN |
| `get_object` | function | yes | yes | python/cocoindex/connectors/amazon_s3/_source.py:175 | PASS |
| `get_param_annotation` | - | yes | yes | - | WARN |
| `get_registered_environment_infos` | - | yes | yes | - | WARN |
| `get_vector_schema` | - | yes | yes | - | WARN |
| `google_docs_sign_in` | - | yes | yes | - | WARN |
| `google_docs_sign_out` | - | yes | yes | - | WARN |
| `google_drive_sign_in` | - | yes | yes | - | WARN |
| `google_drive_sign_out` | - | yes | yes | - | WARN |
| `has_browser` | - | yes | yes | - | WARN |
| `has_deadline` | - | yes | yes | - | WARN |
| `iggy_topic_target` | function | yes | yes | python/cocoindex/connectors/iggy/_target.py:263 | PASS |
| `in_subprocess` | - | yes | yes | - | WARN |
| `index_target` | function | yes | yes | python/cocoindex/connectors/valkey/_target.py:667 | PASS |
| `index_terms` | - | yes | yes | - | WARN |
| `init` | - | yes | yes | - | WARN |
| `is_live_component_class` | - | yes | yes | - | WARN |
| `is_non_existence` | function | yes | yes | python/cocoindex/_internal/typing.py:67 | PASS |
| `is_not_set` | - | yes | yes | - | WARN |
| `kafka_topic_target` | function | yes | yes | python/cocoindex/connectors/kafka/_target.py:268 | PASS |
| `lifespan` | function | yes | yes | python/cocoindex/_internal/environment.py:501 | PASS |
| `list_blobs` | function | yes | yes | python/cocoindex/connectors/azure_blob/_source.py:313 | PASS |
| `list_files` | function | yes | yes | python/cocoindex/connectors/google_drive/_source.py:286 | PASS |
| `list_objects` | function | yes | yes | python/cocoindex/connectors/amazon_s3/_source.py:357 | PASS |
| `logic_propagated_to_callers` | function | yes | yes | python/cocoindex/_internal/logic_propagated_to_callers.py:144 | PASS |
| `logic_tracked` | function | yes | yes | python/cocoindex/_internal/logic_propagated_to_callers.py:211 | PASS |
| `ls` | - | yes | yes | - | WARN |
| `make_deserialize_fn` | - | yes | yes | - | WARN |
| `managed_connection` | function | yes | yes | python/cocoindex/connectors/sqlite/_target.py:2113 | PASS |
| `map` | function | yes | yes | python/cocoindex/_internal/api.py:611 | PASS |
| `match_code` | - | yes | yes | - | WARN |
| `memo_fingerprint` | function | yes | yes | python/cocoindex/_internal/memo_fingerprint.py:654 | PASS |
| `mount` | function | yes | yes | python/cocoindex/_internal/api.py:359 | PASS |
| `mount_collection_target` | function | yes | yes | python/cocoindex/connectors/qdrant/_target.py:634 | PASS |
| `mount_dir_target` | function | yes | yes | python/cocoindex/connectors/localfs/_target.py:556 | PASS |
| `mount_each` | function | yes | yes | python/cocoindex/_internal/api.py:454 | PASS |
| `mount_iggy_topic_target` | function | yes | yes | python/cocoindex/connectors/iggy/_target.py:330 | PASS |
| `mount_index_target` | function | yes | yes | python/cocoindex/connectors/valkey/_target.py:718 | PASS |
| `mount_kafka_topic_target` | function | yes | yes | python/cocoindex/connectors/kafka/_target.py:319 | PASS |
| `mount_namespace_target` | function | yes | yes | python/cocoindex/connectors/turbopuffer/_target.py:564 | PASS |
| `mount_node_target` | function | yes | yes | python/cocoindex/connectors/falkordb/_target.py:1771 | PASS |
| `mount_relation_target` | function | yes | yes | python/cocoindex/connectors/falkordb/_target.py:1975 | PASS |
| `mount_relationship_target` | function | yes | yes | python/cocoindex/connectors/falkordb/_target.py:1839 | PASS |
| `mount_table_target` | function | yes | yes | python/cocoindex/connectors/bigquery/_target.py:972 | PASS |
| `mount_target` | function | yes | yes | python/cocoindex/_internal/api.py:696 | PASS |
| `namespace_target` | function | yes | yes | python/cocoindex/connectors/turbopuffer/_target.py:520 | PASS |
| `next_id` | - | yes | yes | - | WARN |
| `node_target` | function | yes | yes | python/cocoindex/connectors/falkordb/_target.py:1736 | PASS |
| `prev_type_id` | function | yes | yes | python/cocoindex/_internal/memo_fingerprint.py:144 | PASS |
| `qualified_name` | - | yes | yes | - | WARN |
| `read` | function | yes | yes | python/cocoindex/connectors/amazon_s3/_source.py:237 | PASS |
| `read_back` | - | yes | yes | - | WARN |
| `read_doc_edits` | function | yes | yes | python/cocoindex/connectors/google_docs/_reader.py:203 | PASS |
| `readable_path` | - | yes | yes | - | WARN |
| `register_memo_key_function` | function | yes | yes | python/cocoindex/_internal/memo_fingerprint.py:433 | PASS |
| `register_memo_type` | function | yes | yes | python/cocoindex/_internal/memo_fingerprint.py:356 | PASS |
| `register_not_memo_keyable` | - | yes | yes | - | WARN |
| `register_root_target_states_provider` | function | yes | yes | python/cocoindex/_internal/target_state.py:659 | PASS |
| `relation_target` | function | yes | yes | python/cocoindex/connectors/falkordb/_target.py:1919 | PASS |
| `relationship_target` | function | yes | yes | python/cocoindex/connectors/falkordb/_target.py:1788 | PASS |
| `remaining_seconds` | - | yes | yes | - | WARN |
| `render_match` | - | yes | yes | - | WARN |
| `reset_default_env_for_tests` | - | yes | yes | - | WARN |
| `resolve_awaitables_sync` | - | yes | yes | - | WARN |
| `resolve_entities` | - | yes | yes | - | WARN |
| `restore` | - | yes | yes | - | WARN |
| `retry_transient` | - | yes | yes | - | WARN |
| `runtime` | function | yes | yes | python/cocoindex/_internal/api.py:786 | PASS |
| `serialize` | - | yes | yes | - | WARN |
| `serialize_by_pickle` | function | yes | yes | python/cocoindex/_internal/serde.py:187 | PASS |
| `short` | - | yes | yes | - | WARN |
| `show` | - | yes | yes | - | WARN |
| `show_progress` | function | yes | yes | python/cocoindex/_internal/app.py:173 | PASS |
| `split_cause` | - | yes | yes | - | WARN |
| `start` | function | yes | yes | python/cocoindex/_internal/api.py:734 | PASS |
| `start_blocking` | function | yes | yes | python/cocoindex/_internal/api.py:744 | PASS |
| `start_sync` | - | yes | yes | - | WARN |
| `stats_group` | function | yes | yes | python/cocoindex/_internal/component_ctx.py:481 | PASS |
| `stop` | function | yes | yes | python/cocoindex/_internal/api.py:739 | PASS |
| `stop_blocking` | function | yes | yes | python/cocoindex/_internal/api.py:749 | PASS |
| `stop_sync` | - | yes | yes | - | WARN |
| `strip_non_existence_type` | - | yes | yes | - | WARN |
| `table_target` | function | yes | yes | python/cocoindex/connectors/bigquery/_target.py:915 | PASS |
| `tag_of` | - | yes | yes | - | WARN |
| `timeout` | function | yes | yes | python/cocoindex/_internal/deadline.py:36 | PASS |
| `to_file_path` | - | yes | yes | - | WARN |
| `topic_as_map` | function | yes | yes | python/cocoindex/connectors/iggy/_source.py:539 | PASS |
| `topic_as_stream` | function | yes | yes | python/cocoindex/connectors/iggy/_source.py:499 | PASS |
| `unpickle_safe` | function | yes | yes | python/cocoindex/_internal/serde.py:164 | PASS |
| `unregister_memo_type` | - | yes | yes | - | WARN |
| `unwrap_element_type` | - | yes | yes | - | WARN |
| `update` | - | yes | yes | - | WARN |
| `use_context` | function | yes | yes | python/cocoindex/_internal/component_ctx.py:423 | PASS |
| `use_data_dep` | function | yes | yes | python/cocoindex/_internal/data_dep.py:177 | PASS |
| `use_logic_dep` | function | yes | yes | python/cocoindex/_internal/logic_dep.py:106 | PASS |
| `use_mount` | function | yes | yes | python/cocoindex/_internal/api.py:190 | PASS |
| `use_state` | function | yes | yes | python/cocoindex/_internal/api.py:842 | PASS |
| `validate_data_deps_async` | - | yes | yes | - | WARN |
| `validate_data_deps_sync` | - | yes | yes | - | WARN |
| `validate_stored_data_deps` | - | yes | yes | - | WARN |
| `walk_dir` | function | yes | yes | python/cocoindex/connectors/localfs/_source.py:344 | PASS |
| `without_deadline` | - | yes | yes | - | WARN |
| `wrap_batch_fn_async` | - | yes | yes | - | WARN |
| `wrap_batch_fn_sync` | - | yes | yes | - | WARN |

### Coverage Summary

- **Exports Found:** 229
- **Documented:** 228 (99.56%)
- **Missing Documentation:** 1
- **Signature Mismatches:** 0
- **Stale Documentation:** 169, documented extras included
- **Scoring Warnings:**
  - Signature Accuracy leaves out each documented name the plan gave no check, since no surface record of it, or of a method's owner, names a file and no form of it is bound to a declaration (such as an extraction gap the runner did not locate): `GPUPool`, `GPUPool.acquire`, `GPUPool.acquire_full`, `GPUPool.default`, `GPUPool.release`, `GlideClient.create`
  - Type Coverage leaves out each name the stale-scope guard restored or the extraction recorded with no kind, such as an extraction gap (the provenance map, when one is given, gives it no kind Type Coverage reads at its file): `AsyncTurbopuffer`, `fn`
- **Borderline Calls:**
  - `KeyFn` (references/connectors-streams.md:194), inventory reader: `KeyFn` is defined only in prose (`KeyFn` is `Callable[[ReceiveMessage], StableKey | None]`), and a type alias carries no form, so it is a mention and gets no entry; left open by: A name the skill documents is one that a place writes a form, `methods`, `properties` or `fields` of, or writes in a heading that opens with it, an export table's first cell or a fenced declaration of it; the other reading gives: a `type` entry at that line: if the surface lists KeyFn, it counts as documented instead of as a missing export
  - `BatchItemFailure` (references/internals.md:9), inventory reader: a bullet of internals.md that opens with a code span writing the whole declaration (`class X`, `class X(Base)`, `X: TypeAlias = ...`, `X = ...`) is read as a declaration of the name, so it gives an entry with no form. This covers BatchItemFailure, ExceptionHandlerChain, MountKind, DataDepValidator, StoredDataDep, RefreshedDataDep, DataDepValidation, DeadlineContext, RetryOn, EnvironmentInfo, LazyEnvironment, AsyncCallable, AnyCallable, RateLimiterSpec, MemoKeyTransform, MemoKeySpec, PreparedMemoKeySpec, Function, StateMethodsResult, SyncFunction, AsyncFunction, StateFnEntry, EmptyContextThreadPoolExecutor, DeserializationError, DeserializeFn, LegacyTargetActionSinkFn, LegacyAsyncTargetActionSinkFn, TargetActionSinkWithChildrenFn, AsyncTargetActionSinkWithChildrenFn, Fingerprintable, NotSetType, DisplayMode and AppSpecifier; left open by: or writes in a heading that opens with it, an export table's first cell or a fenced declaration of it; the other reading gives: mentions in a bullet list, with no entry: each of these names the surface lists would be a missing export
  - `fn` (SKILL.md:143), inventory reader: the cell's words (`@coco.fn` takes `memo`, `memo_key`, `version`, `logic_tracking` and `deps`, all by keyword) describe the decorator and write no parameter list, so the entry there has no form; left open by: A place that writes a name but no form of it, and no `methods`, `properties` or `fields` its entry would carry (a mention, a bare code span, an import, a heading or prose that names or describes it), gives it no entry when another place gives the name one, unless `inventory-floor.json` gives that place; the other reading gives: a `params` list of five keyword names for fn and of five more for as_async: the same names as in references/component-api.md:238 and 245, so no gap
  - `__call__` (references/component-api.md:238), inventory reader: the fence writes `def __call__(self, ...)` and `def as_async(self, ...)` with no class line; the owner given is `fn`, the instance the section documents; left open by: A `method`'s `name` is the bare method name and its `owner` the class or object it is called on; the other reading gives: the owner `_FunctionDecorator` (the private class, as references/internals.md:76 writes it), or four forms of `fn` itself: the same parameters are compared, so no gap
  - `GPU` (SKILL.md:147), inventory reader: GPU holds an instance that can be called, so the first cell's `GPU(fraction)` is recorded as `params` of a `constant`; left open by: only a constant holding neither a component nor a function is a data constant; the other reading gives: a `usage_signature`, or no form because GPU is a data constant: `fraction` is a parameter of GPURunner.__call__ in the skill, so no gap
  - `Settings` (SKILL.md:151), inventory reader: a name with arguments and no prefix in an export table's first cell that lists several names (`Settings(db_path, db_settings, ...)`, `LmdbSettings(max_dbs, map_size)`, `configure_gpu_pool(num_gpus)`, `use_state(...)`, `stats_group(...)`, `timeout(...)`) is a signature, so its members go in `params`, as inventory-floor.json does for the cells that write one name; left open by: A function's, a method's or a class's form the skill writes as a call expression of its own name (after `await`, `new` or an assignment, through a receiver or module path such as `coco.`, or as a statement in a fenced example; in running text or a description cell, only a call that passes an argument; the other reading gives: a call in `usage_signature`, its names read as arguments at their positions: the same members in the same order, so no gap
  - `StablePath` (SKILL.md:187), inventory reader: a line of the Key Types fence that writes a name alone with a comment (StablePath, ROOT_PATH, ComponentStats, UpdateStats, UpdateSnapshot, NON_EXISTENCE, and the line PendingS, ResolvedS, MaybePendingS, ResolvesTo) is read as a fenced declaration of the name, so it gives an entry with no form; left open by: (an import, an `__all__` or other export list and a comment declare nothing); the other reading gives: an export list that declares nothing: StablePath, ROOT_PATH, PendingS, ResolvedS, MaybePendingS and ResolvesTo would have no entry and be missing exports, and the four others would take their entry from a reference file
  - `UpdateSnapshot` (SKILL.md:195), inventory reader: fields, properties and methods that only a comment writes are left out of the entries: ComponentStats, UpdateStats and UpdateSnapshot (SKILL.md:193-195, references/component-api.md:92-95), UpdateHandle, DropHandle and ComponentMountHandle (SKILL.md:196-198), MemoStateOutcome (SKILL.md:205), StatsGroupHandle (references/component-api.md:105), Environment (references/component-api.md:136), CodeSource (references/ops.md:111), ResolvedEntities (references/ops.md:285), FilePath (references/resources.md:103) and SourceView (references/resources.md:239); left open by: A comment in a fenced block is no place of its own and states no form or return type; the other reading gives: the same names listed as `fields`, `properties` or `methods`, checked as members: an Info observation at most
  - `CollectionSchema` (references/connectors-vector.md:76), inventory reader: where a fence writes `def __init__(self, ...)` with no class line, the entry's `at` is the bold label line above the fence: CollectionSchema (lines 76 and 615), TableSchema (192), NamespaceSchema (339) and IndexSchema (485); left open by: at the `class` line in a class body, else at the nearest line of that place that writes the class's name (a label line such as `**FlowLiveUpdater**`); the other reading gives: a nearer line of the fence that writes the name as a return type (`-> "CollectionSchema"`): the form would be the same but bound to no citation, so no gap of its own
  - `DiscordApp` (references/connectors-streams.md:290), inventory reader: a class body that writes only fields is not read as a form, so an example call of such a class keeps its own entry: DorisConnectionConfig, VectorIndexDef, InvertedIndexDef and the two ConnectionConfig (references/connectors-sql.md:296, 303, 479 and 596), DiscordApp, QdrantVectorDef, Row, the two VectorDef, Document, FieldDef, ZvecFtsType and ZvecVectorDef (references/connectors-vector.md:37, 308, 312, 437, 441, 442, 572 and 573), MemoStateOutcome (references/memoization.md:125) and TargetReconcileOutput (references/target-state.md:171); left open by: A call or JSX element of a name that a fenced example writes is not a place of its own when the skill also writes that name's form at a place that is no example; the other reading gives: the fields are a form, so these calls give no entry: one form less to compare for each, and a call that did not fit the constructor would not be reported
  - `GlideClient` (references/connectors-vector.md:450), inventory reader: `await GlideClient.create(config)` in running text gives a `create` method entry and a `class` entry for GlideClient, a type of the valkey-glide package that the connector re-exports; left open by: so does one the skill calls through an instance or the class it documents with that member; the other reading gives: a call of a class the skill does not document: no entry, so GlideClient would be a missing export if the surface lists the re-export
  - `GlideClientConfiguration` (references/connectors-vector.md:461), inventory reader: a name in bold code in running text with a sentence that describes it and no form is a mention: GlideClientConfiguration, LanceAsyncConnection (references/connectors-vector.md:183), AsyncTurbopuffer's label (320), CodeAst (references/internals.md:165) and DorisAuthError (references/connectors-sql.md:455) get no entry from it; left open by: a name the skill writes only as a mention, bare in running text, a bullet list or a description cell, in an import, an export list or a comment, or after a heading's first word, is not one and gets no entry, however the text presents it; the other reading gives: an entry with no form: GlideClientConfiguration, LanceAsyncConnection, CodeAst and DorisAuthError would be documented, not missing exports, if the surface lists them
  - `DorisError` (references/connectors-sql.md:453), inventory reader: `DorisError(Exception)` is recorded as the call it looks like, in `usage_signature`; left open by: in running text or a description cell, only a call that passes an argument and writes no parameter type, `?`, bare `*` or `/`; the other reading gives: a class with its base class, which is no form: the entry would have none, and nothing would be compared
  - `LlmPairResolver` (references/ops.md:323), inventory reader: the block declares the class and then uses it (`resolver = LlmPairResolver(...)`, `resolved = ...`); those assignments are example results, so the class body stays a declaration of the export and its constructor is recorded; left open by: A function or class an example defines is the reader's own code, not a form of a same-named export, only at a place `inventory-floor.json` gives no `signature` and only when its fenced block also defines names the skill does not document as exports; the other reading gives: the reader's own code: the entry would carry no `params`, so its constructor and `__call__` would not be compared
  - `TargetActionSinkFn` (references/target-state.md:64), inventory reader: a fence writes three bare `def __call__(self, ...)` lines, each under a comment with a protocol's name; each gives a `__call__` method whose owner is that protocol (TargetActionSinkFn 64, AsyncTargetActionSinkFn 67, ChildHandlerFn 70), and each protocol an entry at the same line; left open by: That line writes the entry's `name`, or, in a fenced block, the block does; the other reading gives: a comment states nothing, so the three forms have no owner and are never compared, and the protocols take their entries from references/internals.md:123, 124 and 129
  - `declare_vector_index` (SKILL.md:266), inventory reader: `target.declare_vector_index(column=..., metric="cosine")` carries no citation; its owner is given as TableTarget, and it fits the forms of postgres (references/connectors-sql.md:95) and lancedb (references/connectors-vector.md:257), so it is no mismatch though surrealdb's TableTarget (references/connectors-graph.md:461) takes `field`, not `column`; left open by: a form attributed to neither is a mismatch only when it contradicts the forms of both; the other reading gives: a split-body mismatch between SKILL.md:266 and references/connectors-graph.md:461
  - `TableSchema` (references/connectors-graph.md:66), inventory reader: same-named exports of different connector packages or modules are different exports and are never compared with each other, even where the citation stands in the text beside the fence: TableSchema, ColumnDef, TableTarget, RelationTarget, ConnectionFactory, ConnectionConfig, ManagedConnection, CollectionSchema, CollectionTarget, VectorDef, FilePath, UserAccount, TopicStream, the functions connect, connect_async, managed_connection, topic_as_map, topic_as_stream, list_objects, read, get_object and the target functions, and start and stop of cocoindex and of cocoindex._internal.environment; left open by: counts two declarations only when the two forms' own citations name two different files and the skill presents the forms as different things (another owner, module or import path); the other reading gives: forms compared as before: one split-body mismatch per pair whose parameters differ
  - `ValueEncoder` (references/connectors-graph.md:83), inventory reader: a type alias carries no form, so a fenced alias written in several places gives one entry, the first: ValueEncoder here, DeletionValueFn (references/connectors-streams.md:128), LogicTracking (SKILL.md:208) and StableKey (SKILL.md:186); left open by: of several such places of a name the skill documents and no other place gives an entry, only a heading that opens with the name, an export table's first cell or a fenced declaration of it gives one, the first of them alone; the other reading gives: one entry per place, as for a name documented in several places: no form is compared for any of them, so no gap
  - `TableTarget` (references/connectors-graph.md:159), inventory reader: the deprecated `class TableTarget(NodeTarget[...], ...)` lines of neo4j (159) and falkordb (332) write only base classes and the comment `NodeTarget's methods`, so they give no entry beside the TableTarget entries of the other connectors; left open by: A place that writes a name but no form of it, and no `methods`, `properties` or `fields` its entry would carry; the other reading gives: an entry with no form for each of the two classes: nothing would be compared, but a coverage check that tells the packages apart would find them
  - `embed` (SKILL.md:125), inventory reader: the sentence writes `await embed(text)` once for SentenceTransformerEmbedder and LiteLLMEmbedder, so each class gets a class entry and an `embed` method entry with that call; left open by: A method a place writes with a form of its own (a class body, a methods list, a row's cell, running text) gets a `method` entry there with that form; the other reading gives: one entry with no owner, never compared: no gap
  - `ChildSlot` (references/target-state.md:194), inventory reader: prose that says a class has a method documents the class: ChildSlot (`fulfill(handler)`), ComponentContext (`attach()`, references/component-api.md:464) and TargetActionSink's two deprecated methods (references/target-state.md:194) get a class entry with `methods`; left open by: (a form, `methods`, `properties` or `fields` of it, a heading that opens with it, an export table's first cell or a fenced declaration of it, or a place `inventory-floor.json` gives it); the other reading gives: mentions with no class entry: ChildSlot and ComponentContext would be missing exports
  - `topic_as_map` (references/connectors-streams.md:64), inventory reader: the deprecated calls `topic_as_map(consumer, ["events"])` and `TableTarget(provider, table_schema)` (references/connectors-sql.md:99) are recorded as forms; the values they pass are not compared with the parameter types; left open by: A form marked only deprecated, and still present in the covered version, stays a form; the other reading gives: a call whose list contradicts `topic: str`: a mismatch against references/connectors-streams.md:45
  - `VectorSchema` (references/connectors-vector.md:67), inventory reader: the second VectorSchema call on that line, nested in the MultiVectorSchema call, passes the same two arguments by name with another size, so it is the same form and gives no entry of its own; left open by: once per form at a place that writes several of its forms; the other reading gives: a second entry with the same arguments: no gap
  - `query` (references/connectors-graph.md:231), inventory reader: `await graph.query(cypher, params)` calls a handle of the falkordb client, which the skill does not document as a class, so it gives no entry; left open by: so does one the skill calls through an instance or the class it documents with that member; the other reading gives: a `query` method entry with the owner `graph`, which no source surface records: never compared, so no gap
  - `NonExistenceType` (references/memoization.md:156), inventory reader: `NON_EXISTENCE = NonExistenceType()` is the form of NonExistenceType, recorded as its usage, and gives NON_EXISTENCE, a data constant, no form; `GPU = GPURunner(fraction=1.0)` (references/component-api.md:323) adds nothing, since GPURunner has a form at line 319; left open by: A `const` holding a function, not a component, that a place writes only as the call that builds it (`const badgeVariants = cva(…)`), with no parameter list, function type or return type of its own, carries no `params`, `return_type` or `usage_signature` there: that call is the factory's form, not the const's; the other reading gives: a mention: NonExistenceType would have no entry and be a missing export
  - `pkg.mount_<kind>_target` (references/connectors.md:48), inventory reader: the three calls in the Form table (`await pkg.mount_<kind>_target(db, name, ...)` and its two siblings) are patterns with a placeholder in the name, not names of exports, so they give no entry; left open by: an export table's first cell or a fenced declaration of it; the other reading gives: three entries that name no source declaration: a stale name each
- **Nested Entry Points:** `python/cocoindex/connectors/amazon_s3/__init__.py` inside `python/cocoindex/__init__.py`: `S3File`, `S3FilePath`, `S3Walker`, `get_object`, `list_objects`, `read`; `python/cocoindex/connectors/azure_blob/__init__.py` inside `python/cocoindex/__init__.py`: `AzureBlobFile`, `AzureBlobFilePath`, `AzureBlobWalker`, `get_blob`, `list_blobs`, `read`; `python/cocoindex/connectors/bigquery/__init__.py` inside `python/cocoindex/__init__.py`: `BigQueryType`, `ColumnDef`, `ConnectionConfig`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/discord/__init__.py` inside `python/cocoindex/__init__.py`: `DiscordApp`, `DiscordAttachment`, `DiscordChannel`, `DiscordChannelInfo`, `DiscordEmbed`, `DiscordMessage`, `DiscordMessageRef`, `DiscordReaction`, `DiscordThread`, `DiscordUser`; `python/cocoindex/connectors/doris/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `DorisConnectionConfig`, `DorisTableTarget`, `DorisType`, `InvertedIndexDef`, `ManagedConnection`, `RetryConfig`, `TableSchema`, `ValueEncoder`, `VectorIndexDef`, `build_vector_search_query`, `connect`, `connect_async`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/falkordb/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ConnectionFactory`, `FalkorType`, `NodeTarget`, `RelationTarget`, `RelationshipTarget`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_node_target`, `declare_relation_target`, `declare_relationship_target`, `declare_table_target`, `mount_node_target`, `mount_relation_target`, `mount_relationship_target`, `mount_table_target`, `node_target`, `relation_target`, `relationship_target`, `table_target`; `python/cocoindex/connectors/google_docs/__init__.py` inside `python/cocoindex/__init__.py`: `BlockEdit`, `DocEdits`, `UserAccount`, `declare_doc`, `read_doc_edits`; `python/cocoindex/connectors/google_drive/__init__.py` inside `python/cocoindex/__init__.py`: `DriveFile`, `DriveFileInfo`, `GoogleDriveSource`, `GoogleDriveSourceSpec`, `SignInError`, `SignInRequiredError`, `UserAccount`, `list_files`; `python/cocoindex/connectors/iggy/__init__.py` inside `python/cocoindex/__init__.py`: `DeletionValueFn`, `IggyTopicTarget`, `IsDeleteFn`, `KeyFn`, `TopicStream`, `declare_iggy_topic_target`, `iggy_topic_target`, `mount_iggy_topic_target`, `topic_as_map`, `topic_as_stream`; `python/cocoindex/connectors/kafka/__init__.py` inside `python/cocoindex/__init__.py`: `DeletionValueFn`, `IsDeleteFn`, `KafkaTopicTarget`, `TopicStream`, `declare_kafka_topic_target`, `kafka_topic_target`, `mount_kafka_topic_target`, `topic_as_map`, `topic_as_stream`; `python/cocoindex/connectors/lancedb/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `LanceAsyncConnection`, `LanceType`, `TableSchema`, `TableTarget`, `ValueEncoder`, `connect`, `connect_async`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/localfs/__init__.py` inside `python/cocoindex/__init__.py`: `DirTarget`, `DirWalker`, `File`, `FilePath`, `declare_dir_target`, `declare_file`, `dir_target`, `mount_dir_target`, `walk_dir`; `python/cocoindex/connectors/neo4j/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ConnectionFactory`, `Neo4jType`, `NodeTarget`, `RelationTarget`, `RelationshipTarget`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_node_target`, `declare_relation_target`, `declare_relationship_target`, `declare_table_target`, `mount_node_target`, `mount_relation_target`, `mount_relationship_target`, `mount_table_target`, `node_target`, `relation_target`, `relationship_target`, `table_target`; `python/cocoindex/connectors/oci_object_storage/__init__.py` inside `python/cocoindex/__init__.py`: `OCIFile`, `OCIFilePath`, `OCIWalker`, `get_object`, `list_objects`, `read`; `python/cocoindex/connectors/postgres/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `PgSourceSpec`, `PgTableSource`, `PgType`, `RowFetcher`, `TableSchema`, `TableTarget`, `ValueEncoder`, `create_pool`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/qdrant/__init__.py` inside `python/cocoindex/__init__.py`: `CollectionSchema`, `CollectionTarget`, `PointStruct`, `QdrantSparseVectorDef`, `QdrantVectorDef`, `collection_target`, `create_client`, `declare_collection_target`, `mount_collection_target`; `python/cocoindex/connectors/snowflake/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ConnectionConfig`, `SnowflakeType`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/sqlite/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ManagedConnection`, `SqliteType`, `TableSchema`, `TableTarget`, `ValueEncoder`, `Vec0TableDef`, `connect`, `declare_table_target`, `managed_connection`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/surrealdb/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ConnectionFactory`, `RelationTarget`, `SurrealType`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_relation_target`, `declare_table_target`, `mount_relation_target`, `mount_table_target`, `relation_target`, `table_target`; `python/cocoindex/connectors/turbopuffer/__init__.py` inside `python/cocoindex/__init__.py`: `AsyncTurbopuffer`, `DistanceMetric`, `NamespaceSchema`, `NamespaceTarget`, `Row`, `VectorDef`, `declare_namespace_target`, `mount_namespace_target`, `namespace_target`; `python/cocoindex/connectors/valkey/__init__.py` inside `python/cocoindex/__init__.py`: `Document`, `FieldDef`, `GlideClient`, `GlideClientConfiguration`, `IndexSchema`, `IndexTarget`, `VectorDef`, `create_client_config`, `declare_index_target`, `index_target`, `mount_index_target`; `python/cocoindex/connectors/zvec/__init__.py` inside `python/cocoindex/__init__.py`: `CollectionSchema`, `CollectionTarget`, `ManagedConnection`, `ValueEncoder`, `ZvecFtsType`, `ZvecType`, `ZvecVectorDef`, `collection_target`, `connect`, `declare_collection_target`, `managed_connection`, `mount_collection_target`
- **Extraction Gaps:** `AlreadyDeclaredError` (not located), `AsyncTurbopuffer` (python/cocoindex/connectors/turbopuffer/__init__.py), `DeadlineExceededError` (python/cocoindex/_internal/deadline.py:15), `DeletionValueFn` (python/cocoindex/connectors/iggy/_target.py:225), `DistanceMetric` (python/cocoindex/connectors/turbopuffer/_target.py:52), `ExceptionHandler` (python/cocoindex/_internal/component_ctx.py:42), `GPU` (python/cocoindex/_internal/runner.py:527), `GPUPool` (not located), `GlideClient` (not located), `GlideClientConfiguration` (not located), `IsDeleteFn` (python/cocoindex/connectors/iggy/_source.py:45), `KeyFn` (python/cocoindex/connectors/iggy/_source.py:46), `LanceAsyncConnection` (not located), `LifespanFn` (python/cocoindex/_internal/environment.py:145), `LogicTracking` (python/cocoindex/_internal/function.py:91), `MaybePendingS` (python/cocoindex/_internal/pending_marker.py:115), `NON_EXISTENCE` (python/cocoindex/_internal/typing.py:64), `PendingTargetStateProvider` (python/cocoindex/_internal/target_state.py:592), `PointStruct` (python/cocoindex/connectors/qdrant/_target.py:45), `ROOT_PATH` (python/cocoindex/_internal/stable_path.py:59), `StableKey` (python/cocoindex/_internal/stable_path.py:9), `Symbol` (python/cocoindex/_internal/stable_path.py:7), `ValueEncoder` (python/cocoindex/connectors/bigquery/_target.py:52), `fn` (python/cocoindex/_internal/function.py:2445)

### Category Scores

| Category | Score |
|----------|-------|
| Export Coverage | 99.56% |
| Signature Accuracy | 100% |
| Type Coverage | 99.25% |

- Forms left unbound for want of a place: 0. The inventory validator dropped one other `at`: `Settings` at references/settings-cli.md:35, a line that does not write the name; that entry gives no compared form.
- Split-body cross-check: 0 mismatches over 247 names that two or more of the skill's files write.
- Stale names: 169 documented names are outside the counted surface, and the helper found none fabricated. The ledger records 168 as documented extras (Info) and one, `_TopicMapFeed`, as a Medium `stale-documentation` gap: the source declares it in two files (`connectors/kafka/_source.py:444` and `connectors/iggy/_source.py:473`), and the skill's forms cite both, so no single declaration is picked.
- Numerator ground truth: skipped, since `stats.exports_documented` (543) and `stats.effective_denominator` (not set) give no inflation signature.
- Metadata count cross-check: `stats.exports_public_api` is 234 and `exports[]` holds 412 names, 43% drift (a Medium gap); barrel 412 against documented 543 is an Info observation.
- Provenance line check: source lines not checked for 12 of 543 entries: no definition-line rule for their file or export type
- Command surface (information only): 8 of the 12 commands the source declares are documented (66.67%). Not named by a documented command: `auth sign-in google-docs`, `auth sign-in google-drive`, `auth sign-out google-docs`, `auth sign-out google-drive`.

## Coherence Analysis

**Mode:** Naive (structural validation only)
**Coherence category:** Not scored (weight redistributed)

### Structural Findings

| # | Type | Severity | Detail | Line |
|---|------|----------|--------|------|

**Structural Issues:** 0

**Open reading (coherence-naive.md §2.5, async/sync consistency):** `scripts/locate-export-segments.py` counts 1 directly awaited call for the function `connect` and 3 for the function `update`, and none of them is a call to the export. `connect` (sqlite, doris, lancedb and zvec, references/connectors-sql.md:183 and 311, references/connectors-vector.md:187 and 598) is documented as sync, and the counted call is `await client.connect()` (references/connectors-streams.md:155), where `client` is an `IggyClient` of the `apache_iggy` package. The function `update` is the click callback `cocoindex.cli.update` (references/internals.md:152, return type `None`), and the counted calls are `await app.update()` (references/component-api.md:210 and 549), which is `App.update`, and `await operator.update(...)` (references/live-components.md:164), which is `LiveComponentOperator.update`; the skill documents both methods as async. Left open by two sentences that settle it differently: §2.5 says "**sync** and `directlyAwaitedCount` is above 0 → **High severity** finding", with no exception for a function, while it defines the calls as "each call to it in fenced code", and the Gap Severity table's row asks for "a documented async or sync behaviour its example contradicts". The reading taken: a call on another object is no call to the export, so there is no finding. The other reading gives two High `structural` gaps, `connect` and `update`, and each would block the hard gate.

### Reference Consistency (split-body)

| # | Reference File | Export | Issue | Other Side | Reference Line | Contradicted Side |
|---|---------------|--------|-------|------------|---------------|-------------------|

**Exports Cross-Checked:** 247
**Mismatches Found:** 0

## External Validation

### SKF Skill Check
- **Validated:** yes
- **Quality Score:** 95/100
- **Errors:** 0
- **Warnings:** 1
- **Diagnostics:** links.local_markdown_resolves (warn) at SKILL.md:150: broken local link: key, *, detect_change=False

### Tessl Review
- **Result:** off: set tessl_review_workspace in preferences.yaml to enable

### Combined External Score
- **External Validation Score:** 95.0%
- **Tools used:** SKF Skill Check

## Completeness Score

### Score Breakdown

| Category | Score | Weight | Weighted |
|----------|-------|--------|----------|
| Export Coverage | 99.56% | 45% | 44.8% |
| Signature Accuracy | 100% | 25% | 25% |
| Type Coverage | 99.25% | 20% | 19.85% |
| Coherence | N/A | 0% | 0% |
| External Validation | 95% | 10% | 9.5% |
| **Total** | | **100%** | **99.15%** |

### Result

**Score:** 99.15%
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

### Command Surface

**Verdict Surface:** export (the default)

| Surface | Coverage | Score | Result |
|---------|----------|-------|--------|
| Export (verdict) | 99.56% | 99.15% | PASS |
| Command (shadow) | 66.67% (8 of 12 commands) | 84.35% | PASS |

**Shadow:** information only: the verdict, the score and the gap report are the export surface's. `--surface=command`, or `scope.coverage_surface: command` in the skill's brief, makes the command surface decide.

## Gap Report

**Total Gaps:** 174
**Blocking (Critical + High):** 0
**Non-blocking (Medium + Low + Info):** 174

### Remediation Summary

| Severity | Count | Estimated Effort |
|----------|-------|------------------|
| Critical | 0 | None |
| High | 0 | None |
| Medium | 3 | missing-type (1): document each type, with its fields or members, from the source; stale-documentation (1): check each name against the source and the brief's scope, then update or remove its documentation or fix the scope (Update Skill does not repair it); metadata-drift (1): re-run Create Skill or edit the brief's scope, as each remediation says (counts that differ only by `Type::method` entries need no fix, and a hand edit of the counts does not hold) |
| Low | 1 | external-validator (1): apply each SKF Skill Check diagnostic or Tessl Review suggestion to SKILL.md as its remediation says, or make SKF Skill Check run again when it did not run |
| Info | 170 | observation (168): apply each only when you agree, as its remediation says, since it is advisory (a documented extra needs no change); multi-denominator (1): none, since the barrel and the documented surface measure different sets by design; provenance-unverified (1): check by hand which line defines each export, then correct its provenance entry as its remediation says |
| **Total** | **174** | |

### GAP-001: Missing type: KeyFn

**Severity:** Medium
**Category:** Coverage (missing-type)
**Source:** python/cocoindex/connectors/iggy/_source.py:46
**Export:** KeyFn

**Issue:** the type `KeyFn` is on the source API surface, and the skill does not document it

**Remediation:** Document the type `KeyFn` in SKILL.md: read its definition at `python/cocoindex/connectors/iggy/_source.py:46` and list its fields or members.

### GAP-089: Stale documentation: _TopicMapFeed

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/connectors-streams.md:53
**Export:** _TopicMapFeed

**Issue:** `references/connectors-streams.md:53` documents `_TopicMapFeed`, which the enumerated source API surface lacks

**Remediation:** Check `_TopicMapFeed` against the source and update or remove its documentation at references/connectors-streams.md:53: the enumerated source surface does not export it.

### GAP-171: metadata drift: barrel export counts diverge

**Severity:** Medium
**Category:** Coverage (metadata-drift)
**Source:** skills/oms-cocoindex/1.4.0/oms-cocoindex/metadata.json

**Issue:** stats.exports_public_api=234, exports[].length=412 → 43% drift

**Remediation:** Re-run Create Skill, which rebuilds `exports[]` and `stats.exports_public_api` in `skills/oms-cocoindex/1.4.0/oms-cocoindex/metadata.json` from the source. Update Skill does not repair this drift: each time it writes the skill it recounts `stats.exports_public_api` from the source and keeps `exports[]`, adding or dropping only the names its provenance map changes, so a metadata patch does not hold.

### GAP-174: SKF Skill Check: links.local_markdown_resolves

**Severity:** Low
**Category:** External (external-validator)
**Source:** SKILL.md:150

**Issue:** broken local link: key, *, detect_change=False

**Remediation:** Create the file at key, *, detect_change=False or fix the link path.

### GAP-002: Documented extra: AnyCallable

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:89
**Export:** AnyCallable

**Issue:** `references/live-components.md:35` documents `AnyCallable`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `AnyCallable` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:89` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-003: Documented extra: AppSpecifier

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:166
**Export:** AppSpecifier

**Issue:** `references/internals.md:147` documents `AppSpecifier`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `AppSpecifier` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:166` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-004: Documented extra: AsyncCallable

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:88
**Export:** AsyncCallable

**Issue:** `references/internals.md:66` documents `AsyncCallable`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `AsyncCallable` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:88` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-005: Documented extra: AsyncFunction

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:1391
**Export:** AsyncFunction

**Issue:** `references/component-api.md:251` documents `AsyncFunction`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `AsyncFunction` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:1391` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-006: Documented extra: AsyncTargetActionSinkFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/target_state.py:164
**Export:** AsyncTargetActionSinkFn

**Issue:** `references/target-state.md:72` documents `AsyncTargetActionSinkFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `AsyncTargetActionSinkFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/target_state.py:164` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-007: Documented extra: AsyncTargetActionSinkWithChildrenFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/target_state.py:203
**Export:** AsyncTargetActionSinkWithChildrenFn

**Issue:** `references/target-state.md:194` documents `AsyncTargetActionSinkWithChildrenFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `AsyncTargetActionSinkWithChildrenFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/target_state.py:203` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-008: Documented extra: BatchItemFailure

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/batching.py:69
**Export:** BatchItemFailure

**Issue:** `references/internals.md:9` documents `BatchItemFailure`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `BatchItemFailure` is a documented extra, a name the source still declares at `python/cocoindex/_internal/batching.py:69` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-009: Documented extra: CanonicalSide

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:35
**Export:** CanonicalSide

**Issue:** `references/ops.md:308` documents `CanonicalSide`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CanonicalSide` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:35` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-010: Documented extra: ChildHandlerFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/target_state.py:213
**Export:** ChildHandlerFn

**Issue:** `references/target-state.md:72` documents `ChildHandlerFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ChildHandlerFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/target_state.py:213` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-011: Documented extra: Chunk

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/chunk.py:26
**Export:** Chunk

**Issue:** `references/resources.md:23` documents `Chunk`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Chunk` is a documented extra, a name the source still declares at `python/cocoindex/resources/chunk.py:26` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-012: Documented extra: CodeMatch

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:95
**Export:** CodeMatch

**Issue:** `references/ops.md:106` documents `CodeMatch`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CodeMatch` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:95` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-013: Documented extra: CodePattern

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:115
**Export:** CodePattern

**Issue:** `references/ops.md:106` documents `CodePattern`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CodePattern` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:115` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-014: Documented extra: CodeSource

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:30
**Export:** CodeSource

**Issue:** `references/internals.md:165` documents `CodeSource`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CodeSource` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:30` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-015: Documented extra: CustomLanguageConfig

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/text.py:88
**Export:** CustomLanguageConfig

**Issue:** `references/ops.md:90` documents `CustomLanguageConfig`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CustomLanguageConfig` is a documented extra, a name the source still declares at `python/cocoindex/ops/text.py:88` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-016: Documented extra: DataDepValidation

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:259
**Export:** DataDepValidation

**Issue:** `references/internals.md:31` documents `DataDepValidation`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DataDepValidation` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:259` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-017: Documented extra: DataDepValidator

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:42
**Export:** DataDepValidator

**Issue:** `references/memoization.md:118` documents `DataDepValidator`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DataDepValidator` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:42` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-018: Documented extra: DeadlineContext

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:17
**Export:** DeadlineContext

**Issue:** `references/internals.md:39` documents `DeadlineContext`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DeadlineContext` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:17` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-019: Documented extra: DeserializationError

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:382
**Export:** DeserializationError

**Issue:** `references/internals.md:106` documents `DeserializationError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DeserializationError` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:382` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-020: Documented extra: DeserializeFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:386
**Export:** DeserializeFn

**Issue:** `references/internals.md:79` documents `DeserializeFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DeserializeFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:386` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-021: Documented extra: DisplayMode

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/update_stats.py:34
**Export:** DisplayMode

**Issue:** `references/internals.md:139` documents `DisplayMode`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DisplayMode` is a documented extra, a name the source still declares at `python/cocoindex/_internal/update_stats.py:34` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-022: Documented extra: DorisConnectionError

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/doris/_target.py:140
**Export:** DorisConnectionError

**Issue:** `references/connectors-sql.md:454` documents `DorisConnectionError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DorisConnectionError` is a documented extra, a name the source still declares at `python/cocoindex/connectors/doris/_target.py:140` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-023: Documented extra: DorisError

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/doris/_target.py:136
**Export:** DorisError

**Issue:** `references/connectors-sql.md:453` documents `DorisError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DorisError` is a documented extra, a name the source still declares at `python/cocoindex/connectors/doris/_target.py:136` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-024: Documented extra: DorisSchemaError

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/doris/_target.py:170
**Export:** DorisSchemaError

**Issue:** `references/connectors-sql.md:457` documents `DorisSchemaError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DorisSchemaError` is a documented extra, a name the source still declares at `python/cocoindex/connectors/doris/_target.py:170` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-025: Documented extra: DorisStreamLoadError

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/doris/_target.py:154
**Export:** DorisStreamLoadError

**Issue:** `references/connectors-sql.md:456` documents `DorisStreamLoadError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DorisStreamLoadError` is a documented extra, a name the source still declares at `python/cocoindex/connectors/doris/_target.py:154` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-026: Documented extra: DriveFilePath

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_drive/_source.py:37
**Export:** DriveFilePath

**Issue:** `references/connectors-files.md:647` documents `DriveFilePath`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DriveFilePath` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_drive/_source.py:37` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-027: Documented extra: Embedder

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/embedder.py:15
**Export:** Embedder

**Issue:** `references/resources.md:184` documents `Embedder`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Embedder` is a documented extra, a name the source still declares at `python/cocoindex/resources/embedder.py:15` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-028: Documented extra: EmptyContextThreadPoolExecutor

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/runner.py:385
**Export:** EmptyContextThreadPoolExecutor

**Issue:** `references/internals.md:101` documents `EmptyContextThreadPoolExecutor`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `EmptyContextThreadPoolExecutor` is a documented extra, a name the source still declares at `python/cocoindex/_internal/runner.py:385` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-029: Documented extra: EnvironmentInfo

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:159
**Export:** EnvironmentInfo

**Issue:** `references/component-api.md:140` documents `EnvironmentInfo`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `EnvironmentInfo` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:159` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-030: Documented extra: ExceptionHandlerChain

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/component_ctx.py:48
**Export:** ExceptionHandlerChain

**Issue:** `references/internals.md:16` documents `ExceptionHandlerChain`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ExceptionHandlerChain` is a documented extra, a name the source still declares at `python/cocoindex/_internal/component_ctx.py:48` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-031: Documented extra: ExistingCanonicalPolicy

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:57
**Export:** ExistingCanonicalPolicy

**Issue:** `references/ops.md:308` documents `ExistingCanonicalPolicy`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ExistingCanonicalPolicy` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:57` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-032: Documented extra: FileLike

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:56
**Export:** FileLike

**Issue:** `references/resources.md:41` documents `FileLike`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `FileLike` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:56` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-033: Documented extra: FileMatch

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:179
**Export:** FileMatch

**Issue:** `references/ops.md:106` documents `FileMatch`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `FileMatch` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:179` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-034: Documented extra: FileMetadata

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:39
**Export:** FileMetadata

**Issue:** `references/resources.md:31` documents `FileMetadata`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `FileMetadata` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:39` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-035: Documented extra: FilePathMatcher

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:207
**Export:** FilePathMatcher

**Issue:** `references/resources.md:67` documents `FilePathMatcher`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `FilePathMatcher` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:207` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-036: Documented extra: Fingerprintable

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/typing.py:16
**Export:** Fingerprintable

**Issue:** `references/internals.md:133` documents `Fingerprintable`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Fingerprintable` is a documented extra, a name the source still declares at `python/cocoindex/_internal/typing.py:16` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-037: Documented extra: Found

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_target.py:235
**Export:** Found

**Issue:** `references/connectors-files.md:775` documents `Found`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Found` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:235` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-038: Documented extra: Function

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:166
**Export:** Function

**Issue:** `references/internals.md:72` documents `Function`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Function` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:166` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-039: Documented extra: IdGenerator

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/id.py:89
**Export:** IdGenerator

**Issue:** `references/resources.md:114` documents `IdGenerator`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `IdGenerator` is a documented extra, a name the source still declares at `python/cocoindex/resources/id.py:89` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-040: Documented extra: LazyEnvironment

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:325
**Export:** LazyEnvironment

**Issue:** `references/component-api.md:22` documents `LazyEnvironment`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LazyEnvironment` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:325` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-041: Documented extra: LegacyAsyncTargetActionSinkFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/target_state.py:185
**Export:** LegacyAsyncTargetActionSinkFn

**Issue:** `references/target-state.md:193` documents `LegacyAsyncTargetActionSinkFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LegacyAsyncTargetActionSinkFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/target_state.py:185` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-042: Documented extra: LegacyTargetActionSinkFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/target_state.py:172
**Export:** LegacyTargetActionSinkFn

**Issue:** `references/internals.md:126` documents `LegacyTargetActionSinkFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LegacyTargetActionSinkFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/target_state.py:172` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-043: Documented extra: LiteLLMEmbedder

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/litellm.py:344
**Export:** LiteLLMEmbedder

**Issue:** `references/ops.md:204` documents `LiteLLMEmbedder`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiteLLMEmbedder` is a documented extra, a name the source still declares at `python/cocoindex/ops/litellm.py:344` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-044: Documented extra: LiteLLMTranscriber

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/litellm.py:612
**Export:** LiteLLMTranscriber

**Issue:** `references/ops.md:236` documents `LiteLLMTranscriber`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiteLLMTranscriber` is a documented extra, a name the source still declares at `python/cocoindex/ops/litellm.py:612` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-045: Documented extra: LiveMap

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/live_map.py:231
**Export:** LiveMap

**Issue:** `SKILL.md:174` documents `LiveMap`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiveMap` is a documented extra, a name the source still declares at `python/cocoindex/resources/live_map.py:231` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-046: Documented extra: LiveStream

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/live_component.py:164
**Export:** LiveStream

**Issue:** `references/live-components.md:107` documents `LiveStream`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiveStream` is a documented extra, a name the source still declares at `python/cocoindex/_internal/live_component.py:164` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-047: Documented extra: LiveStreamSubscriber

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/live_component.py:180
**Export:** LiveStreamSubscriber

**Issue:** `references/connectors-streams.md:80` documents `LiveStreamSubscriber`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiveStreamSubscriber` is a documented extra, a name the source still declares at `python/cocoindex/_internal/live_component.py:180` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-048: Documented extra: LlmPairResolver

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/llm_resolver.py:56
**Export:** LlmPairResolver

**Issue:** `references/ops.md:315` documents `LlmPairResolver`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LlmPairResolver` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/llm_resolver.py:56` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-049: Documented extra: ManagedBy

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectorkits/target.py:10
**Export:** ManagedBy

**Issue:** `references/connectors-graph.md:104` documents `ManagedBy`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ManagedBy` is a documented extra, a name the source still declares at `python/cocoindex/connectorkits/target.py:10` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-050: Documented extra: MatchAllFilePathMatcher

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:217
**Export:** MatchAllFilePathMatcher

**Issue:** `references/resources.md:29` documents `MatchAllFilePathMatcher`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MatchAllFilePathMatcher` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:217` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-051: Documented extra: MemoKeySpec

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:99
**Export:** MemoKeySpec

**Issue:** `references/component-api.md:253` documents `MemoKeySpec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MemoKeySpec` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:99` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-052: Documented extra: MemoKeyTransform

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:98
**Export:** MemoKeyTransform

**Issue:** `references/internals.md:69` documents `MemoKeyTransform`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MemoKeyTransform` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:98` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-053: Documented extra: MountKind

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/component_ctx.py:56
**Export:** MountKind

**Issue:** `references/component-api.md:494` documents `MountKind`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MountKind` is a documented extra, a name the source still declares at `python/cocoindex/_internal/component_ctx.py:56` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-054: Documented extra: MultiVectorSchema

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:49
**Export:** MultiVectorSchema

**Issue:** `references/connectors-vector.md:67` documents `MultiVectorSchema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MultiVectorSchema` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:49` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-055: Documented extra: MultiVectorSchemaProvider

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:43
**Export:** MultiVectorSchemaProvider

**Issue:** `references/connectors-vector.md:67` documents `MultiVectorSchemaProvider`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MultiVectorSchemaProvider` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:43` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-056: Documented extra: NotSetType

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/typing.py:31
**Export:** NotSetType

**Issue:** `references/internals.md:134` documents `NotSetType`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `NotSetType` is a documented extra, a name the source still declares at `python/cocoindex/_internal/typing.py:31` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-057: Documented extra: PairDecision

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:46
**Export:** PairDecision

**Issue:** `references/ops.md:308` documents `PairDecision`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PairDecision` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:46` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-058: Documented extra: PairResolver

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:101
**Export:** PairResolver

**Issue:** `references/ops.md:308` documents `PairResolver`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PairResolver` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:101` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-059: Documented extra: PatternFilePathMatcher

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:229
**Export:** PatternFilePathMatcher

**Issue:** `references/connectors-files.md:87` documents `PatternFilePathMatcher`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PatternFilePathMatcher` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:229` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-060: Documented extra: PreparedMemoKeySpec

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:113
**Export:** PreparedMemoKeySpec

**Issue:** `references/internals.md:71` documents `PreparedMemoKeySpec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PreparedMemoKeySpec` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:113` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-061: Documented extra: QueryParam

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/bigquery/_target.py:96
**Export:** QueryParam

**Issue:** `references/connectors-sql.md:571` documents `QueryParam`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `QueryParam` is a documented extra, a name the source still declares at `python/cocoindex/connectors/bigquery/_target.py:96` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-062: Documented extra: RateLimiter

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/rate_limit.py:11
**Export:** RateLimiter

**Issue:** `SKILL.md:174` documents `RateLimiter`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RateLimiter` is a documented extra, a name the source still declares at `python/cocoindex/resources/rate_limit.py:11` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-063: Documented extra: RateLimiterSpec

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:95
**Export:** RateLimiterSpec

**Issue:** `references/component-api.md:253` documents `RateLimiterSpec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RateLimiterSpec` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:95` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-064: Documented extra: ReadyAwaitable

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/live_component.py:138
**Export:** ReadyAwaitable

**Issue:** `references/connectors-streams.md:80` documents `ReadyAwaitable`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ReadyAwaitable` is a documented extra, a name the source still declares at `python/cocoindex/_internal/live_component.py:138` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-065: Documented extra: RecursiveSplitter

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/text.py:121
**Export:** RecursiveSplitter

**Issue:** `references/ops.md:60` documents `RecursiveSplitter`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RecursiveSplitter` is a documented extra, a name the source still declares at `python/cocoindex/ops/text.py:121` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-066: Documented extra: RefreshedDataDep

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:245
**Export:** RefreshedDataDep

**Issue:** `references/internals.md:30` documents `RefreshedDataDep`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RefreshedDataDep` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:245` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-067: Documented extra: ResolutionEvent

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:70
**Export:** ResolutionEvent

**Issue:** `references/ops.md:308` documents `ResolutionEvent`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ResolutionEvent` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:70` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-068: Documented extra: ResolvedEntities

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:125
**Export:** ResolvedEntities

**Issue:** `references/ops.md:308` documents `ResolvedEntities`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ResolvedEntities` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:125` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-069: Documented extra: RetryOn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:32
**Export:** RetryOn

**Issue:** `references/internals.md:40` documents `RetryOn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RetryOn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:32` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-070: Documented extra: SentenceTransformerEmbedder

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/sentence_transformers.py:53
**Export:** SentenceTransformerEmbedder

**Issue:** `SKILL.md:125` documents `SentenceTransformerEmbedder`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SentenceTransformerEmbedder` is a documented extra, a name the source still declares at `python/cocoindex/ops/sentence_transformers.py:53` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-071: Documented extra: SeparatorSplitter

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/text.py:40
**Export:** SeparatorSplitter

**Issue:** `references/ops.md:36` documents `SeparatorSplitter`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SeparatorSplitter` is a documented extra, a name the source still declares at `python/cocoindex/ops/text.py:40` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-072: Documented extra: SourceView

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/view.py:47
**Export:** SourceView

**Issue:** `references/ops.md:153` documents `SourceView`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SourceView` is a documented extra, a name the source still declares at `python/cocoindex/resources/view.py:47` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-073: Documented extra: Stamp

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_target.py:219
**Export:** Stamp

**Issue:** `references/connectors-files.md:774` documents `Stamp`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Stamp` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:219` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-074: Documented extra: StateFnEntry

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/memo_fingerprint.py:44
**Export:** StateFnEntry

**Issue:** `references/internals.md:91` documents `StateFnEntry`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `StateFnEntry` is a documented extra, a name the source still declares at `python/cocoindex/_internal/memo_fingerprint.py:44` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-075: Documented extra: StateMethodsResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:176
**Export:** StateMethodsResult

**Issue:** `references/internals.md:73` documents `StateMethodsResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `StateMethodsResult` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:176` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-076: Documented extra: StoredDataDep

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:233
**Export:** StoredDataDep

**Issue:** `references/internals.md:29` documents `StoredDataDep`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `StoredDataDep` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:233` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-077: Documented extra: SyncFunction

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:886
**Export:** SyncFunction

**Issue:** `references/component-api.md:251` documents `SyncFunction`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SyncFunction` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:886` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-078: Documented extra: TargetActionSinkFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/target_state.py:156
**Export:** TargetActionSinkFn

**Issue:** `references/target-state.md:72` documents `TargetActionSinkFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TargetActionSinkFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/target_state.py:156` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-079: Documented extra: TargetActionSinkWithChildrenFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/target_state.py:193
**Export:** TargetActionSinkWithChildrenFn

**Issue:** `references/target-state.md:194` documents `TargetActionSinkWithChildrenFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TargetActionSinkWithChildrenFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/target_state.py:193` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-080: Documented extra: TextPosition

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/chunk.py:9
**Export:** TextPosition

**Issue:** `references/resources.md:23` documents `TextPosition`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TextPosition` is a documented extra, a name the source still declares at `python/cocoindex/resources/chunk.py:9` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-081: Documented extra: UuidGenerator

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/id.py:152
**Export:** UuidGenerator

**Issue:** `references/resources.md:114` documents `UuidGenerator`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `UuidGenerator` is a documented extra, a name the source still declares at `python/cocoindex/resources/id.py:152` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-082: Documented extra: VectorSchema

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:23
**Export:** VectorSchema

**Issue:** `references/connectors-sql.md:73` documents `VectorSchema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `VectorSchema` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:23` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-083: Documented extra: VectorSchemaProvider

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:17
**Export:** VectorSchemaProvider

**Issue:** `references/connectors-graph.md:88` documents `VectorSchemaProvider`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `VectorSchemaProvider` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:17` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-084: Documented extra: ViewSegment

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/view.py:15
**Export:** ViewSegment

**Issue:** `references/resources.md:250` documents `ViewSegment`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ViewSegment` is a documented extra, a name the source still declares at `python/cocoindex/resources/view.py:15` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-085: Documented extra: _BlobProperties

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/azure_blob/_source.py:29
**Export:** _BlobProperties

**Issue:** `references/connectors-files.md:375` documents `_BlobProperties`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `_BlobProperties` is a documented extra, a name the source still declares at `python/cocoindex/connectors/azure_blob/_source.py:29` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-086: Documented extra: _ContainerClient

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/azure_blob/_source.py:55
**Export:** _ContainerClient

**Issue:** `references/connectors-files.md:361` documents `_ContainerClient`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `_ContainerClient` is a documented extra, a name the source still declares at `python/cocoindex/connectors/azure_blob/_source.py:55` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-087: Documented extra: _EntrySpec

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/localfs/_target.py:91
**Export:** _EntrySpec

**Issue:** `references/connectors-files.md:126` documents `_EntrySpec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `_EntrySpec` is a documented extra, a name the source still declares at `python/cocoindex/connectors/localfs/_target.py:91` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-088: Documented extra: _GraphHandle

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/neo4j/_target.py:131
**Export:** _GraphHandle

**Issue:** `references/connectors-graph.md:58` documents `_GraphHandle`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `_GraphHandle` is a documented extra, a name the source still declares at `python/cocoindex/connectors/neo4j/_target.py:131` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-090: Documented extra: _get_persisted_app_names

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:235
**Export:** _get_persisted_app_names

**Issue:** `references/settings-cli.md:141` documents `_get_persisted_app_names`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `_get_persisted_app_names` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:235` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-091: Documented extra: _load_app

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:409
**Export:** _load_app

**Issue:** `references/settings-cli.md:141` documents `_load_app`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `_load_app` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:409` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-092: Documented extra: auth_group

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1420
**Export:** auth_group

**Issue:** `references/internals.md:155` documents `auth_group`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `auth_group` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1420` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-093: Documented extra: auth_sign_in_group

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1425
**Export:** auth_sign_in_group

**Issue:** `references/internals.md:156` documents `auth_sign_in_group`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `auth_sign_in_group` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1425` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-094: Documented extra: auth_sign_out_group

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1430
**Export:** auth_sign_out_group

**Issue:** `references/internals.md:157` documents `auth_sign_out_group`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `auth_sign_out_group` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1430` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-095: Documented extra: build_child_path

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/component_ctx.py:413
**Export:** build_child_path

**Issue:** `references/internals.md:19` documents `build_child_path`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `build_child_path` is a documented extra, a name the source still declares at `python/cocoindex/_internal/component_ctx.py:413` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-096: Documented extra: canonical_module_name

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/memo_fingerprint.py:95
**Export:** canonical_module_name

**Issue:** `references/internals.md:92` documents `canonical_module_name`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `canonical_module_name` is a documented extra, a name the source still declares at `python/cocoindex/_internal/memo_fingerprint.py:95` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-097: Documented extra: check_not_in_process_live

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/live_component.py:84
**Export:** check_not_in_process_live

**Issue:** `references/internals.md:83` documents `check_not_in_process_live`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `check_not_in_process_live` is a documented extra, a name the source still declares at `python/cocoindex/_internal/live_component.py:84` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-098: Documented extra: cli

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:637
**Export:** cli

**Issue:** `references/internals.md:143` documents `cli`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `cli` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:637` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-099: Documented extra: create_core_component_processor

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:2448
**Export:** create_core_component_processor

**Issue:** `references/internals.md:78` documents `create_core_component_processor`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `create_core_component_processor` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:2448` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-100: Documented extra: deadline_for_engine

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:61
**Export:** deadline_for_engine

**Issue:** `references/internals.md:41` documents `deadline_for_engine`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `deadline_for_engine` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:61` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-101: Documented extra: declared_fingerprint

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_target.py:134
**Export:** declared_fingerprint

**Issue:** `references/connectors-files.md:773` documents `declared_fingerprint`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `declared_fingerprint` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:134` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-102: Documented extra: decode_stored_data_deps

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:265
**Export:** decode_stored_data_deps

**Issue:** `references/internals.md:32` documents `decode_stored_data_deps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `decode_stored_data_deps` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:265` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-103: Documented extra: default_env_lazy

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:658
**Export:** default_env_lazy

**Issue:** `references/internals.md:59` documents `default_env_lazy`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `default_env_lazy` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:658` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-104: Documented extra: default_env_loop

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:538
**Export:** default_env_loop

**Issue:** `references/internals.md:56` documents `default_env_loop`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `default_env_loop` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:538` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-105: Documented extra: default_env_sync

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:663
**Export:** default_env_sync

**Issue:** `references/internals.md:60` documents `default_env_sync`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `default_env_sync` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:663` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-106: Documented extra: default_token_path

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_drive/_oauth.py:136
**Export:** default_token_path

**Issue:** `references/connectors-files.md:653` documents `default_token_path`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `default_token_path` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_drive/_oauth.py:136` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-107: Documented extra: deserialize

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:533
**Export:** deserialize

**Issue:** `references/internals.md:112` documents `deserialize`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `deserialize` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:533` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-108: Documented extra: detect_code_language

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/text.py:20
**Export:** detect_code_language

**Issue:** `references/ops.md:21` documents `detect_code_language`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `detect_code_language` is a documented extra, a name the source still declares at `python/cocoindex/ops/text.py:20` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-109: Documented extra: display_mode

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/update_stats.py:47
**Export:** display_mode

**Issue:** `references/internals.md:140` documents `display_mode`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `display_mode` is a documented extra, a name the source still declares at `python/cocoindex/_internal/update_stats.py:47` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-110: Documented extra: doc_url

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_target.py:82
**Export:** doc_url

**Issue:** `references/connectors-files.md:770` documents `doc_url`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `doc_url` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:82` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-111: Documented extra: drop

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1298
**Export:** drop

**Issue:** `SKILL.md:137` documents `drop`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `drop` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1298` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-112: Documented extra: enable_strict_serialize

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:225
**Export:** enable_strict_serialize

**Issue:** `references/internals.md:105` documents `enable_strict_serialize`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `enable_strict_serialize` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:225` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-113: Documented extra: execute_in_subprocess

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/runner.py:249
**Export:** execute_in_subprocess

**Issue:** `references/internals.md:99` documents `execute_in_subprocess`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `execute_in_subprocess` is a documented extra, a name the source still declares at `python/cocoindex/_internal/runner.py:249` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-114: Documented extra: exponential_backoff

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:98
**Export:** exponential_backoff

**Issue:** `references/internals.md:46` documents `exponential_backoff`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `exponential_backoff` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:98` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-115: Documented extra: fingerprint_call

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/memo_fingerprint.py:667
**Export:** fingerprint_call

**Issue:** `references/internals.md:95` documents `fingerprint_call`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `fingerprint_call` is a documented extra, a name the source still declares at `python/cocoindex/_internal/memo_fingerprint.py:667` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-116: Documented extra: fn_ret_deserializer

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:2498
**Export:** fn_ret_deserializer

**Issue:** `references/internals.md:79` documents `fn_ret_deserializer`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `fn_ret_deserializer` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:2498` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-117: Documented extra: generate_id

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/id.py:31
**Export:** generate_id

**Issue:** `references/resources.md:114` documents `generate_id`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `generate_id` is a documented extra, a name the source still declares at `python/cocoindex/resources/id.py:31` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-118: Documented extra: generate_uuid

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/id.py:61
**Export:** generate_uuid

**Issue:** `references/resources.md:114` documents `generate_uuid`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `generate_uuid` is a documented extra, a name the source still declares at `python/cocoindex/resources/id.py:61` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-119: Documented extra: get_context_from_ctx

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/component_ctx.py:402
**Export:** get_context_from_ctx

**Issue:** `references/internals.md:18` documents `get_context_from_ctx`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_context_from_ctx` is a documented extra, a name the source still declares at `python/cocoindex/_internal/component_ctx.py:402` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-120: Documented extra: get_default_db_path

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/setting.py:12
**Export:** get_default_db_path

**Issue:** `references/settings-cli.md:40` documents `get_default_db_path`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_default_db_path` is a documented extra, a name the source still declares at `python/cocoindex/_internal/setting.py:12` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-121: Documented extra: get_deserialize_fn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:527
**Export:** get_deserialize_fn

**Issue:** `references/internals.md:111` documents `get_deserialize_fn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_deserialize_fn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:527` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-122: Documented extra: get_event_loop_or_default

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:676
**Export:** get_event_loop_or_default

**Issue:** `references/internals.md:62` documents `get_event_loop_or_default`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_event_loop_or_default` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:676` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-123: Documented extra: get_multi_vector_schema

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:58
**Export:** get_multi_vector_schema

**Issue:** `references/resources.md:170` documents `get_multi_vector_schema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_multi_vector_schema` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:58` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-124: Documented extra: get_param_annotation

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:543
**Export:** get_param_annotation

**Issue:** `references/internals.md:113` documents `get_param_annotation`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_param_annotation` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:543` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-125: Documented extra: get_registered_environment_infos

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:203
**Export:** get_registered_environment_infos

**Issue:** `references/internals.md:52` documents `get_registered_environment_infos`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_registered_environment_infos` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:203` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-126: Documented extra: get_vector_schema

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:33
**Export:** get_vector_schema

**Issue:** `references/resources.md:170` documents `get_vector_schema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_vector_schema` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:33` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-127: Documented extra: google_docs_sign_in

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1511
**Export:** google_docs_sign_in

**Issue:** `references/internals.md:160` documents `google_docs_sign_in`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `google_docs_sign_in` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1511` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-128: Documented extra: google_docs_sign_out

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1535
**Export:** google_docs_sign_out

**Issue:** `references/internals.md:161` documents `google_docs_sign_out`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `google_docs_sign_out` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1535` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-129: Documented extra: google_drive_sign_in

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1472
**Export:** google_drive_sign_in

**Issue:** `references/internals.md:158` documents `google_drive_sign_in`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `google_drive_sign_in` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1472` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-130: Documented extra: google_drive_sign_out

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1495
**Export:** google_drive_sign_out

**Issue:** `references/internals.md:159` documents `google_drive_sign_out`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `google_drive_sign_out` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1495` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-131: Documented extra: has_browser

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_drive/_oauth.py:441
**Export:** has_browser

**Issue:** `references/connectors-files.md:654` documents `has_browser`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `has_browser` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_drive/_oauth.py:441` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-132: Documented extra: has_deadline

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:93
**Export:** has_deadline

**Issue:** `references/internals.md:45` documents `has_deadline`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `has_deadline` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:93` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-133: Documented extra: in_subprocess

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/runner.py:304
**Export:** in_subprocess

**Issue:** `references/internals.md:100` documents `in_subprocess`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `in_subprocess` is a documented extra, a name the source still declares at `python/cocoindex/_internal/runner.py:304` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-134: Documented extra: index_terms

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:223
**Export:** index_terms

**Issue:** `references/ops.md:106` documents `index_terms`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `index_terms` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:223` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-135: Documented extra: init

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1357
**Export:** init

**Issue:** `references/settings-cli.md:97` documents `init`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `init` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1357` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-136: Documented extra: is_live_component_class

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/live_component.py:210
**Export:** is_live_component_class

**Issue:** `references/live-components.md:26` documents `is_live_component_class`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `is_live_component_class` is a documented extra, a name the source still declares at `python/cocoindex/_internal/live_component.py:210` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-137: Documented extra: is_not_set

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/typing.py:47
**Export:** is_not_set

**Issue:** `references/internals.md:135` documents `is_not_set`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `is_not_set` is a documented extra, a name the source still declares at `python/cocoindex/_internal/typing.py:47` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-138: Documented extra: ls

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:666
**Export:** ls

**Issue:** `references/settings-cli.md:97` documents `ls`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ls` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:666` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-139: Documented extra: make_deserialize_fn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:403
**Export:** make_deserialize_fn

**Issue:** `references/internals.md:111` documents `make_deserialize_fn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `make_deserialize_fn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:403` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-140: Documented extra: match_code

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:207
**Export:** match_code

**Issue:** `references/ops.md:106` documents `match_code`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `match_code` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:207` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-141: Documented extra: next_id

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/component_ctx.py:537
**Export:** next_id

**Issue:** `references/resources.md:132` documents `next_id`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `next_id` is a documented extra, a name the source still declares at `python/cocoindex/_internal/component_ctx.py:537` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-142: Documented extra: qualified_name

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:390
**Export:** qualified_name

**Issue:** `references/internals.md:108` documents `qualified_name`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `qualified_name` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:390` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-143: Documented extra: read_back

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_reader.py:101
**Export:** read_back

**Issue:** `references/connectors-files.md:766` documents `read_back`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `read_back` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_reader.py:101` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-144: Documented extra: readable_path

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/update_stats.py:56
**Export:** readable_path

**Issue:** `references/internals.md:141` documents `readable_path`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `readable_path` is a documented extra, a name the source still declares at `python/cocoindex/_internal/update_stats.py:56` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-145: Documented extra: register_not_memo_keyable

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/memo_fingerprint.py:443
**Export:** register_not_memo_keyable

**Issue:** `references/memoization.md:40` documents `register_not_memo_keyable`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `register_not_memo_keyable` is a documented extra, a name the source still declares at `python/cocoindex/_internal/memo_fingerprint.py:443` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-146: Documented extra: remaining_seconds

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:88
**Export:** remaining_seconds

**Issue:** `references/internals.md:44` documents `remaining_seconds`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `remaining_seconds` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:88` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-147: Documented extra: render_match

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:270
**Export:** render_match

**Issue:** `references/ops.md:106` documents `render_match`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `render_match` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:270` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-148: Documented extra: reset_default_env_for_tests

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:667
**Export:** reset_default_env_for_tests

**Issue:** `references/internals.md:61` documents `reset_default_env_for_tests`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `reset_default_env_for_tests` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:667` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-149: Documented extra: resolve_awaitables_sync

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/context_keys.py:28
**Export:** resolve_awaitables_sync

**Issue:** `references/internals.md:24` documents `resolve_awaitables_sync`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `resolve_awaitables_sync` is a documented extra, a name the source still declares at `python/cocoindex/_internal/context_keys.py:28` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-150: Documented extra: resolve_entities

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:491
**Export:** resolve_entities

**Issue:** `references/ops.md:308` documents `resolve_entities`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `resolve_entities` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:491` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-151: Documented extra: restore

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:72
**Export:** restore

**Issue:** `references/internals.md:42` documents `restore`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `restore` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:72` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-152: Documented extra: retry_transient

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:134
**Export:** retry_transient

**Issue:** `references/internals.md:40` documents `retry_transient`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `retry_transient` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:134` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-153: Documented extra: serialize

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:507
**Export:** serialize

**Issue:** `references/internals.md:112` documents `serialize`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `serialize` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:507` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-154: Documented extra: short

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_target.py:110
**Export:** short

**Issue:** `references/connectors-files.md:772` documents `short`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `short` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:110` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-155: Documented extra: show

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:754
**Export:** show

**Issue:** `references/settings-cli.md:97` documents `show`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `show` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:754` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-156: Documented extra: split_cause

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/batching.py:86
**Export:** split_cause

**Issue:** `references/internals.md:10` documents `split_cause`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `split_cause` is a documented extra, a name the source still declares at `python/cocoindex/_internal/batching.py:86` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-157: Documented extra: start_sync

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:643
**Export:** start_sync

**Issue:** `references/internals.md:57` documents `start_sync`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `start_sync` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:643` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-158: Documented extra: stop_sync

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:649
**Export:** stop_sync

**Issue:** `references/internals.md:58` documents `stop_sync`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `stop_sync` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:649` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-159: Documented extra: strip_non_existence_type

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:559
**Export:** strip_non_existence_type

**Issue:** `references/internals.md:114` documents `strip_non_existence_type`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `strip_non_existence_type` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:559` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-160: Documented extra: tag_of

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_target.py:97
**Export:** tag_of

**Issue:** `references/connectors-files.md:771` documents `tag_of`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `tag_of` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:97` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-161: Documented extra: to_file_path

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/localfs/_common.py:69
**Export:** to_file_path

**Issue:** `references/connectors-files.md:145` documents `to_file_path`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `to_file_path` is a documented extra, a name the source still declares at `python/cocoindex/connectors/localfs/_common.py:69` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-162: Documented extra: unregister_memo_type

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/memo_fingerprint.py:465
**Export:** unregister_memo_type

**Issue:** `references/memoization.md:40` documents `unregister_memo_type`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `unregister_memo_type` is a documented extra, a name the source still declares at `python/cocoindex/_internal/memo_fingerprint.py:465` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-163: Documented extra: unwrap_element_type

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:578
**Export:** unwrap_element_type

**Issue:** `references/internals.md:115` documents `unwrap_element_type`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `unwrap_element_type` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:578` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-164: Documented extra: update

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1184
**Export:** update

**Issue:** `references/settings-cli.md:106` documents `update`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `update` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1184` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-165: Documented extra: validate_data_deps_async

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:380
**Export:** validate_data_deps_async

**Issue:** `references/internals.md:34` documents `validate_data_deps_async`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_data_deps_async` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:380` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-166: Documented extra: validate_data_deps_sync

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:364
**Export:** validate_data_deps_sync

**Issue:** `references/internals.md:33` documents `validate_data_deps_sync`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_data_deps_sync` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:364` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-167: Documented extra: validate_stored_data_deps

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:395
**Export:** validate_stored_data_deps

**Issue:** `references/internals.md:35` documents `validate_stored_data_deps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_stored_data_deps` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:395` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-168: Documented extra: without_deadline

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:82
**Export:** without_deadline

**Issue:** `references/internals.md:43` documents `without_deadline`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `without_deadline` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:82` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-169: Documented extra: wrap_batch_fn_async

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/batching.py:96
**Export:** wrap_batch_fn_async

**Issue:** `references/internals.md:11` documents `wrap_batch_fn_async`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `wrap_batch_fn_async` is a documented extra, a name the source still declares at `python/cocoindex/_internal/batching.py:96` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-170: Documented extra: wrap_batch_fn_sync

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/batching.py:107
**Export:** wrap_batch_fn_sync

**Issue:** `references/internals.md:12` documents `wrap_batch_fn_sync`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `wrap_batch_fn_sync` is a documented extra, a name the source still declares at `python/cocoindex/_internal/batching.py:107` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-172: multi-denominator reporting: barrel vs documented surface

**Severity:** Info
**Category:** Coverage (multi-denominator)
**Source:** skills/oms-cocoindex/1.4.0/oms-cocoindex/metadata.json

**Issue:** barrel=412, documented=543

**Remediation:** No action required: the barrel and the documented surface measure different sets by design, and the report records both counts.

### GAP-173: Provenance line not verified for CodeAst

**Severity:** Info
**Category:** Coverage (provenance-unverified)
**Source:** python/cocoindex/ops/code.py:329
**Export:** CodeAst

**Issue:** the line-check rules found no definition line for `CodeAst` in `python/cocoindex/ops/code.py`; check by hand

**Remediation:** Open `python/cocoindex/ops/code.py` and confirm that line 329 defines `CodeAst`; if another line does, set the provenance `source_line` to it.

### Discovery Quality

**Discovery Test:** PASS (3/3)

| # | Prompt | Selected Skill | Result |
|---|--------|----------------|--------|
| 1 | I've got a folder of markdown docs that people edit all day. I want them split up, embedded and searchable from our database, but without re-embedding everything whenever one file changes. Can you write that for me in Python? | oms-cocoindex (high) | PASS |
| 2 | our nightly job goes through every file in the storage bucket again even when nothing changed, and it's costing us a fortune. how do i make it only redo the files that are different, and drop the old rows from the table when a file gets deleted? | oms-cocoindex (high) | PASS |
| 3 | Our meeting notes live in a shared drive folder. Can you write a job that pulls the people and their tasks out of the notes into a graph database, and keeps it right when someone edits or deletes a note? | oms-cocoindex (high) | PASS |

Catalog: 4 skills (oms-cocoindex, oms-cognee, oms-storybook-react-vite, oms-uitripled). Each prompt went to its own subagent with no file or shell tool.

## Claim Checks (advisory)

Deterministic checks of the package against itself: no model ran and nothing was fetched. They are advice: no finding here changes the score, the verdict, the hard gate or the exit code, and none is in the Gap Report.

- **Checked:** package disagrees with itself (tier count, item total, T2 annotations, list count, corrected count); doc provenance not pinned (moving branch in doc_sources, moving branch in a citation, unversioned docs page); history stated as present (older version stated as current, contradicted by a later note)
- **Findings:** package disagrees with itself 0, doc provenance not pinned 0, history stated as present 0

No claim-check findings.
