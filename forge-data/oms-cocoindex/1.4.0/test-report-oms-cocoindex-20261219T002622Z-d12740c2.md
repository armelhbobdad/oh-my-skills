---
workflowType: 'test-skill'
skillName: 'oms-cocoindex'
skillDir: 'skills/oms-cocoindex/1.4.0/oms-cocoindex'
runId: '20261219T002622Z-d12740c2'
testMode: 'naive'
forgeTier: 'Deep'
hardGate: 'blocked'
testResult: 'fail'
score: ''
threshold: '80%'
thresholdSource: 'bundled default (80%)'
analysisConfidence: 'full'
docsOnly: false
toolingStatus: 'ok'
workspaceDrift: 'ok'
health_check_dispatched: true
testDate: '2026-12-19T00:26:22Z'
stepsCompleted: ['init', 'detect-mode', 'coverage-check', 'coherence-check', 'external-validators', 'hard-gate', 'report']
nextWorkflow: 'update-skill'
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

**Mode Rationale:** metadata.json records `skill_type: single`, an individual skill, so the test runs in naive mode: API-surface coverage is scored, and coherence is checked for structure only, with no coherence category in the score.

**Analysis Plan:**
- Coverage Check: the documented inventory compared with the public API of the pinned source (cocoindex v1.4.0, commit e64f3d6b) for export coverage, signature accuracy and type coverage, with AST-backed extraction at Deep tier
- Coherence Check: structural checks only (naive mode), not scored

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
| `FilePath.resolve` | - | yes | no | python/cocoindex/connectors/localfs/_common.py:55 | FAIL |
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
| `KeyFn` | type | yes | - | python/cocoindex/connectors/iggy/_source.py:46 | PASS |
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
| `_ContainerClient` | - | yes | - | - | WARN |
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
| `fn` | - | yes | no | python/cocoindex/_internal/function.py:2445 | FAIL |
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
| `logic_tracked` | function | no | - | python/cocoindex/_internal/logic_propagated_to_callers.py:211 | WARN |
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
| `timeout` | function | yes | no | python/cocoindex/_internal/deadline.py:36 | FAIL |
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
- **Signature Mismatches:** 4
- **Stale Documentation:** 165, documented extras included
- **Scoring Warnings:**
  - Signature Accuracy leaves out each documented name the plan gave no check, since no surface record of it, or of a method's owner, names a file and no form of it is bound to a declaration (such as an extraction gap the runner did not locate): `GPUPool`, `GPUPool.acquire`, `GPUPool.acquire_full`, `GPUPool.default`, `GPUPool.release`, `GlideClient.create`
  - Type Coverage leaves out each name the stale-scope guard restored or the extraction recorded with no kind, such as an extraction gap (the provenance map, when one is given, gives it no kind Type Coverage reads at its file): `AsyncTurbopuffer`, `fn`
- **Borderline Calls:**
  - `timeout` (SKILL.md:158), inventory reader: `timeout(timedelta)` is one of several spans in an export table's first cell, with no prefix before the name, so its argument is recorded in `params` and read as a parameter named `timedelta`, not as a type or a call's argument; component-api.md names that parameter `duration`; left open by: A list of bare names, with no type, default or `?` (`connect(host, port)`, `({ themes, defaultTheme })`), names parameters without claiming the list is complete: an optional member it leaves out is no difference, a required one is a mismatch; the other reading gives: read as a call, or `timedelta` as the type of an unnamed parameter, the form agrees with `timeout(duration: timedelta)` and there is no split-body mismatch
  - `configure_gpu_pool` (SKILL.md:148), inventory reader: in a first cell that lists several names (rows 146, 147, 148, 151, 156, 157 and 158), where the floor gives no signature, each name written with parentheses and no prefix is a signature, its list recorded in `params`, as the floor records the first cells that hold one name; left open by: a heading or an export table's first cell that writes `name()` is a form, recorded as written; the other reading gives: read as call expressions, `configure_gpu_pool(num_gpus)`, `GPU(fraction)`, `Settings(db_path, db_settings, ...)` and `LmdbSettings(max_dbs, map_size)` would be usages compared by position: no gap either way for these four
  - `fn` (SKILL.md:143), inventory reader: the decorator `@coco.fn(memo, memo_key, version, logic_tracking, deps)` in a description cell is a call with five positional arguments, compared with the `__call__` component-api.md documents for the `coco.fn` instance, which takes one argument by position and the five names by keyword only; left open by: A call written with placeholder names (`await coco.mount([subpath,] process_fn, *args, **kwargs)`), which the inventory contract records as a usage, is read the same way: its names are arguments at their positions, never parameter names; the other reading gives: read as a list of the decorator's option names, or left unpaired because the reference writes the form under `__call__`, there is no split-body mismatch
  - `use_state` (SKILL.md:156), inventory reader: component-api.md writes two overload stubs and no implementation: one leaves `type_hint` out and one requires it, so together they make it optional and SKILL.md's `type_hint=None` matches the set; left open by: a form on the other side that matches its implementation, any of its stubs or declarations or, position by position, the unions of the stubs' parameter types is no mismatch; the other reading gives: SKILL.md's form equals neither stub alone, so a split-body mismatch at references/component-api.md:509 on whether `type_hint` is optional
  - `cocoindex show` (SKILL.md:229), inventory reader: a command's synopsis is a usage, so an optional flag it leaves out is no difference: SKILL.md leaves out `[--fingerprints]` here, and `[--token-path PATH]` for `cocoindex auth sign-in` and `cocoindex auth sign-out`, which settings-cli.md writes; left open by: with the synopsis the skill gives it as `usage_signature`; the other reading gives: read as a full parameter list, three split-body mismatches: `cocoindex show`, `cocoindex auth sign-in` and `cocoindex auth sign-out`
  - `split_cause` (references/internals.md:10), inventory reader: internals.md and the connectors' Internal names paragraphs say no `__all__` lists these names, yet give each its import module and its signature, so a name with a form there is a documented name that its module holds, and every bullet of internals.md that writes a declaration gives an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either: it gets an entry only from a place `inventory-floor.json` gives it, a heading that opens with it, an export table's first cell or a fenced declaration of it (an import is not one), never from a code span in prose or a description cell; the other reading gives: no entry for the names those bullets alone document, so their forms would not be compared: no gap, and a coverage gap for any of them the source surface counts
  - `BatchItemFailure` (references/internals.md:9), inventory reader: a class header or an alias written with its definition in a code span outside a fence (the `class` and alias bullets of internals.md, `MemoKeySpec` and `AnyCallable` in component-api.md) is a declaration, more than a mention, so it gives an entry with no form; left open by: of several such places of a name the skill documents and no other place gives an entry, only a heading that opens with the name, an export table's first cell or a fenced declaration of it gives one; the other reading gives: no entry for these names: no signature gap, a coverage gap for any of them the source surface counts
  - `KeyFn` (references/connectors-streams.md:194), inventory reader: the sentence writes the alias's definition (`KeyFn` is `Callable[[ReceiveMessage], StableKey | None]`), so it documents the type; left open by: a name the skill writes only as a mention, bare in running text, a bullet list or a description cell, in an import, an export list or a comment, or after a heading's first word, is not one and gets no entry, however the text presents it; the other reading gives: no entry, and a coverage gap for `KeyFn` if the package exports it
  - `_TopicMapFeed` (references/connectors-streams.md:53), inventory reader: a private name that running text only glosses as the type of a documented signature (`_TopicMapFeed` and its `watch`, `_GraphHandle`, `_BlobProperties`, `_RowValue`, `_EntrySpec`, `_Column`, `_RowId`, `RowT`) is a type mention and gives no entry; left open by: A method a place writes with a form of its own (a class body, a methods list, a row's cell, running text) gets a `method` entry there with that form; the other reading gives: entries for those private names, such as `watch` with owner `_TopicMapFeed`, whose forms would be compared too: no gap known
  - `UpdateStats` (SKILL.md:194), inventory reader: the bare names the Key Types fence lists, one per line with a comment, are fenced declarations: `StablePath`, `ROOT_PATH`, `ComponentStats`, `UpdateStats`, `UpdateSnapshot`, `PendingS`, `ResolvedS`, `MaybePendingS`, `ResolvesTo` and `NON_EXISTENCE` each have an entry there; left open by: A name the skill documents is one that a place writes a form, `methods`, `properties` or `fields` of, or writes in a heading that opens with it, an export table's first cell or a fenced declaration of it (an import, an `__all__` or other export list and a comment declare nothing); the other reading gives: read as mentions, no entry for `StablePath`, `ROOT_PATH`, `PendingS`, `ResolvedS`, `MaybePendingS` and `ResolvesTo`, a coverage gap each; the others are declared in a reference file
  - `ComponentStats` (SKILL.md:193), inventory reader: the members that only a comment lists (those of `ComponentStats`, `UpdateStats`, `UpdateSnapshot`, `StatsGroupHandle`, `CodeSource`, `SourceView` and the properties of `Environment`) are left out of `fields`, `properties` and `methods`; left open by: A comment in a fenced block is no place of its own and states no form or return type; the other reading gives: entries with those members, which the signature judge would compare with the source's: no gap known
  - `TargetReconcileOutput` (references/target-state.md:171), inventory reader: the fields of a dataclass or NamedTuple are `fields`, not a form, so an example's call of a class documented by its fields alone (`MemoStateOutcome`, `VectorIndexDef`, `InvertedIndexDef`, `DorisConnectionConfig`, `ConnectionConfig`, `QdrantVectorDef`, `Row`, `VectorDef`, `FieldDef`, `Document`, `ZvecVectorDef`, `ZvecFtsType`, `DiscordApp`) is that name's only form and keeps its entry; left open by: A call or JSX element of a name that a fenced example writes is not a place of its own when the skill also writes that name's form at a place that is no example; the other reading gives: no entry for those example calls, so they would not be compared: no gap known
  - `cocoindex._internal.batching` (references/internals.md:7), inventory reader: the headings of internals.md (`cocoindex._internal.batching` and the like) name the section's module, where the listed names live, and document no module as an export; left open by: A heading opens with a name when its text starts with a code span that writes the name, alone, as its form or after a module path; the other reading gives: one more entry per module heading, with no form: no signature gap
  - `DorisError` (references/connectors-sql.md:453), inventory reader: `DorisError(Exception)` is recorded as a call in `usage_signature`, as the sentence says; left open by: A name written with arguments in running text or a description cell is a call (below), not a list of bare names, whatever comes before the name; the other reading gives: read as a class header that names the base class, the entry has no form: no signature would be compared
  - `logic_propagated_to_callers` (references/memoization.md:90), inventory reader: `coco.logic_tracked`, described as its deprecated former name with the same signature, is a mention and has no entry; left open by: a name the skill writes only as a mention, bare in running text, a bullet list or a description cell, in an import, an export list or a comment, or after a heading's first word, is not one and gets no entry, however the text presents it; the other reading gives: an entry `logic_tracked` with the forms of `logic_propagated_to_callers`; without it, a coverage gap if the package exports `logic_tracked`
  - `as_async` (SKILL.md:143), inventory reader: `@coco.fn.as_async(...)` beside the option names it adds is a mention, so SKILL.md gives `as_async` no entry and the options listed after it are no parameter list; left open by: A name written with empty parentheses, or with only `...` or `…` between them, in running text or a description cell is a mention, not a form; the other reading gives: an `as_async` entry in SKILL.md with `batching, max_batch_size, max_in_flight, rate_limiter, runner` as bare names, all of which component-api.md's form takes: no gap
  - `GlideClient` (references/connectors-vector.md:450), inventory reader: `GlideClient` is documented by the one member the paragraph calls, so the class has an entry with `create` and the call is a `method` entry; left open by: so does one the skill calls through an instance or the class it documents with that member; the other reading gives: read as a mention of valkey-glide's own class, neither has an entry, and `GlideClient` is a coverage gap if the package exports it
  - `timeout` (python/cocoindex/_internal/deadline.py:36), signature judge: Form 0's `params` is the single word `timedelta`, read as a list of one bare parameter name, so it names a parameter the source calls `duration`. No rule says how to read a parameter written as its type alone, with no name, which `timedelta` (the type the source annotates `duration` with) can also be; left open by: An entry's `params` written as such a list is read this way, whatever the names; a call expression comes as a usage (inventory-contract.md) and is read as a call (above); the other reading gives: no mismatch: read as the type of an unnamed first parameter, or as a call passing one positional argument, `timeout(timedelta)` agrees with `(duration: timedelta)`
  - `fn.__call__` (python/cocoindex/_internal/function.py:2194), signature judge: The rule does not say how it reads a parameter that only some overloads declare. Form 0 writes `fn=None, /` and the keyword-only `memo`, `memo_key`, `version`, `logic_tracking` and `deps`: exactly the parameters the three overloads declare between them (the keyword-only five at L2194, the positional-only `fn` at L2205 and L2209), each with the type of the overloads that declare it, and the implementation's return type `Any`. Read as the union of the overloads' types, with an overload that lacks a parameter adding nothing to it, the form is no mismatch, and none is reported; left open by: a documented signature matching the implementation or any overload is no mismatch, and so is one whose parameter types are, position by position, the unions of the overloads' types; the other reading gives: A Critical mismatch tagged omitted-optional: if the union reading holds only for parameters every overload declares, the form matches no single overload (L2194 takes no `fn`, L2205 and L2209 take only `fn`) and, against the implementation at L2210, its typed list leaves out the optional `batching`, `max_batch_size`, `max_in_flight`, `rate_limiter` and `runner`
  - `TargetActionSink.from_async_fn` (python/cocoindex/_internal/target_state.py:314), signature judge: Form 0 returns `TargetActionSink[ActionT_contra]` and the first overload returns `TargetActionSink[ActionT_contra, _DeprecatedChildHandlerT_co]`. The form writes the first type argument, which is equal, and leaves out the second, so the second is not compared and there is no mismatch. The rule's examples only show a whole type argument list left out, not part of one; left open by: Type arguments the form leaves out are not compared: `dict` matches `dict[str, Any]`, and `list[dict]` matches `list[dict[str, Any]]`. Type arguments it writes are: `dict[str, int]` against `dict[str, str]` is a mismatch; the other reading gives: A Critical mismatch on form 0's return type, if a type argument list the form writes is compared whole, its number of arguments included
  - `TargetActionSink.from_fn` (python/cocoindex/_internal/target_state.py:276), signature judge: Form 0 returns `TargetActionSink[ActionT_contra]` and the first overload returns `TargetActionSink[ActionT_contra, _DeprecatedChildHandlerT_co]`. The form writes the first type argument, which is equal, and leaves out the second, so the second is not compared and there is no mismatch. The rule's examples only show a whole type argument list left out, not part of one; left open by: Type arguments the form leaves out are not compared: `dict` matches `dict[str, Any]`, and `list[dict]` matches `list[dict[str, Any]]`. Type arguments it writes are: `dict[str, int]` against `dict[str, str]` is a mismatch; the other reading gives: A Critical mismatch on form 0's return type, if a type argument list the form writes is compared whole, its number of arguments included
  - `FilePath.resolve` (python/cocoindex/resources/file.py:359), signature judge: Form 0 (`-> pathlib.Path`) is compared with resources/file.py:319 alone, as the check's `bound` says. Its place in the skill (references/connectors-files.md:47) documents the localfs subclass and its fenced block is cited on both sides: [AST:python/cocoindex/connectors/localfs/_common.py:L12] before it and [SRC:python/cocoindex/resources/file.py:L330] after it, so its own citations appear to name two declarations, not one; left open by: A form the check binds (`bound`: its own citations name one declaration of the name) is compared with its bound declaration alone, and its mismatch is reported there, at that declaration's file and line, whatever the check's location and candidates; the other reading gives: No mismatch: left unbound, form 0 is compared with localfs/_common.py:55, `def resolve(self) -> pathlib.Path`, and matches it exactly
  - `FilePath.resolve` (python/cocoindex/resources/file.py:359), signature judge: Form 0: the rules cover a type variable renamed, not one replaced by the type argument a subclass gives it (localfs `class FilePath(file.FilePath[pathlib.Path])`), so pathlib.Path and ResolvedPathT are read as two types; left open by: Type variables renamed consistently: `(a: T) -> T` against `(a: U) -> U`, but not `(a: T, b: U)` against `(a: U, b: U)`; the other reading gives: No mismatch: read through the subclass's type argument, ResolvedPathT is pathlib.Path
  - `FilePath.resolve` (python/cocoindex/connectors/localfs/_common.py:55), signature judge: Form 1 (`-> ResolvedPathT`) has no `bound` item and the check has no `candidates`, so it is compared with the check's own location, the localfs subclass. Its place in the skill (references/resources.md:102) documents the base class `FilePath(Generic[ResolvedPathT])`, and the citations after its fenced block name only resources/file.py (L319, L354, L367, L359); left open by: Compare the declaration with each form the check offers, each by its own reading rules, and report a mismatch for each form that does not match, with its index as `form` (0 is `documented`, 1 the first alternative), its `documented_sig` written as that form and its `difference` tagged against it; the other reading gives: No mismatch: bound to resources/file.py:319, form 1 is compared with line 359, `def resolve(self) -> ResolvedPathT`, and matches it exactly
  - `FilePath.resolve` (python/cocoindex/connectors/localfs/_common.py:55), signature judge: Form 1: the rules cover a type variable renamed, not a base class's type variable written for the concrete type the subclass binds it to, so ResolvedPathT and pathlib.Path are read as two types; left open by: Type variables renamed consistently: `(a: T) -> T` against `(a: U) -> U`, but not `(a: T, b: U)` against `(a: U, b: U)`; the other reading gives: No mismatch: read through the subclass's base `file.FilePath[pathlib.Path]`, ResolvedPathT is pathlib.Path
- **Nested Entry Points:** `python/cocoindex/connectors/amazon_s3/__init__.py` inside `python/cocoindex/__init__.py`: `S3File`, `S3FilePath`, `S3Walker`, `get_object`, `list_objects`, `read`; `python/cocoindex/connectors/azure_blob/__init__.py` inside `python/cocoindex/__init__.py`: `AzureBlobFile`, `AzureBlobFilePath`, `AzureBlobWalker`, `get_blob`, `list_blobs`, `read`; `python/cocoindex/connectors/bigquery/__init__.py` inside `python/cocoindex/__init__.py`: `BigQueryType`, `ColumnDef`, `ConnectionConfig`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/discord/__init__.py` inside `python/cocoindex/__init__.py`: `DiscordApp`, `DiscordAttachment`, `DiscordChannel`, `DiscordChannelInfo`, `DiscordEmbed`, `DiscordMessage`, `DiscordMessageRef`, `DiscordReaction`, `DiscordThread`, `DiscordUser`; `python/cocoindex/connectors/doris/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `DorisConnectionConfig`, `DorisTableTarget`, `DorisType`, `InvertedIndexDef`, `ManagedConnection`, `RetryConfig`, `TableSchema`, `ValueEncoder`, `VectorIndexDef`, `build_vector_search_query`, `connect`, `connect_async`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/falkordb/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ConnectionFactory`, `FalkorType`, `NodeTarget`, `RelationTarget`, `RelationshipTarget`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_node_target`, `declare_relation_target`, `declare_relationship_target`, `declare_table_target`, `mount_node_target`, `mount_relation_target`, `mount_relationship_target`, `mount_table_target`, `node_target`, `relation_target`, `relationship_target`, `table_target`; `python/cocoindex/connectors/google_docs/__init__.py` inside `python/cocoindex/__init__.py`: `BlockEdit`, `DocEdits`, `UserAccount`, `declare_doc`, `read_doc_edits`; `python/cocoindex/connectors/google_drive/__init__.py` inside `python/cocoindex/__init__.py`: `DriveFile`, `DriveFileInfo`, `GoogleDriveSource`, `GoogleDriveSourceSpec`, `SignInError`, `SignInRequiredError`, `UserAccount`, `list_files`; `python/cocoindex/connectors/iggy/__init__.py` inside `python/cocoindex/__init__.py`: `DeletionValueFn`, `IggyTopicTarget`, `IsDeleteFn`, `KeyFn`, `TopicStream`, `declare_iggy_topic_target`, `iggy_topic_target`, `mount_iggy_topic_target`, `topic_as_map`, `topic_as_stream`; `python/cocoindex/connectors/kafka/__init__.py` inside `python/cocoindex/__init__.py`: `DeletionValueFn`, `IsDeleteFn`, `KafkaTopicTarget`, `TopicStream`, `declare_kafka_topic_target`, `kafka_topic_target`, `mount_kafka_topic_target`, `topic_as_map`, `topic_as_stream`; `python/cocoindex/connectors/lancedb/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `LanceAsyncConnection`, `LanceType`, `TableSchema`, `TableTarget`, `ValueEncoder`, `connect`, `connect_async`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/localfs/__init__.py` inside `python/cocoindex/__init__.py`: `DirTarget`, `DirWalker`, `File`, `FilePath`, `declare_dir_target`, `declare_file`, `dir_target`, `mount_dir_target`, `walk_dir`; `python/cocoindex/connectors/neo4j/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ConnectionFactory`, `Neo4jType`, `NodeTarget`, `RelationTarget`, `RelationshipTarget`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_node_target`, `declare_relation_target`, `declare_relationship_target`, `declare_table_target`, `mount_node_target`, `mount_relation_target`, `mount_relationship_target`, `mount_table_target`, `node_target`, `relation_target`, `relationship_target`, `table_target`; `python/cocoindex/connectors/oci_object_storage/__init__.py` inside `python/cocoindex/__init__.py`: `OCIFile`, `OCIFilePath`, `OCIWalker`, `get_object`, `list_objects`, `read`; `python/cocoindex/connectors/postgres/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `PgSourceSpec`, `PgTableSource`, `PgType`, `RowFetcher`, `TableSchema`, `TableTarget`, `ValueEncoder`, `create_pool`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/qdrant/__init__.py` inside `python/cocoindex/__init__.py`: `CollectionSchema`, `CollectionTarget`, `PointStruct`, `QdrantSparseVectorDef`, `QdrantVectorDef`, `collection_target`, `create_client`, `declare_collection_target`, `mount_collection_target`; `python/cocoindex/connectors/snowflake/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ConnectionConfig`, `SnowflakeType`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/sqlite/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ManagedConnection`, `SqliteType`, `TableSchema`, `TableTarget`, `ValueEncoder`, `Vec0TableDef`, `connect`, `declare_table_target`, `managed_connection`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/surrealdb/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ConnectionFactory`, `RelationTarget`, `SurrealType`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_relation_target`, `declare_table_target`, `mount_relation_target`, `mount_table_target`, `relation_target`, `table_target`; `python/cocoindex/connectors/turbopuffer/__init__.py` inside `python/cocoindex/__init__.py`: `AsyncTurbopuffer`, `DistanceMetric`, `NamespaceSchema`, `NamespaceTarget`, `Row`, `VectorDef`, `declare_namespace_target`, `mount_namespace_target`, `namespace_target`; `python/cocoindex/connectors/valkey/__init__.py` inside `python/cocoindex/__init__.py`: `Document`, `FieldDef`, `GlideClient`, `GlideClientConfiguration`, `IndexSchema`, `IndexTarget`, `VectorDef`, `create_client_config`, `declare_index_target`, `index_target`, `mount_index_target`; `python/cocoindex/connectors/zvec/__init__.py` inside `python/cocoindex/__init__.py`: `CollectionSchema`, `CollectionTarget`, `ManagedConnection`, `ValueEncoder`, `ZvecFtsType`, `ZvecType`, `ZvecVectorDef`, `collection_target`, `connect`, `declare_collection_target`, `managed_connection`, `mount_collection_target`
- **Extraction Gaps:** `AlreadyDeclaredError` (not located), `AsyncTurbopuffer` (python/cocoindex/connectors/turbopuffer/__init__.py), `DeadlineExceededError` (python/cocoindex/_internal/deadline.py:15), `DeletionValueFn` (python/cocoindex/connectors/iggy/_target.py:225), `DistanceMetric` (python/cocoindex/connectors/turbopuffer/_target.py:52), `ExceptionHandler` (python/cocoindex/_internal/component_ctx.py:42), `GPU` (python/cocoindex/_internal/runner.py:527), `GPUPool` (not located), `GlideClient` (not located), `GlideClientConfiguration` (not located), `IsDeleteFn` (python/cocoindex/connectors/iggy/_source.py:45), `KeyFn` (python/cocoindex/connectors/iggy/_source.py:46), `LanceAsyncConnection` (not located), `LifespanFn` (python/cocoindex/_internal/environment.py:145), `LogicTracking` (python/cocoindex/_internal/function.py:91), `MaybePendingS` (python/cocoindex/_internal/pending_marker.py:115), `NON_EXISTENCE` (python/cocoindex/_internal/typing.py:64), `PendingTargetStateProvider` (python/cocoindex/_internal/target_state.py:592), `PointStruct` (python/cocoindex/connectors/qdrant/_target.py:45), `ROOT_PATH` (python/cocoindex/_internal/stable_path.py:59), `StableKey` (python/cocoindex/_internal/stable_path.py:9), `Symbol` (python/cocoindex/_internal/stable_path.py:7), `ValueEncoder` (python/cocoindex/connectors/bigquery/_target.py:52), `fn` (python/cocoindex/_internal/function.py:2445)

### Category Scores

| Category | Score |
|----------|-------|
| Export Coverage | 99.56% |
| Signature Accuracy | 99.3% |
| Type Coverage | 100% |

**Notes**

- Provenance line check: source lines not checked for 12 of 543 entries: no definition-line rule for their file or export type
- Split-body Source of `fn`, an open reading: coverage-check-branches.md's Split-Body Sources lets one declaration decide a pair when it has "no overload set". The reading taken is that this means the export's own declaration, `fn = _FunctionDecorator()` (python/cocoindex/_internal/function.py:2445), which is one declaration, so the source settles the pair against SKILL.md:143. The other reading, that the overloads of the `__call__` it is read through count, leaves the pair unsettled and puts its Source at references/component-api.md:237. The gap is High either way.
- `FilePath.resolve`: the skill documents two classes, the localfs `FilePath` at references/connectors-files.md:47 (`-> pathlib.Path`) and its base class at references/resources.md:102 (`-> ResolvedPathT`). Each form equals its own class's declaration (python/cocoindex/connectors/localfs/_common.py:55 and python/cocoindex/resources/file.py:359). The two mismatches come from which declaration each form was compared with, as the Borderline Calls say; they are scored as the rules give them.

## Coherence Analysis

**Mode:** Naive (structural validation only)
**Coherence category:** Not scored (weight redistributed)

### Structural Findings

| # | Type | Severity | Detail | Line |
|---|------|----------|--------|------|

**Structural Issues:** 0

**Open reading (coherence-naive.md §2.5, async/sync consistency):** `connect` and `update` are each documented as a sync function (references/connectors-sql.md:311, references/internals.md:152), and `scripts/locate-export-segments.py` counts 1 and 3 directly awaited calls for them. None of those calls is a call to the export: `await client.connect()` (references/connectors-streams.md:155) is apache_iggy's `IggyClient.connect`, `await app.update()` (references/component-api.md:210 and references/component-api.md:541) is `App.update`, and `await operator.update(...)` (references/live-components.md:164) is `LiveComponentOperator.update`; the skill documents both methods as async. Left open by two sentences: §2.5 says "**sync** and `directlyAwaitedCount` is above 0 → **High severity** finding", while it defines the count over "each call to it in fenced code", and the Gap Severity table's row asks for "a documented async or sync behaviour its example contradicts". The reading taken: a call on another object is no call to the export, so there is no finding. The other reading gives two High `structural` gaps, `connect` and `update`, each of which blocks the hard gate.

### Reference Consistency (split-body)

| # | Reference File | Export | Issue | Other Side | Reference Line | Contradicted Side |
|---|---------------|--------|-------|------------|---------------|-------------------|
| 1 | references/component-api.md | `timeout` | SKILL.md shows timeout(timedelta), a parameter named timedelta, references/component-api.md timeout(duration: timedelta) -> Iterator[None] | SKILL.md:158 | 533 | SKILL.md |
| 2 | references/component-api.md | `fn` | SKILL.md shows coco.fn(memo, memo_key, version, logic_tracking, deps), five positional arguments, references/component-api.md __call__(fn=None, /, *, memo: bool = False, memo_key: MemoKeySpec = None, version: int \| None = None, logic_tracking: LogicTracking = "full", deps: Any = None), which takes them by keyword only | SKILL.md:143 | 237 | SKILL.md |

**Exports Cross-Checked:** 245
**Mismatches Found:** 2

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

**Result:** **FAIL**, not scored: the hard gate blocked this run on 6 Critical or High gap(s), listed first in the Gap Report.

## Gap Report

**Total Gaps:** 176
**Blocking (Critical + High):** 6
**Non-blocking (Medium + Low + Info):** 170

### Remediation Summary

| Severity | Count | Estimated Effort |
|----------|-------|------------------|
| Critical | 4 | signature-mismatch (4): update each documented signature to the one the source defines |
| High | 2 | split-body-mismatch (2): correct the file each Source names so both files document the export alike, or, where the two forms document different declarations, add beside each form the citation and the module or owner its remediation names |
| Medium | 2 | missing-export (1): document each export from its definition in the source; metadata-drift (1): re-run Create Skill or edit the brief's scope, as each remediation says (counts that differ only by `Type::method` entries need no fix, and a hand edit of the counts does not hold) |
| Low | 1 | external-validator (1): apply each SKF Skill Check diagnostic or Tessl Review suggestion to SKILL.md as its remediation says, or make SKF Skill Check run again when it did not run |
| Info | 167 | observation (165): apply each only when you agree, as its remediation says, since it is advisory (a documented extra needs no change); multi-denominator (1): none, since the barrel and the documented surface measure different sets by design; provenance-unverified (1): check by hand which line defines each export, then correct its provenance entry as its remediation says |
| **Total** | **176** | |

### GAP-001: Signature mismatch: timeout (form 1 of 2)

**Severity:** Critical
**Category:** Coverage (signature-mismatch)
**Source:** python/cocoindex/_internal/deadline.py:36
**Export:** timeout

**Issue:** documented `(timedelta)`, source `(duration: timedelta) -> Iterator[None]`: the form's bare parameter list names its one parameter 'timedelta' (the parameter's type); the source names it 'duration' (documented form 1 of 2: `(timedelta)`)

**Remediation:** Update the documented signature of `timeout` from `(timedelta)` to `(duration: timedelta) -> Iterator[None]`, the signature the source defines at `python/cocoindex/_internal/deadline.py:36`.

### GAP-002: Signature mismatch: fn (form 1 of 2)

**Severity:** Critical
**Category:** Coverage (signature-mismatch)
**Source:** python/cocoindex/_internal/function.py:2445
**Export:** fn

**Issue:** documented `coco.fn(memo, memo_key, version, logic_tracking, deps)`, source `(fn: Callable[P, R_co] | None = None, /, *, memo: bool = False, memo_key: MemoKeySpec = None, batching: bool = False, max_batch_size: int | None = None, max_in_flight: int | None = None, rate_limiter: RateLimiterSpec = None, runner: Runner | None = None, version: int | None = None, logic_tracking: LogicTracking = "full", deps: Any = None) -> Any`: the form is a call written in a description cell, so its five names are arguments at positions 1 to 5, but `_FunctionDecorator.__call__` (implementation at L2210, overloads at L2194, L2205 and L2209) takes at most one positional argument, `fn`, and no `*args`; `memo`, `memo_key`, `version`, `logic_tracking` and `deps` are keyword-only, so the arguments at positions 2 to 5 do not exist (documented form 1 of 2: `coco.fn(memo, memo_key, version, logic_tracking, deps)`)

**Remediation:** Update the documented signature of `fn` from `coco.fn(memo, memo_key, version, logic_tracking, deps)` to `(fn: Callable[P, R_co] | None = None, /, *, memo: bool = False, memo_key: MemoKeySpec = None, batching: bool = False, max_batch_size: int | None = None, max_in_flight: int | None = None, rate_limiter: RateLimiterSpec = None, runner: Runner | None = None, version: int | None = None, logic_tracking: LogicTracking = "full", deps: Any = None) -> Any`, the signature the source defines at `python/cocoindex/_internal/function.py:2445`.

### GAP-003: Signature mismatch: FilePath.resolve (form 2 of 2)

**Severity:** Critical
**Category:** Coverage (signature-mismatch)
**Source:** python/cocoindex/connectors/localfs/_common.py:55
**Export:** FilePath.resolve

**Issue:** documented `() -> ResolvedPathT`, source `() -> pathlib.Path`: return type differs from the check's declaration: localfs FilePath.resolve is annotated pathlib.Path, the form writes the type variable ResolvedPathT (documented form 2 of 2: `() -> ResolvedPathT`)

**Remediation:** Update the documented signature of `FilePath.resolve` from `() -> ResolvedPathT` to `() -> pathlib.Path`, the signature the source defines at `python/cocoindex/connectors/localfs/_common.py:55`.

### GAP-004: Signature mismatch: FilePath.resolve (form 1 of 2)

**Severity:** Critical
**Category:** Coverage (signature-mismatch)
**Source:** python/cocoindex/resources/file.py:359
**Export:** FilePath.resolve

**Issue:** documented `() -> pathlib.Path`, source `() -> ResolvedPathT`: return type differs from the bound declaration: the base class's abstract resolve is annotated with the type variable ResolvedPathT, the form writes pathlib.Path (documented form 1 of 2: `() -> pathlib.Path`)

**Remediation:** Update the documented signature of `FilePath.resolve` from `() -> pathlib.Path` to `() -> ResolvedPathT`, the signature the source defines at `python/cocoindex/resources/file.py:359`.

### GAP-174: Split-body mismatch: timeout (references/component-api.md)

**Severity:** High
**Category:** Coherence (split-body-mismatch)
**Source:** SKILL.md:158
**Export:** timeout

**Issue:** SKILL.md shows timeout(timedelta), a parameter named timedelta, references/component-api.md timeout(duration: timedelta) -> Iterator[None]

**Remediation:** Edit SKILL.md:158: write the parameter's name, `timeout(duration)` or `timeout(duration: timedelta)`, in place of `timeout(timedelta)`, taking the form of references/component-api.md:533. The source agrees with that form and not with SKILL.md's: python/cocoindex/_internal/deadline.py:36 declares `def timeout(duration: timedelta) -> Iterator[None]`.

### GAP-175: Split-body mismatch: fn (references/component-api.md)

**Severity:** High
**Category:** Coherence (split-body-mismatch)
**Source:** SKILL.md:143
**Export:** fn

**Issue:** SKILL.md shows coco.fn(memo, memo_key, version, logic_tracking, deps), five positional arguments, references/component-api.md __call__(fn=None, /, *, memo: bool = False, memo_key: MemoKeySpec = None, version: int | None = None, logic_tracking: LogicTracking = "full", deps: Any = None), which takes them by keyword only

**Remediation:** Edit SKILL.md:143: write the five options as keywords, such as `@coco.fn(memo=..., memo_key=..., version=..., logic_tracking=..., deps=...)`, taking the form of references/component-api.md:237, where only `fn` is positional. The source agrees with that form and not with SKILL.md's: python/cocoindex/_internal/function.py:2445 declares `fn = _FunctionDecorator()`, whose `__call__` (the implementation at python/cocoindex/_internal/function.py:2210) takes every option after a bare `*`.

### GAP-005: Missing export: logic_tracked

**Severity:** Medium
**Category:** Coverage (missing-export)
**Source:** python/cocoindex/_internal/logic_propagated_to_callers.py:211
**Export:** logic_tracked

**Issue:** `logic_tracked` is on the source API surface, and SKILL.md and references/ do not document it

**Remediation:** Document `logic_tracked` in SKILL.md: read its definition at `python/cocoindex/_internal/logic_propagated_to_callers.py:211` and add its signature, its purpose and a usage example.

### GAP-171: metadata drift: barrel export counts diverge

**Severity:** Medium
**Category:** Coverage (metadata-drift)
**Source:** skills/oms-cocoindex/1.4.0/oms-cocoindex/metadata.json

**Issue:** stats.exports_public_api=234, exports[].length=412 → 43% drift

**Remediation:** Re-run Create Skill, which rebuilds `exports[]` and `stats.exports_public_api` in `skills/oms-cocoindex/1.4.0/oms-cocoindex/metadata.json` from the source. Update Skill does not repair this drift: each time it writes the skill it recounts `stats.exports_public_api` from the source and keeps `exports[]`, adding or dropping only the names its provenance map changes, so a metadata patch does not hold.

### GAP-176: SKF Skill Check: links.local_markdown_resolves

**Severity:** Low
**Category:** External (external-validator)
**Source:** SKILL.md:150

**Issue:** broken local link: key, *, detect_change=False

**Remediation:** Create the file at key, *, detect_change=False or fix the link path.

### GAP-006: Documented extra: AnyCallable

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:89
**Export:** AnyCallable

**Issue:** `references/live-components.md:35` documents `AnyCallable`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `AnyCallable` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:89` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-007: Documented extra: AppSpecifier

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:166
**Export:** AppSpecifier

**Issue:** `references/internals.md:147` documents `AppSpecifier`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `AppSpecifier` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:166` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-008: Documented extra: AsyncCallable

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:88
**Export:** AsyncCallable

**Issue:** `references/component-api.md:68` documents `AsyncCallable`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `AsyncCallable` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:88` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-009: Documented extra: AsyncFunction

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:1391
**Export:** AsyncFunction

**Issue:** `references/internals.md:75` documents `AsyncFunction`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `AsyncFunction` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:1391` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-010: Documented extra: AsyncTargetActionSinkFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/target_state.py:164
**Export:** AsyncTargetActionSinkFn

**Issue:** `references/target-state.md:72` documents `AsyncTargetActionSinkFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `AsyncTargetActionSinkFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/target_state.py:164` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-011: Documented extra: AsyncTargetActionSinkWithChildrenFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/target_state.py:203
**Export:** AsyncTargetActionSinkWithChildrenFn

**Issue:** `references/target-state.md:194` documents `AsyncTargetActionSinkWithChildrenFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `AsyncTargetActionSinkWithChildrenFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/target_state.py:203` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-012: Documented extra: BatchItemFailure

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/batching.py:69
**Export:** BatchItemFailure

**Issue:** `references/internals.md:9` documents `BatchItemFailure`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `BatchItemFailure` is a documented extra, a name the source still declares at `python/cocoindex/_internal/batching.py:69` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-013: Documented extra: CanonicalSide

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:35
**Export:** CanonicalSide

**Issue:** `references/ops.md:308` documents `CanonicalSide`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CanonicalSide` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:35` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-014: Documented extra: ChildHandlerFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/target_state.py:213
**Export:** ChildHandlerFn

**Issue:** `references/target-state.md:72` documents `ChildHandlerFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ChildHandlerFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/target_state.py:213` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-015: Documented extra: Chunk

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/chunk.py:26
**Export:** Chunk

**Issue:** `references/resources.md:23` documents `Chunk`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Chunk` is a documented extra, a name the source still declares at `python/cocoindex/resources/chunk.py:26` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-016: Documented extra: CodeMatch

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:95
**Export:** CodeMatch

**Issue:** `references/ops.md:106` documents `CodeMatch`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CodeMatch` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:95` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-017: Documented extra: CodePattern

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:115
**Export:** CodePattern

**Issue:** `references/ops.md:106` documents `CodePattern`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CodePattern` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:115` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-018: Documented extra: CodeSource

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:30
**Export:** CodeSource

**Issue:** `references/internals.md:165` documents `CodeSource`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CodeSource` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:30` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-019: Documented extra: CustomLanguageConfig

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/text.py:88
**Export:** CustomLanguageConfig

**Issue:** `references/ops.md:90` documents `CustomLanguageConfig`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CustomLanguageConfig` is a documented extra, a name the source still declares at `python/cocoindex/ops/text.py:88` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-020: Documented extra: DataDepValidation

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:259
**Export:** DataDepValidation

**Issue:** `references/internals.md:31` documents `DataDepValidation`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DataDepValidation` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:259` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-021: Documented extra: DataDepValidator

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:42
**Export:** DataDepValidator

**Issue:** `references/memoization.md:106` documents `DataDepValidator`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DataDepValidator` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:42` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-022: Documented extra: DeadlineContext

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:17
**Export:** DeadlineContext

**Issue:** `references/internals.md:39` documents `DeadlineContext`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DeadlineContext` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:17` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-023: Documented extra: DeserializationError

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:382
**Export:** DeserializationError

**Issue:** `references/internals.md:106` documents `DeserializationError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DeserializationError` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:382` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-024: Documented extra: DeserializeFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:386
**Export:** DeserializeFn

**Issue:** `references/internals.md:79` documents `DeserializeFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DeserializeFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:386` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-025: Documented extra: DisplayMode

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/update_stats.py:34
**Export:** DisplayMode

**Issue:** `references/internals.md:139` documents `DisplayMode`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DisplayMode` is a documented extra, a name the source still declares at `python/cocoindex/_internal/update_stats.py:34` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-026: Documented extra: DorisConnectionError

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/doris/_target.py:140
**Export:** DorisConnectionError

**Issue:** `references/connectors-sql.md:454` documents `DorisConnectionError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DorisConnectionError` is a documented extra, a name the source still declares at `python/cocoindex/connectors/doris/_target.py:140` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-027: Documented extra: DorisError

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/doris/_target.py:136
**Export:** DorisError

**Issue:** `references/connectors-sql.md:453` documents `DorisError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DorisError` is a documented extra, a name the source still declares at `python/cocoindex/connectors/doris/_target.py:136` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-028: Documented extra: DorisSchemaError

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/doris/_target.py:170
**Export:** DorisSchemaError

**Issue:** `references/connectors-sql.md:457` documents `DorisSchemaError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DorisSchemaError` is a documented extra, a name the source still declares at `python/cocoindex/connectors/doris/_target.py:170` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-029: Documented extra: DorisStreamLoadError

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/doris/_target.py:154
**Export:** DorisStreamLoadError

**Issue:** `references/connectors-sql.md:456` documents `DorisStreamLoadError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DorisStreamLoadError` is a documented extra, a name the source still declares at `python/cocoindex/connectors/doris/_target.py:154` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-030: Documented extra: DriveFilePath

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_drive/_source.py:37
**Export:** DriveFilePath

**Issue:** `references/connectors-files.md:646` documents `DriveFilePath`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DriveFilePath` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_drive/_source.py:37` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-031: Documented extra: Embedder

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/embedder.py:15
**Export:** Embedder

**Issue:** `references/resources.md:183` documents `Embedder`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Embedder` is a documented extra, a name the source still declares at `python/cocoindex/resources/embedder.py:15` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-032: Documented extra: EmptyContextThreadPoolExecutor

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/runner.py:385
**Export:** EmptyContextThreadPoolExecutor

**Issue:** `references/internals.md:101` documents `EmptyContextThreadPoolExecutor`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `EmptyContextThreadPoolExecutor` is a documented extra, a name the source still declares at `python/cocoindex/_internal/runner.py:385` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-033: Documented extra: EnvironmentInfo

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:159
**Export:** EnvironmentInfo

**Issue:** `references/component-api.md:140` documents `EnvironmentInfo`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `EnvironmentInfo` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:159` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-034: Documented extra: ExceptionHandlerChain

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/component_ctx.py:48
**Export:** ExceptionHandlerChain

**Issue:** `references/internals.md:16` documents `ExceptionHandlerChain`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ExceptionHandlerChain` is a documented extra, a name the source still declares at `python/cocoindex/_internal/component_ctx.py:48` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-035: Documented extra: ExistingCanonicalPolicy

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:57
**Export:** ExistingCanonicalPolicy

**Issue:** `references/ops.md:308` documents `ExistingCanonicalPolicy`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ExistingCanonicalPolicy` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:57` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-036: Documented extra: FileLike

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:56
**Export:** FileLike

**Issue:** `references/resources.md:41` documents `FileLike`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `FileLike` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:56` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-037: Documented extra: FileMatch

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:179
**Export:** FileMatch

**Issue:** `references/ops.md:106` documents `FileMatch`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `FileMatch` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:179` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-038: Documented extra: FileMetadata

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:39
**Export:** FileMetadata

**Issue:** `references/resources.md:31` documents `FileMetadata`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `FileMetadata` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:39` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-039: Documented extra: FilePathMatcher

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:207
**Export:** FilePathMatcher

**Issue:** `references/resources.md:67` documents `FilePathMatcher`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `FilePathMatcher` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:207` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-040: Documented extra: Fingerprintable

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/typing.py:16
**Export:** Fingerprintable

**Issue:** `references/internals.md:133` documents `Fingerprintable`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Fingerprintable` is a documented extra, a name the source still declares at `python/cocoindex/_internal/typing.py:16` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-041: Documented extra: Found

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_target.py:235
**Export:** Found

**Issue:** `references/connectors-files.md:774` documents `Found`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Found` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:235` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-042: Documented extra: Function

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:166
**Export:** Function

**Issue:** `references/internals.md:72` documents `Function`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Function` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:166` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-043: Documented extra: IdGenerator

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/id.py:89
**Export:** IdGenerator

**Issue:** `references/resources.md:113` documents `IdGenerator`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `IdGenerator` is a documented extra, a name the source still declares at `python/cocoindex/resources/id.py:89` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-044: Documented extra: LazyEnvironment

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:325
**Export:** LazyEnvironment

**Issue:** `references/component-api.md:22` documents `LazyEnvironment`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LazyEnvironment` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:325` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-045: Documented extra: LegacyAsyncTargetActionSinkFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/target_state.py:185
**Export:** LegacyAsyncTargetActionSinkFn

**Issue:** `references/target-state.md:193` documents `LegacyAsyncTargetActionSinkFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LegacyAsyncTargetActionSinkFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/target_state.py:185` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-046: Documented extra: LegacyTargetActionSinkFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/target_state.py:172
**Export:** LegacyTargetActionSinkFn

**Issue:** `references/internals.md:126` documents `LegacyTargetActionSinkFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LegacyTargetActionSinkFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/target_state.py:172` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-047: Documented extra: LiteLLMEmbedder

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/litellm.py:344
**Export:** LiteLLMEmbedder

**Issue:** `references/ops.md:204` documents `LiteLLMEmbedder`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiteLLMEmbedder` is a documented extra, a name the source still declares at `python/cocoindex/ops/litellm.py:344` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-048: Documented extra: LiteLLMTranscriber

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/litellm.py:612
**Export:** LiteLLMTranscriber

**Issue:** `references/ops.md:236` documents `LiteLLMTranscriber`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiteLLMTranscriber` is a documented extra, a name the source still declares at `python/cocoindex/ops/litellm.py:612` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-049: Documented extra: LiveMap

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/live_map.py:231
**Export:** LiveMap

**Issue:** `SKILL.md:174` documents `LiveMap`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiveMap` is a documented extra, a name the source still declares at `python/cocoindex/resources/live_map.py:231` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-050: Documented extra: LiveStream

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/live_component.py:164
**Export:** LiveStream

**Issue:** `references/live-components.md:107` documents `LiveStream`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiveStream` is a documented extra, a name the source still declares at `python/cocoindex/_internal/live_component.py:164` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-051: Documented extra: LiveStreamSubscriber

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/live_component.py:180
**Export:** LiveStreamSubscriber

**Issue:** `references/connectors-streams.md:80` documents `LiveStreamSubscriber`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiveStreamSubscriber` is a documented extra, a name the source still declares at `python/cocoindex/_internal/live_component.py:180` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-052: Documented extra: LlmPairResolver

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/llm_resolver.py:56
**Export:** LlmPairResolver

**Issue:** `references/ops.md:315` documents `LlmPairResolver`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LlmPairResolver` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/llm_resolver.py:56` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-053: Documented extra: ManagedBy

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectorkits/target.py:10
**Export:** ManagedBy

**Issue:** `references/connectors-graph.md:104` documents `ManagedBy`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ManagedBy` is a documented extra, a name the source still declares at `python/cocoindex/connectorkits/target.py:10` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-054: Documented extra: MatchAllFilePathMatcher

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:217
**Export:** MatchAllFilePathMatcher

**Issue:** `references/resources.md:29` documents `MatchAllFilePathMatcher`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MatchAllFilePathMatcher` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:217` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-055: Documented extra: MemoKeySpec

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:99
**Export:** MemoKeySpec

**Issue:** `references/component-api.md:246` documents `MemoKeySpec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MemoKeySpec` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:99` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-056: Documented extra: MemoKeyTransform

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:98
**Export:** MemoKeyTransform

**Issue:** `references/internals.md:69` documents `MemoKeyTransform`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MemoKeyTransform` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:98` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-057: Documented extra: MountKind

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/component_ctx.py:56
**Export:** MountKind

**Issue:** `references/component-api.md:487` documents `MountKind`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MountKind` is a documented extra, a name the source still declares at `python/cocoindex/_internal/component_ctx.py:56` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-058: Documented extra: MultiVectorSchema

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:49
**Export:** MultiVectorSchema

**Issue:** `references/connectors-vector.md:67` documents `MultiVectorSchema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MultiVectorSchema` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:49` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-059: Documented extra: MultiVectorSchemaProvider

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:43
**Export:** MultiVectorSchemaProvider

**Issue:** `references/connectors-vector.md:67` documents `MultiVectorSchemaProvider`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MultiVectorSchemaProvider` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:43` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-060: Documented extra: NotSetType

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/typing.py:31
**Export:** NotSetType

**Issue:** `references/internals.md:134` documents `NotSetType`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `NotSetType` is a documented extra, a name the source still declares at `python/cocoindex/_internal/typing.py:31` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-061: Documented extra: PairDecision

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:46
**Export:** PairDecision

**Issue:** `references/ops.md:308` documents `PairDecision`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PairDecision` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:46` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-062: Documented extra: PairResolver

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:101
**Export:** PairResolver

**Issue:** `references/ops.md:308` documents `PairResolver`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PairResolver` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:101` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-063: Documented extra: PatternFilePathMatcher

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:229
**Export:** PatternFilePathMatcher

**Issue:** `references/connectors-files.md:86` documents `PatternFilePathMatcher`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PatternFilePathMatcher` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:229` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-064: Documented extra: PreparedMemoKeySpec

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:113
**Export:** PreparedMemoKeySpec

**Issue:** `references/internals.md:71` documents `PreparedMemoKeySpec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PreparedMemoKeySpec` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:113` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-065: Documented extra: QueryParam

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/bigquery/_target.py:96
**Export:** QueryParam

**Issue:** `references/connectors-sql.md:571` documents `QueryParam`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `QueryParam` is a documented extra, a name the source still declares at `python/cocoindex/connectors/bigquery/_target.py:96` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-066: Documented extra: RateLimiter

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/rate_limit.py:11
**Export:** RateLimiter

**Issue:** `SKILL.md:174` documents `RateLimiter`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RateLimiter` is a documented extra, a name the source still declares at `python/cocoindex/resources/rate_limit.py:11` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-067: Documented extra: RateLimiterSpec

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:95
**Export:** RateLimiterSpec

**Issue:** `references/component-api.md:246` documents `RateLimiterSpec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RateLimiterSpec` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:95` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-068: Documented extra: ReadyAwaitable

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/live_component.py:138
**Export:** ReadyAwaitable

**Issue:** `references/connectors-streams.md:80` documents `ReadyAwaitable`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ReadyAwaitable` is a documented extra, a name the source still declares at `python/cocoindex/_internal/live_component.py:138` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-069: Documented extra: RecursiveSplitter

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/text.py:121
**Export:** RecursiveSplitter

**Issue:** `references/ops.md:60` documents `RecursiveSplitter`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RecursiveSplitter` is a documented extra, a name the source still declares at `python/cocoindex/ops/text.py:121` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-070: Documented extra: RefreshedDataDep

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:245
**Export:** RefreshedDataDep

**Issue:** `references/internals.md:30` documents `RefreshedDataDep`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RefreshedDataDep` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:245` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-071: Documented extra: ResolutionEvent

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:70
**Export:** ResolutionEvent

**Issue:** `references/ops.md:308` documents `ResolutionEvent`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ResolutionEvent` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:70` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-072: Documented extra: ResolvedEntities

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:125
**Export:** ResolvedEntities

**Issue:** `references/ops.md:308` documents `ResolvedEntities`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ResolvedEntities` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:125` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-073: Documented extra: RetryOn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:32
**Export:** RetryOn

**Issue:** `references/internals.md:40` documents `RetryOn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RetryOn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:32` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-074: Documented extra: SentenceTransformerEmbedder

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/sentence_transformers.py:53
**Export:** SentenceTransformerEmbedder

**Issue:** `SKILL.md:125` documents `SentenceTransformerEmbedder`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SentenceTransformerEmbedder` is a documented extra, a name the source still declares at `python/cocoindex/ops/sentence_transformers.py:53` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-075: Documented extra: SeparatorSplitter

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/text.py:40
**Export:** SeparatorSplitter

**Issue:** `references/ops.md:36` documents `SeparatorSplitter`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SeparatorSplitter` is a documented extra, a name the source still declares at `python/cocoindex/ops/text.py:40` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-076: Documented extra: SourceView

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/view.py:47
**Export:** SourceView

**Issue:** `references/ops.md:153` documents `SourceView`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SourceView` is a documented extra, a name the source still declares at `python/cocoindex/resources/view.py:47` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-077: Documented extra: Stamp

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_target.py:219
**Export:** Stamp

**Issue:** `references/connectors-files.md:773` documents `Stamp`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Stamp` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:219` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-078: Documented extra: StateFnEntry

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/memo_fingerprint.py:44
**Export:** StateFnEntry

**Issue:** `references/internals.md:91` documents `StateFnEntry`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `StateFnEntry` is a documented extra, a name the source still declares at `python/cocoindex/_internal/memo_fingerprint.py:44` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-079: Documented extra: StateMethodsResult

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:176
**Export:** StateMethodsResult

**Issue:** `references/internals.md:73` documents `StateMethodsResult`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `StateMethodsResult` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:176` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-080: Documented extra: StoredDataDep

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:233
**Export:** StoredDataDep

**Issue:** `references/internals.md:29` documents `StoredDataDep`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `StoredDataDep` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:233` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-081: Documented extra: SyncFunction

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:886
**Export:** SyncFunction

**Issue:** `references/internals.md:74` documents `SyncFunction`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SyncFunction` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:886` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-082: Documented extra: TargetActionSinkFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/target_state.py:156
**Export:** TargetActionSinkFn

**Issue:** `references/target-state.md:72` documents `TargetActionSinkFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TargetActionSinkFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/target_state.py:156` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-083: Documented extra: TargetActionSinkWithChildrenFn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/target_state.py:193
**Export:** TargetActionSinkWithChildrenFn

**Issue:** `references/target-state.md:194` documents `TargetActionSinkWithChildrenFn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TargetActionSinkWithChildrenFn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/target_state.py:193` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-084: Documented extra: TextPosition

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/chunk.py:9
**Export:** TextPosition

**Issue:** `references/resources.md:23` documents `TextPosition`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TextPosition` is a documented extra, a name the source still declares at `python/cocoindex/resources/chunk.py:9` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-085: Documented extra: UuidGenerator

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/id.py:152
**Export:** UuidGenerator

**Issue:** `references/resources.md:113` documents `UuidGenerator`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `UuidGenerator` is a documented extra, a name the source still declares at `python/cocoindex/resources/id.py:152` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-086: Documented extra: VectorSchema

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:23
**Export:** VectorSchema

**Issue:** `references/connectors-sql.md:73` documents `VectorSchema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `VectorSchema` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:23` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-087: Documented extra: VectorSchemaProvider

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:17
**Export:** VectorSchemaProvider

**Issue:** `references/connectors-graph.md:88` documents `VectorSchemaProvider`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `VectorSchemaProvider` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:17` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-088: Documented extra: ViewSegment

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/view.py:15
**Export:** ViewSegment

**Issue:** `references/resources.md:249` documents `ViewSegment`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ViewSegment` is a documented extra, a name the source still declares at `python/cocoindex/resources/view.py:15` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-089: Documented extra: _ContainerClient

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/azure_blob/_source.py:55
**Export:** _ContainerClient

**Issue:** `references/connectors-files.md:360` documents `_ContainerClient`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `_ContainerClient` is a documented extra, a name the source still declares at `python/cocoindex/connectors/azure_blob/_source.py:55` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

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

**Issue:** `references/connectors-files.md:772` documents `declared_fingerprint`, which the enumerated source API surface lacks and the source still declares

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

**Issue:** `references/connectors-files.md:652` documents `default_token_path`, which the enumerated source API surface lacks and the source still declares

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

**Issue:** `references/connectors-files.md:769` documents `doc_url`, which the enumerated source API surface lacks and the source still declares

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

**Issue:** `references/resources.md:113` documents `generate_id`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `generate_id` is a documented extra, a name the source still declares at `python/cocoindex/resources/id.py:31` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-118: Documented extra: generate_uuid

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/id.py:61
**Export:** generate_uuid

**Issue:** `references/resources.md:113` documents `generate_uuid`, which the enumerated source API surface lacks and the source still declares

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

**Issue:** `references/resources.md:169` documents `get_multi_vector_schema`, which the enumerated source API surface lacks and the source still declares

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

**Issue:** `references/resources.md:169` documents `get_vector_schema`, which the enumerated source API surface lacks and the source still declares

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

**Issue:** `references/connectors-files.md:653` documents `has_browser`, which the enumerated source API surface lacks and the source still declares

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

**Issue:** `references/resources.md:131` documents `next_id`, which the enumerated source API surface lacks and the source still declares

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

**Issue:** `references/connectors-files.md:765` documents `read_back`, which the enumerated source API surface lacks and the source still declares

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

**Issue:** `references/connectors-files.md:771` documents `short`, which the enumerated source API surface lacks and the source still declares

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

**Issue:** `references/connectors-files.md:770` documents `tag_of`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `tag_of` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:97` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-161: Documented extra: to_file_path

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/localfs/_common.py:69
**Export:** to_file_path

**Issue:** `references/connectors-files.md:144` documents `to_file_path`, which the enumerated source API surface lacks and the source still declares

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

**Discovery Test:** not run: the hard gate blocked the run

## Claim Checks (advisory)

Deterministic checks of the package against itself: no model ran and nothing was fetched. They are advice: no finding here changes the score, the verdict, the hard gate or the exit code, and none is in the Gap Report.

- **Checked:** package disagrees with itself (tier count, item total, T2 annotations, list count, corrected count); doc provenance not pinned (moving branch in doc_sources, moving branch in a citation, unversioned docs page); history stated as present (older version stated as current, contradicted by a later note)
- **Findings:** package disagrees with itself 0, doc provenance not pinned 0, history stated as present 0

No claim-check findings.
