---
workflowType: 'test-skill'
skillName: 'oms-cocoindex'
skillDir: 'skills/oms-cocoindex/1.4.0/oms-cocoindex'
runId: '20261220T042302Z-f601e134'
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
testDate: '2026-12-20T04:23:02Z'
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

**Mode Rationale:** `metadata.json` records `skill_type: single`, so this is an individual skill: naive mode (API-surface coverage, structural coherence only).

**Analysis Plan:**
- Coverage Check: the documented inventory against the public API surface ast-grep reads from the source at the pinned commit `e64f3d6` (State 1, local source), with each documented signature compared with its declaration and the documentation errors the Deep tier adds.
- Coherence Check: structural only (references, internal consistency); no coherence category is scored in naive mode.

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
| `App` | class | yes | yes | python/cocoindex/_internal/app.py:218 | PASS |
| `AppConfig` | class | yes | yes | python/cocoindex/_internal/app.py:212 | PASS |
| `AsyncTurbopuffer` | - | yes | yes | python/cocoindex/connectors/turbopuffer/__init__.py | PASS |
| `AzureBlobFile` | class | yes | yes | python/cocoindex/connectors/azure_blob/_source.py:177 | PASS |
| `AzureBlobFilePath` | class | yes | yes | python/cocoindex/connectors/azure_blob/_source.py:128 | PASS |
| `AzureBlobWalker` | class | yes | yes | python/cocoindex/connectors/azure_blob/_source.py:247 | PASS |
| `BigQueryType` | class | yes | yes | python/cocoindex/connectors/bigquery/_target.py:67 | PASS |
| `BlockEdit` | class | yes | - | python/cocoindex/connectors/google_docs/_reader.py:51 | PASS |
| `CanonicalSide` | - | yes | - | - | WARN |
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
| `ConnectionConfig` | class | yes | - | python/cocoindex/connectors/bigquery/_target.py:59 | PASS |
| `ConnectionFactory` | class | yes | yes | python/cocoindex/connectors/falkordb/_target.py:106 | PASS |
| `ContextKey` | class | yes | yes | python/cocoindex/_internal/context_keys.py:99 | PASS |
| `ContextProvider` | class | yes | - | python/cocoindex/_internal/context_keys.py:124 | PASS |
| `CustomLanguageConfig` | - | yes | yes | - | WARN |
| `DataDep` | class | yes | yes | python/cocoindex/_internal/data_dep.py:66 | PASS |
| `DeadlineExceededError` | type | yes | - | python/cocoindex/_internal/deadline.py:15 | PASS |
| `DeletionValueFn` | type | yes | - | python/cocoindex/connectors/iggy/_target.py:225 | PASS |
| `DirTarget` | class | yes | yes | python/cocoindex/connectors/localfs/_target.py:404 | PASS |
| `DirWalker` | class | yes | yes | python/cocoindex/connectors/localfs/_source.py:75 | PASS |
| `DiscordApp` | class | yes | - | python/cocoindex/connectors/discord/_source.py:288 | PASS |
| `DiscordAttachment` | class | yes | - | python/cocoindex/connectors/discord/_source.py:738 | PASS |
| `DiscordChannel` | class | yes | yes | python/cocoindex/connectors/discord/_source.py:1380 | PASS |
| `DiscordChannelInfo` | class | yes | - | python/cocoindex/connectors/discord/_source.py:370 | PASS |
| `DiscordEmbed` | class | yes | - | python/cocoindex/connectors/discord/_source.py:770 | PASS |
| `DiscordMessage` | class | yes | - | python/cocoindex/connectors/discord/_source.py:796 | PASS |
| `DiscordMessageRef` | class | yes | - | python/cocoindex/connectors/discord/_source.py:786 | PASS |
| `DiscordReaction` | class | yes | - | python/cocoindex/connectors/discord/_source.py:758 | PASS |
| `DiscordThread` | class | yes | - | python/cocoindex/connectors/discord/_source.py:1108 | PASS |
| `DiscordUser` | class | yes | - | python/cocoindex/connectors/discord/_source.py:725 | PASS |
| `DistanceMetric` | type | yes | - | python/cocoindex/connectors/turbopuffer/_target.py:52 | PASS |
| `DocEdits` | class | yes | - | python/cocoindex/connectors/google_docs/_reader.py:72 | PASS |
| `Document` | class | yes | - | python/cocoindex/connectors/valkey/_target.py:183 | PASS |
| `DorisConnectionConfig` | class | yes | - | python/cocoindex/connectors/doris/_target.py:438 | PASS |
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
| `Environment` | class | yes | yes | python/cocoindex/_internal/environment.py:210 | PASS |
| `EnvironmentBuilder` | class | yes | yes | python/cocoindex/_internal/environment.py:114 | PASS |
| `ExceptionContext` | class | yes | - | python/cocoindex/_internal/component_ctx.py:62 | PASS |
| `ExceptionHandler` | type | yes | - | python/cocoindex/_internal/component_ctx.py:42 | PASS |
| `ExistingCanonicalPolicy` | - | yes | - | - | WARN |
| `FalkorType` | class | yes | yes | python/cocoindex/connectors/falkordb/_target.py:204 | PASS |
| `FieldDef` | class | yes | - | python/cocoindex/connectors/valkey/_target.py:83 | PASS |
| `File` | class | yes | yes | python/cocoindex/connectors/localfs/_source.py:35 | PASS |
| `FileLike` | - | yes | yes | - | WARN |
| `FileMatch` | - | yes | - | - | WARN |
| `FileMetadata` | - | yes | - | - | WARN |
| `FilePath` | class | yes | yes | python/cocoindex/connectors/localfs/_common.py:12 | PASS |
| `FilePathMatcher` | - | yes | - | - | WARN |
| `Found` | - | yes | - | - | WARN |
| `GPU` | const | yes | yes | python/cocoindex/_internal/runner.py:527 | PASS |
| `GPURunner` | class | yes | yes | python/cocoindex/_internal/runner.py:405 | PASS |
| `GoogleDriveSource` | class | yes | yes | python/cocoindex/connectors/google_drive/_source.py:317 | PASS |
| `GoogleDriveSourceSpec` | class | yes | - | python/cocoindex/connectors/google_drive/_source.py:184 | PASS |
| `IdGenerator` | - | yes | yes | - | WARN |
| `IggyTopicTarget` | class | yes | yes | python/cocoindex/connectors/iggy/_target.py:228 | PASS |
| `IndexSchema` | class | yes | yes | python/cocoindex/connectors/valkey/_target.py:124 | PASS |
| `IndexTarget` | class | yes | - | python/cocoindex/connectors/valkey/_target.py:628 | PASS |
| `InvertedIndexDef` | class | yes | - | python/cocoindex/connectors/doris/_target.py:747 | PASS |
| `IsDeleteFn` | type | yes | - | python/cocoindex/connectors/iggy/_source.py:45 | PASS |
| `KafkaTopicTarget` | class | yes | yes | python/cocoindex/connectors/kafka/_target.py:231 | PASS |
| `KeyFn` | type | no | - | python/cocoindex/connectors/iggy/_source.py:46 | WARN |
| `LanceType` | class | yes | yes | python/cocoindex/connectors/lancedb/_target.py:83 | PASS |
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
| `MemoStateOutcome` | class | yes | - | python/cocoindex/_internal/typing.py:71 | PASS |
| `MultiVectorSchema` | - | yes | yes | - | WARN |
| `MultiVectorSchemaProvider` | - | yes | - | - | WARN |
| `NON_EXISTENCE` | const | yes | - | python/cocoindex/_internal/typing.py:64 | PASS |
| `NamespaceSchema` | class | yes | yes | python/cocoindex/connectors/turbopuffer/_target.py:101 | PASS |
| `NamespaceTarget` | class | yes | - | python/cocoindex/connectors/turbopuffer/_target.py:479 | PASS |
| `Neo4jType` | class | yes | yes | python/cocoindex/connectors/neo4j/_target.py:274 | PASS |
| `NodeTarget` | class | yes | - | python/cocoindex/connectors/falkordb/_target.py:1392 | PASS |
| `NonExistenceType` | class | yes | yes | python/cocoindex/_internal/typing.py:51 | PASS |
| `NotMemoKeyable` | class | yes | - | python/cocoindex/_internal/memo_fingerprint.py:336 | PASS |
| `OCIFile` | class | yes | yes | python/cocoindex/connectors/oci_object_storage/_source.py:144 | PASS |
| `OCIFilePath` | class | yes | yes | python/cocoindex/connectors/oci_object_storage/_source.py:91 | PASS |
| `OCIWalker` | class | yes | yes | python/cocoindex/connectors/oci_object_storage/_source.py:258 | PASS |
| `ObjectStoreFilePath` | - | yes | - | - | WARN |
| `PairDecision` | - | yes | - | - | WARN |
| `PairResolver` | - | yes | - | - | WARN |
| `PatternFilePathMatcher` | - | yes | yes | - | WARN |
| `PendingS` | class | yes | - | python/cocoindex/_internal/pending_marker.py:74 | PASS |
| `PendingTargetStateProvider` | type | yes | - | python/cocoindex/_internal/target_state.py:592 | PASS |
| `PgSourceSpec` | class | yes | - | python/cocoindex/connectors/postgres/_source.py:72 | PASS |
| `PgTableSource` | class | yes | yes | python/cocoindex/connectors/postgres/_source.py:156 | PASS |
| `PgType` | class | yes | yes | python/cocoindex/connectors/postgres/_target.py:121 | PASS |
| `PointStruct` | type | yes | yes | python/cocoindex/connectors/qdrant/_target.py:45 | PASS |
| `QdrantSparseVectorDef` | class | yes | - | python/cocoindex/connectors/qdrant/_target.py:74 | PASS |
| `QdrantVectorDef` | class | yes | - | python/cocoindex/connectors/qdrant/_target.py:53 | PASS |
| `QueryParam` | - | yes | - | - | WARN |
| `ROOT_PATH` | const | yes | - | python/cocoindex/_internal/stable_path.py:59 | PASS |
| `RateLimiter` | - | yes | - | - | WARN |
| `ReadyAwaitable` | - | yes | - | - | WARN |
| `RecursiveSplitter` | - | yes | yes | - | WARN |
| `RelationTarget` | class | yes | - | python/cocoindex/connectors/falkordb/_target.py:1609 | PASS |
| `RelationshipTarget` | class | yes | - | python/cocoindex/connectors/falkordb/_target.py:1554 | PASS |
| `ResolutionEvent` | - | yes | - | - | WARN |
| `ResolvedEntities` | - | yes | - | - | WARN |
| `ResolvedS` | class | yes | - | python/cocoindex/_internal/pending_marker.py:89 | PASS |
| `ResolvesTo` | class | yes | - | python/cocoindex/_internal/pending_marker.py:118 | PASS |
| `RetryConfig` | class | yes | - | python/cocoindex/connectors/doris/_target.py:182 | PASS |
| `RetryWithSmallerBatch` | class | yes | - | python/cocoindex/_internal/batching.py:31 | PASS |
| `Row` | class | yes | - | python/cocoindex/connectors/turbopuffer/_target.py:176 | PASS |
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
| `StateHandle` | class | yes | - | python/cocoindex/_internal/api.py:806 | PASS |
| `StatsGroupHandle` | class | yes | - | python/cocoindex/_internal/update_stats.py:239 | PASS |
| `SurrealType` | class | yes | yes | python/cocoindex/connectors/surrealdb/_target.py:260 | PASS |
| `Symbol` | type | yes | yes | python/cocoindex/_internal/stable_path.py:7 | PASS |
| `TableSchema` | class | yes | yes | python/cocoindex/connectors/bigquery/_target.py:108 | PASS |
| `TableTarget` | class | yes | yes | python/cocoindex/connectors/bigquery/_target.py:880 | PASS |
| `TargetActionSink` | class | yes | - | python/cocoindex/_internal/target_state.py:228 | PASS |
| `TargetHandler` | class | yes | - | python/cocoindex/_internal/target_state.py:526 | PASS |
| `TargetReconcileOutput` | class | yes | - | python/cocoindex/_internal/target_state.py:508 | PASS |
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
| `VectorDef` | class | yes | - | python/cocoindex/connectors/turbopuffer/_target.py:55 | PASS |
| `VectorIndexDef` | class | yes | - | python/cocoindex/connectors/doris/_target.py:733 | PASS |
| `VectorSchema` | - | yes | yes | - | WARN |
| `VectorSchemaProvider` | - | yes | - | - | WARN |
| `ViewSegment` | - | yes | - | - | WARN |
| `ZvecFtsType` | class | yes | - | python/cocoindex/connectors/zvec/_target.py:248 | PASS |
| `ZvecType` | class | yes | - | python/cocoindex/connectors/zvec/_target.py:211 | PASS |
| `ZvecVectorDef` | class | yes | - | python/cocoindex/connectors/zvec/_target.py:233 | PASS |
| `_BlobProperties` | - | yes | - | - | WARN |
| `_ContainerClient` | - | yes | - | - | WARN |
| `_EntrySpec` | - | yes | - | - | WARN |
| `_FunctionDecorator` | - | yes | - | - | WARN |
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
- **Stale Documentation:** 135, documented extras included
- **Scoring Warnings:**
  - Signature Accuracy leaves out each documented name the plan gave no check, since no surface record of it, or of a method's owner, names a file and no form of it is bound to a declaration (such as an extraction gap the runner did not locate): `GPUPool`, `GPUPool.acquire`, `GPUPool.acquire_full`, `GPUPool.default`, `GPUPool.release`, `GlideClient.create`
  - Type Coverage leaves out each name the stale-scope guard restored or the extraction recorded with no kind, such as an extraction gap (the provenance map, when one is given, gives it no kind Type Coverage reads at its file): `AsyncTurbopuffer`, `fn`
- **Borderline Calls:**
  - `StablePath` (SKILL.md:187), inventory reader: a bare name on its own line of the Key Types fence declares it, so it has an entry; left open by: a fenced declaration of it (an import, an `__all__` or other export list and a comment declare nothing); the other reading gives: an export list: no entry, so a missing-export gap if the counted source surface holds the name; no signature gap
  - `ROOT_PATH` (SKILL.md:188), inventory reader: a bare name on its own line of the Key Types fence declares it, so it has an entry; left open by: a fenced declaration of it (an import, an `__all__` or other export list and a comment declare nothing); the other reading gives: an export list: no entry, so a missing-export gap if the counted source surface holds the name; no signature gap
  - `PendingS` (SKILL.md:201), inventory reader: a bare name in the Key Types fence declares it, so it has an entry; left open by: a fenced declaration of it (an import, an `__all__` or other export list and a comment declare nothing); the other reading gives: an export list: no entry, so a missing-export gap if the counted source surface holds the name; no signature gap
  - `ResolvedS` (SKILL.md:201), inventory reader: a bare name in the Key Types fence declares it, so it has an entry; left open by: a fenced declaration of it (an import, an `__all__` or other export list and a comment declare nothing); the other reading gives: an export list: no entry, so a missing-export gap if the counted source surface holds the name; no signature gap
  - `MaybePendingS` (SKILL.md:201), inventory reader: a bare name in the Key Types fence declares it, so it has an entry; left open by: a fenced declaration of it (an import, an `__all__` or other export list and a comment declare nothing); the other reading gives: an export list: no entry, so a missing-export gap if the counted source surface holds the name; no signature gap
  - `ResolvesTo` (SKILL.md:201), inventory reader: a bare name in the Key Types fence declares it, so it has an entry; left open by: a fenced declaration of it (an import, an `__all__` or other export list and a comment declare nothing); the other reading gives: an export list: no entry, so a missing-export gap if the counted source surface holds the name; no signature gap
  - `NON_EXISTENCE` (SKILL.md:204), inventory reader: a bare name on its own line of the Key Types fence declares it, so SKILL.md gives the one entry; left open by: a fenced declaration of it (an import, an `__all__` or other export list and a comment declare nothing); the other reading gives: no gap: the one entry would be the declaration at references/memoization.md:156
  - `ComponentStats` (SKILL.md:193), inventory reader: members a comment lists beside the name are the place's `fields` and `properties`, here and at references/component-api.md:92; left open by: A comment in a fenced block is no place of its own and states no form or return type; the other reading gives: no gap: the members are left out of the inventory and are not compared
  - `UpdateStats` (SKILL.md:194), inventory reader: members a comment lists beside the name are the place's `fields` and `properties`, here and at references/component-api.md:94; left open by: A comment in a fenced block is no place of its own and states no form or return type; the other reading gives: no gap: the members are left out of the inventory and are not compared
  - `UpdateSnapshot` (SKILL.md:195), inventory reader: members a comment lists beside the name are the place's `fields`, here and at references/component-api.md:95; left open by: A comment in a fenced block is no place of its own and states no form or return type; the other reading gives: no gap: the members are left out of the inventory and are not compared
  - `UpdateHandle` (SKILL.md:196), inventory reader: methods a comment lists beside the name are the place's `methods`, so it has an entry; left open by: A comment in a fenced block is no place of its own and states no form or return type; the other reading gives: no gap: no entry at this line; SKILL.md:139 and references/component-api.md still give entries
  - `DropHandle` (SKILL.md:197), inventory reader: methods a comment lists beside the name are the place's `methods`, here and at references/component-api.md:83; left open by: A comment in a fenced block is no place of its own and states no form or return type; the other reading gives: no gap: no entry at this line; references/component-api.md:83 still gives one, with `result` alone
  - `ComponentMountHandle` (SKILL.md:198), inventory reader: the method the comment names is the place's `methods`, so it has an entry; left open by: A comment in a fenced block is no place of its own and states no form or return type; the other reading gives: no gap: no entry at this line; references/component-api.md:368 still gives one
  - `StatsGroupHandle` (references/component-api.md:105), inventory reader: methods the comment on the class line lists are the place's `methods`; left open by: A comment in a fenced block is no place of its own and states no form or return type; the other reading gives: no gap: the methods are left out of the inventory and are not compared
  - `Environment` (references/component-api.md:124), inventory reader: properties a comment in the class body lists are the place's `properties`; left open by: A comment in a fenced block is no place of its own and states no form or return type; the other reading gives: no gap: the properties are left out of the inventory and are not compared; the constructor form stays
  - `CodeSource` (references/ops.md:109), inventory reader: properties a comment in the class body lists are the place's `properties`; left open by: A comment in a fenced block is no place of its own and states no form or return type; the other reading gives: no gap: the properties are left out of the inventory and are not compared; the constructor form stays
  - `FilePath` (references/resources.md:97), inventory reader: members a comment in the class body lists are the place's `methods` and `properties`; left open by: A comment in a fenced block is no place of its own and states no form or return type; the other reading gives: no gap: those members are left out of the inventory and are not compared
  - `SourceView` (references/resources.md:236), inventory reader: properties a comment in the class body lists are the place's `properties`; left open by: A comment in a fenced block is no place of its own and states no form or return type; the other reading gives: no gap: the properties are left out of the inventory and are not compared
  - `fn` (SKILL.md:143), inventory reader: a sentence that names the parameters one by one (`@coco.fn` takes `memo`, `memo_key`, ...) writes a list of bare names, recorded in `params`; left open by: a form the skill writes only in prose is an entry of its own; the other reading gives: no gap: no form at this place, so no parameter name is compared there
  - `_FunctionDecorator.as_async` (SKILL.md:143), inventory reader: the parameters the sentence adds to those of `fn` are a list of bare names, recorded after the shared ones and `; `; left open by: a form the skill writes only in prose is an entry of its own; the other reading gives: no gap: no form at this place, so no parameter name is compared there
  - `GPU` (SKILL.md:147), inventory reader: the first cell lists several names, so the floor gives no form; `GPU(fraction)` is recorded in `params`, as the floor records a cell that writes one call; left open by: or a heading or an export table's first cell that writes one call; the other reading gives: no gap: `usage_signature` `GPU(fraction)`, a call with the same argument at the same position
  - `configure_gpu_pool` (SKILL.md:148), inventory reader: the first cell lists several names, so the floor gives no form; `configure_gpu_pool(num_gpus)` is recorded in `params`, as the floor records a cell that writes one call; left open by: or a heading or an export table's first cell that writes one call; the other reading gives: no gap: `usage_signature` `configure_gpu_pool(num_gpus)`, a call with the same argument at the same position
  - `Settings` (SKILL.md:151), inventory reader: the first cell lists two names, so the floor gives no form; `Settings(db_path, db_settings, ...)` is recorded in `params`, as the floor records a cell that writes one call; left open by: or a heading or an export table's first cell that writes one call; the other reading gives: no gap: `usage_signature` `Settings(db_path, db_settings, ...)`, a partial call with the same arguments at the same positions
  - `LmdbSettings` (SKILL.md:151), inventory reader: the first cell lists two names, so the floor gives no form; `LmdbSettings(max_dbs, map_size)` is recorded in `params`, as the floor records a cell that writes one call; left open by: or a heading or an export table's first cell that writes one call; the other reading gives: no gap: `usage_signature` `LmdbSettings(max_dbs, map_size)`, a call with the same arguments at the same positions
  - `TableTarget.declare_vector_index` (SKILL.md:266), inventory reader: the row names no connector for `target`; `column=` is what the Postgres and LanceDB `TableTarget` take, so the owner is `TableTarget`; left open by: so does one the skill calls through an instance or the class it documents with that member; the other reading gives: with owner `NodeTarget`, whose forms take `field`, a split-body mismatch and a Critical signature-mismatch; with no owner, no gap
  - `TargetActionSinkFn.__call__` (references/target-state.md:64), inventory reader: the comment above the fenced `def __call__` names the class, so it is the `owner`; a comment declares nothing, so the class has no entry; left open by: A `method`'s `name` is the bare method name and its `owner` the class or object it is called on; the other reading gives: no gap: with no owner read from the comment, a `method` with no `owner` is never compared
  - `AsyncTargetActionSinkFn.__call__` (references/target-state.md:67), inventory reader: the comment above the fenced `def __call__` names the class, so it is the `owner`; a comment declares nothing, so the class has no entry; left open by: A `method`'s `name` is the bare method name and its `owner` the class or object it is called on; the other reading gives: no gap: with no owner read from the comment, a `method` with no `owner` is never compared
  - `ChildHandlerFn.__call__` (references/target-state.md:70), inventory reader: the comment above the fenced `def __call__` names the class, so it is the `owner`; a comment declares nothing, so the class has no entry; left open by: A `method`'s `name` is the bare method name and its `owner` the class or object it is called on; the other reading gives: no gap: with no owner read from the comment, a `method` with no `owner` is never compared
  - `Settings` (references/settings-cli.md:35), inventory reader: the line writes two properties through an instance (`settings.lmdb_max_dbs`, `settings.lmdb_map_size`) and not the class's name, so it gives no entry; left open by: That line writes the entry's `name` (for a `command`, its last word or its `usage_signature` is enough), or, in a fenced block, the block does; the other reading gives: no gap when the class declares both properties: an entry there would only add them to the members compared
  - `_FunctionDecorator` (references/component-api.md:217), inventory reader: the skill calls the class private, not missing from its module, so the methods the prose gives it make an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no class entry there; its methods keep their own fenced forms
  - `_EntrySpec` (references/connectors-files.md:126), inventory reader: the skill calls it private to `_target.py`, which defines it, so the fields the prose gives it make an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so nothing is compared and the name cannot be stale
  - `to_file_path` (references/connectors-files.md:147), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `DriveFilePath` (references/connectors-files.md:647), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `default_token_path` (references/connectors-files.md:653), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `has_browser` (references/connectors-files.md:654), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `read_back` (references/connectors-files.md:766), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `doc_url` (references/connectors-files.md:770), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `tag_of` (references/connectors-files.md:771), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `short` (references/connectors-files.md:772), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `declared_fingerprint` (references/connectors-files.md:773), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `Stamp` (references/connectors-files.md:774), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so the fields the prose gives it make an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so nothing is compared and the name cannot be stale
  - `Found` (references/connectors-files.md:775), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so the fields the prose gives it make an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so nothing is compared and the name cannot be stale
  - `_GraphHandle` (references/connectors-graph.md:58), inventory reader: the skill calls the class private, not missing from its module, so the members the prose gives it make an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so nothing is compared and the name cannot be stale
  - `_GraphHandle.query` (references/connectors-graph.md:58), inventory reader: a method of a class the skill calls private, written with its form in prose, is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared
  - `DorisError` (references/connectors-sql.md:453), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `DorisConnectionError` (references/connectors-sql.md:454), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `DorisStreamLoadError` (references/connectors-sql.md:456), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `DorisSchemaError` (references/connectors-sql.md:457), inventory reader: the skill says no `__all__` lists it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `QueryParam` (references/connectors-sql.md:571), inventory reader: the skill says no `__all__` lists it and names the module that defines it, so the fields the prose gives it make an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so nothing is compared and the name cannot be stale
  - `_TopicMapFeed` (references/connectors-streams.md:53), inventory reader: the skill calls the class private to its file, which defines it, so the method the prose gives it makes an entry, here and at line 192; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so nothing is compared and the name cannot be stale
  - `_TopicMapFeed.watch` (references/connectors-streams.md:53), inventory reader: a method of a class the skill calls private to its file, written with its form in prose, is an entry, here and at line 192; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared
  - `LiveStream` (references/connectors-streams.md:80), inventory reader: the skill says `cocoindex` does not export it and names the module that defines it, so prose that gives its method makes an entry, here, at line 224 and at references/connectors-files.md:457; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: only its fenced declaration at references/live-components.md:115 gives an entry
  - `LiveStream.watch` (references/connectors-streams.md:80), inventory reader: its prose form is an entry, here, at line 224 and at references/connectors-files.md:457; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: only its fenced declaration at references/live-components.md:116 gives an entry
  - `LiveStreamSubscriber` (references/connectors-streams.md:80), inventory reader: the skill says `cocoindex` does not export it and names the module that defines it, so prose that gives its methods makes an entry, here and at line 224; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: only its fenced declaration at references/live-components.md:119 gives an entry
  - `LiveStreamSubscriber.send` (references/connectors-streams.md:80), inventory reader: its prose form is an entry, here and at line 224; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: only its fenced declaration at references/live-components.md:120 gives an entry
  - `LiveStreamSubscriber.mark_ready` (references/connectors-streams.md:80), inventory reader: its prose form is an entry, here and at line 224; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: only its fenced declaration at references/live-components.md:121 gives an entry
  - `ReadyAwaitable` (references/connectors-streams.md:80), inventory reader: the skill calls it internal and names the module that defines it, so prose that gives its method makes an entry, here, at references/internals.md:84 and at references/live-components.md:125; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry at any of them, so nothing is compared and the name cannot be stale
  - `ReadyAwaitable.ready` (references/connectors-streams.md:80), inventory reader: its prose form is an entry, here and at references/live-components.md:125; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry at either, so the form is not compared
  - `split_cause` (references/internals.md:10), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `wrap_batch_fn_async` (references/internals.md:11), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `wrap_batch_fn_sync` (references/internals.md:12), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `get_context_from_ctx` (references/internals.md:18), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `build_child_path` (references/internals.md:19), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `next_id` (references/internals.md:20), inventory reader: internals.md says `cocoindex.__all__` does not list the function and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared; the method of `IdGenerator` keeps its own entry
  - `resolve_awaitables_sync` (references/internals.md:24), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `decode_stored_data_deps` (references/internals.md:32), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `validate_data_deps_sync` (references/internals.md:33), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `validate_data_deps_async` (references/internals.md:34), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `validate_stored_data_deps` (references/internals.md:35), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `deadline_for_engine` (references/internals.md:41), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `restore` (references/internals.md:42), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `without_deadline` (references/internals.md:43), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `remaining_seconds` (references/internals.md:44), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `has_deadline` (references/internals.md:45), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `exponential_backoff` (references/internals.md:46), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `retry_transient` (references/internals.md:47), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `get_registered_environment_infos` (references/internals.md:52), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `start` (references/internals.md:54), inventory reader: internals.md says `cocoindex.__all__` lists another `start` and names the module to import this one from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared; `coco.start` keeps its own entries
  - `stop` (references/internals.md:55), inventory reader: internals.md says `cocoindex.__all__` lists another `stop` and names the module to import this one from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared; `coco.stop` keeps its own entries
  - `default_env_loop` (references/internals.md:56), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `start_sync` (references/internals.md:57), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `stop_sync` (references/internals.md:58), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `default_env_lazy` (references/internals.md:59), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `default_env_sync` (references/internals.md:60), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `reset_default_env_for_tests` (references/internals.md:61), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `get_event_loop_or_default` (references/internals.md:62), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `create_core_component_processor` (references/internals.md:78), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `fn_ret_deserializer` (references/internals.md:79), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `check_not_in_process_live` (references/internals.md:83), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `is_live_component_class` (references/internals.md:87), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: only its fenced declaration at references/live-components.md:24 gives an entry
  - `canonical_module_name` (references/internals.md:92), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `register_not_memo_keyable` (references/internals.md:93), inventory reader: the skill says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry, here and at references/memoization.md:40; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry at either, so the form is not compared and the name cannot be stale
  - `unregister_memo_type` (references/internals.md:94), inventory reader: the skill says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry, here and at references/memoization.md:40; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry at either, so the form is not compared and the name cannot be stale
  - `fingerprint_call` (references/internals.md:95), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `execute_in_subprocess` (references/internals.md:99), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `in_subprocess` (references/internals.md:100), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `enable_strict_serialize` (references/internals.md:105), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `qualified_name` (references/internals.md:108), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `make_deserialize_fn` (references/internals.md:109), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `serialize` (references/internals.md:110), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `get_deserialize_fn` (references/internals.md:111), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `deserialize` (references/internals.md:112), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `get_param_annotation` (references/internals.md:113), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `strip_non_existence_type` (references/internals.md:114), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `unwrap_element_type` (references/internals.md:115), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `get_default_db_path` (references/internals.md:119), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `is_not_set` (references/internals.md:135), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `display_mode` (references/internals.md:140), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `readable_path` (references/internals.md:141), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `_load_app` (references/internals.md:148), inventory reader: the skill calls it internal and names the module that defines it, so its prose form is an entry, here and at references/settings-cli.md:141; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry at either, so the form is not compared and the name cannot be stale
  - `_get_persisted_app_names` (references/settings-cli.md:141), inventory reader: the sentence presents it beside the internal `_load_app` and cites the module that defines it, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `cli` (references/internals.md:149), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `ls` (references/internals.md:150), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `show` (references/internals.md:151), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `update` (references/internals.md:152), inventory reader: internals.md says `cocoindex.__all__` does not list the function and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared; the methods named `update` keep their own entries
  - `drop` (references/internals.md:153), inventory reader: internals.md says `cocoindex.__all__` does not list the function and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared; the method of `App` keeps its own entry
  - `init` (references/internals.md:154), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `auth_group` (references/internals.md:155), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `auth_sign_in_group` (references/internals.md:156), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `auth_sign_out_group` (references/internals.md:157), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `google_drive_sign_in` (references/internals.md:158), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `google_drive_sign_out` (references/internals.md:159), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `google_docs_sign_in` (references/internals.md:160), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
  - `google_docs_sign_out` (references/internals.md:161), inventory reader: internals.md says `cocoindex.__all__` does not list it and names the module to import it from, so its prose form is an entry; left open by: A name the skill presents only as a local import alias of another name, or says the source does not export, is not an export the skill documents either; the other reading gives: no gap: no entry there, so the form is not compared and the name cannot be stale
- **Nested Entry Points:** `python/cocoindex/connectors/amazon_s3/__init__.py` inside `python/cocoindex/__init__.py`: `S3File`, `S3FilePath`, `S3Walker`, `get_object`, `list_objects`, `read`; `python/cocoindex/connectors/azure_blob/__init__.py` inside `python/cocoindex/__init__.py`: `AzureBlobFile`, `AzureBlobFilePath`, `AzureBlobWalker`, `get_blob`, `list_blobs`, `read`; `python/cocoindex/connectors/bigquery/__init__.py` inside `python/cocoindex/__init__.py`: `BigQueryType`, `ColumnDef`, `ConnectionConfig`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/discord/__init__.py` inside `python/cocoindex/__init__.py`: `DiscordApp`, `DiscordAttachment`, `DiscordChannel`, `DiscordChannelInfo`, `DiscordEmbed`, `DiscordMessage`, `DiscordMessageRef`, `DiscordReaction`, `DiscordThread`, `DiscordUser`; `python/cocoindex/connectors/doris/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `DorisConnectionConfig`, `DorisTableTarget`, `DorisType`, `InvertedIndexDef`, `ManagedConnection`, `RetryConfig`, `TableSchema`, `ValueEncoder`, `VectorIndexDef`, `build_vector_search_query`, `connect`, `connect_async`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/falkordb/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ConnectionFactory`, `FalkorType`, `NodeTarget`, `RelationTarget`, `RelationshipTarget`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_node_target`, `declare_relation_target`, `declare_relationship_target`, `declare_table_target`, `mount_node_target`, `mount_relation_target`, `mount_relationship_target`, `mount_table_target`, `node_target`, `relation_target`, `relationship_target`, `table_target`; `python/cocoindex/connectors/google_docs/__init__.py` inside `python/cocoindex/__init__.py`: `BlockEdit`, `DocEdits`, `UserAccount`, `declare_doc`, `read_doc_edits`; `python/cocoindex/connectors/google_drive/__init__.py` inside `python/cocoindex/__init__.py`: `DriveFile`, `DriveFileInfo`, `GoogleDriveSource`, `GoogleDriveSourceSpec`, `SignInError`, `SignInRequiredError`, `UserAccount`, `list_files`; `python/cocoindex/connectors/iggy/__init__.py` inside `python/cocoindex/__init__.py`: `DeletionValueFn`, `IggyTopicTarget`, `IsDeleteFn`, `KeyFn`, `TopicStream`, `declare_iggy_topic_target`, `iggy_topic_target`, `mount_iggy_topic_target`, `topic_as_map`, `topic_as_stream`; `python/cocoindex/connectors/kafka/__init__.py` inside `python/cocoindex/__init__.py`: `DeletionValueFn`, `IsDeleteFn`, `KafkaTopicTarget`, `TopicStream`, `declare_kafka_topic_target`, `kafka_topic_target`, `mount_kafka_topic_target`, `topic_as_map`, `topic_as_stream`; `python/cocoindex/connectors/lancedb/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `LanceAsyncConnection`, `LanceType`, `TableSchema`, `TableTarget`, `ValueEncoder`, `connect`, `connect_async`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/localfs/__init__.py` inside `python/cocoindex/__init__.py`: `DirTarget`, `DirWalker`, `File`, `FilePath`, `declare_dir_target`, `declare_file`, `dir_target`, `mount_dir_target`, `walk_dir`; `python/cocoindex/connectors/neo4j/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ConnectionFactory`, `Neo4jType`, `NodeTarget`, `RelationTarget`, `RelationshipTarget`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_node_target`, `declare_relation_target`, `declare_relationship_target`, `declare_table_target`, `mount_node_target`, `mount_relation_target`, `mount_relationship_target`, `mount_table_target`, `node_target`, `relation_target`, `relationship_target`, `table_target`; `python/cocoindex/connectors/oci_object_storage/__init__.py` inside `python/cocoindex/__init__.py`: `OCIFile`, `OCIFilePath`, `OCIWalker`, `get_object`, `list_objects`, `read`; `python/cocoindex/connectors/postgres/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `PgSourceSpec`, `PgTableSource`, `PgType`, `RowFetcher`, `TableSchema`, `TableTarget`, `ValueEncoder`, `create_pool`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/qdrant/__init__.py` inside `python/cocoindex/__init__.py`: `CollectionSchema`, `CollectionTarget`, `PointStruct`, `QdrantSparseVectorDef`, `QdrantVectorDef`, `collection_target`, `create_client`, `declare_collection_target`, `mount_collection_target`; `python/cocoindex/connectors/snowflake/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ConnectionConfig`, `SnowflakeType`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_table_target`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/sqlite/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ManagedConnection`, `SqliteType`, `TableSchema`, `TableTarget`, `ValueEncoder`, `Vec0TableDef`, `connect`, `declare_table_target`, `managed_connection`, `mount_table_target`, `table_target`; `python/cocoindex/connectors/surrealdb/__init__.py` inside `python/cocoindex/__init__.py`: `ColumnDef`, `ConnectionFactory`, `RelationTarget`, `SurrealType`, `TableSchema`, `TableTarget`, `ValueEncoder`, `declare_relation_target`, `declare_table_target`, `mount_relation_target`, `mount_table_target`, `relation_target`, `table_target`; `python/cocoindex/connectors/turbopuffer/__init__.py` inside `python/cocoindex/__init__.py`: `AsyncTurbopuffer`, `DistanceMetric`, `NamespaceSchema`, `NamespaceTarget`, `Row`, `VectorDef`, `declare_namespace_target`, `mount_namespace_target`, `namespace_target`; `python/cocoindex/connectors/valkey/__init__.py` inside `python/cocoindex/__init__.py`: `Document`, `FieldDef`, `GlideClient`, `GlideClientConfiguration`, `IndexSchema`, `IndexTarget`, `VectorDef`, `create_client_config`, `declare_index_target`, `index_target`, `mount_index_target`; `python/cocoindex/connectors/zvec/__init__.py` inside `python/cocoindex/__init__.py`: `CollectionSchema`, `CollectionTarget`, `ManagedConnection`, `ValueEncoder`, `ZvecFtsType`, `ZvecType`, `ZvecVectorDef`, `collection_target`, `connect`, `declare_collection_target`, `managed_connection`, `mount_collection_target`
- **Extraction Gaps:** `AlreadyDeclaredError` (not located), `AsyncTurbopuffer` (python/cocoindex/connectors/turbopuffer/__init__.py), `DeadlineExceededError` (python/cocoindex/_internal/deadline.py:15), `DeletionValueFn` (python/cocoindex/connectors/iggy/_target.py:225), `DistanceMetric` (python/cocoindex/connectors/turbopuffer/_target.py:52), `ExceptionHandler` (python/cocoindex/_internal/component_ctx.py:42), `GPU` (python/cocoindex/_internal/runner.py:527), `GPUPool` (not located), `GlideClient` (not located), `GlideClientConfiguration` (not located), `IsDeleteFn` (python/cocoindex/connectors/iggy/_source.py:45), `KeyFn` (python/cocoindex/connectors/iggy/_source.py:46), `LanceAsyncConnection` (not located), `LifespanFn` (python/cocoindex/_internal/environment.py:145), `LogicTracking` (python/cocoindex/_internal/function.py:91), `MaybePendingS` (python/cocoindex/_internal/pending_marker.py:115), `NON_EXISTENCE` (python/cocoindex/_internal/typing.py:64), `PendingTargetStateProvider` (python/cocoindex/_internal/target_state.py:592), `PointStruct` (python/cocoindex/connectors/qdrant/_target.py:45), `ROOT_PATH` (python/cocoindex/_internal/stable_path.py:59), `StableKey` (python/cocoindex/_internal/stable_path.py:9), `Symbol` (python/cocoindex/_internal/stable_path.py:7), `ValueEncoder` (python/cocoindex/connectors/bigquery/_target.py:52), `fn` (python/cocoindex/_internal/function.py:2445)

### Category Scores

| Category | Score |
|----------|-------|
| Export Coverage | 99.56% |
| Signature Accuracy | 100% |
| Type Coverage | 99.25% |

### Notes

- Inventory check: valid, 952 entries over 15 files, with no violation and no warning, so no form was left unbound for want of a place. The fixed-form floor (68 names) is kept whole.
- Split-body consistency: the inventory reader compared each export two or more files document and reports no mismatch.
- Signature judges: 24 batches, 486 checks, no mismatch, no documentation error and no reading left open by a judge. Two re-exports of classes declared outside the source tree, `PointStruct` (qdrant-client) and `AsyncTurbopuffer` (turbopuffer), were left uncompared by the rules and count as matching.
- Open readings: the 124 items under Borderline Calls are the inventory reader's. On the other reading, one of them (`TableTarget.declare_vector_index`, SKILL.md:266) would give a split-body mismatch and a Critical `signature-mismatch`, which would block the run.
- Provenance line check: source lines not checked for 12 of 543 entries: no definition-line rule for their file or export type

## Coherence Analysis

**Mode:** Naive (structural validation only)
**Coherence category:** Not scored (weight redistributed)

### Structural Findings

| # | Type | Severity | Detail | Line |
|---|------|----------|--------|------|

**Structural Issues:** 0

### Reference Consistency (split-body)

| # | Reference File | Export | Issue | Other Side | Reference Line | Contradicted Side |
|---|---------------|--------|-------|------------|---------------|-------------------|

**Exports Cross-Checked:** 234
**Mismatches Found:** 0

## External Validation

### SKF Skill Check
- **Validated:** yes
- **Quality Score:** 95/100
- **Errors:** 0
- **Warnings:** 1
- **Diagnostics:** `links.local_markdown_resolves` (warn) at SKILL.md:150: broken local link: key, *, detect_change=False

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
| Command (shadow) | 100% (12 of 12 commands) | 99.35% | PASS |

**Shadow:** information only: the verdict, the score and the gap report are the export surface's. `--surface=command`, or `scope.coverage_surface: command` in the skill's brief, makes the command surface decide.

## Gap Report

**Total Gaps:** 140
**Blocking (Critical + High):** 0
**Non-blocking (Medium + Low + Info):** 140

### Remediation Summary

| Severity | Count | Estimated Effort |
|----------|-------|------------------|
| Critical | 0 | None |
| High | 0 | None |
| Medium | 3 | missing-type (1): document each type, with its fields or members, from the source; stale-documentation (1): check each name against the source and the brief's scope, then update or remove its documentation or fix the scope (Update Skill does not repair it); metadata-drift (1): re-run Create Skill or edit the brief's scope, as each remediation says (counts that differ only by `Type::method` entries need no fix, and a hand edit of the counts does not hold) |
| Low | 1 | external-validator (1): apply each SKF Skill Check diagnostic or Tessl Review suggestion to SKILL.md as its remediation says, or make SKF Skill Check run again when it did not run |
| Info | 136 | observation (134): apply each only when you agree, as its remediation says, since it is advisory (a documented extra needs no change); multi-denominator (1): none, since the barrel and the documented surface measure different sets by design; provenance-unverified (1): check by hand which line defines each export, then correct its provenance entry as its remediation says |
| **Total** | **140** | |

### GAP-001: Missing type: KeyFn

**Severity:** Medium
**Category:** Coverage (missing-type)
**Source:** python/cocoindex/connectors/iggy/_source.py:46
**Export:** KeyFn

**Issue:** the type `KeyFn` is on the source API surface, and the skill does not document it

**Remediation:** Document the type `KeyFn` in SKILL.md: read its definition at `python/cocoindex/connectors/iggy/_source.py:46` and list its fields or members.

### GAP-055: Stale documentation: _TopicMapFeed

**Severity:** Medium
**Category:** Coverage (stale-documentation)
**Source:** references/connectors-streams.md:53
**Export:** _TopicMapFeed

**Issue:** `references/connectors-streams.md:53` documents `_TopicMapFeed`, which the enumerated source API surface lacks

**Remediation:** Check `_TopicMapFeed` against the source and update or remove its documentation at references/connectors-streams.md:53: the enumerated source surface does not export it.

### GAP-137: metadata drift: barrel export counts diverge

**Severity:** Medium
**Category:** Coverage (metadata-drift)
**Source:** skills/oms-cocoindex/1.4.0/oms-cocoindex/metadata.json

**Issue:** stats.exports_public_api=234, exports[].length=412 → 43% drift

**Remediation:** Re-run Create Skill, which rebuilds `exports[]` and `stats.exports_public_api` in `skills/oms-cocoindex/1.4.0/oms-cocoindex/metadata.json` from the source. Update Skill does not repair this drift: each time it writes the skill it recounts `stats.exports_public_api` from the source and keeps `exports[]`, adding or dropping only the names its provenance map changes, so a metadata patch does not hold.

### GAP-140: SKF Skill Check: links.local_markdown_resolves

**Severity:** Low
**Category:** External (external-validator)
**Source:** SKILL.md:150

**Issue:** broken local link: key, *, detect_change=False

**Remediation:** Create the file at key, *, detect_change=False or fix the link path.

### GAP-002: Documented extra: CanonicalSide

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:35
**Export:** CanonicalSide

**Issue:** `references/ops.md:296` documents `CanonicalSide`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CanonicalSide` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:35` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-003: Documented extra: Chunk

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/chunk.py:26
**Export:** Chunk

**Issue:** `references/resources.md:18` documents `Chunk`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Chunk` is a documented extra, a name the source still declares at `python/cocoindex/resources/chunk.py:26` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-004: Documented extra: CodeMatch

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:95
**Export:** CodeMatch

**Issue:** `references/ops.md:122` documents `CodeMatch`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CodeMatch` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:95` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-005: Documented extra: CodePattern

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:115
**Export:** CodePattern

**Issue:** `references/ops.md:113` documents `CodePattern`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CodePattern` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:115` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-006: Documented extra: CodeSource

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:30
**Export:** CodeSource

**Issue:** `references/ops.md:109` documents `CodeSource`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CodeSource` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:30` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-007: Documented extra: CustomLanguageConfig

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/text.py:88
**Export:** CustomLanguageConfig

**Issue:** `references/ops.md:93` documents `CustomLanguageConfig`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `CustomLanguageConfig` is a documented extra, a name the source still declares at `python/cocoindex/ops/text.py:88` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-008: Documented extra: DorisConnectionError

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/doris/_target.py:140
**Export:** DorisConnectionError

**Issue:** `references/connectors-sql.md:454` documents `DorisConnectionError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DorisConnectionError` is a documented extra, a name the source still declares at `python/cocoindex/connectors/doris/_target.py:140` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-009: Documented extra: DorisError

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/doris/_target.py:136
**Export:** DorisError

**Issue:** `references/connectors-sql.md:453` documents `DorisError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DorisError` is a documented extra, a name the source still declares at `python/cocoindex/connectors/doris/_target.py:136` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-010: Documented extra: DorisSchemaError

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/doris/_target.py:170
**Export:** DorisSchemaError

**Issue:** `references/connectors-sql.md:457` documents `DorisSchemaError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DorisSchemaError` is a documented extra, a name the source still declares at `python/cocoindex/connectors/doris/_target.py:170` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-011: Documented extra: DorisStreamLoadError

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/doris/_target.py:154
**Export:** DorisStreamLoadError

**Issue:** `references/connectors-sql.md:456` documents `DorisStreamLoadError`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DorisStreamLoadError` is a documented extra, a name the source still declares at `python/cocoindex/connectors/doris/_target.py:154` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-012: Documented extra: DriveFilePath

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_drive/_source.py:37
**Export:** DriveFilePath

**Issue:** `references/connectors-files.md:647` documents `DriveFilePath`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `DriveFilePath` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_drive/_source.py:37` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-013: Documented extra: Embedder

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/embedder.py:15
**Export:** Embedder

**Issue:** `references/resources.md:184` documents `Embedder`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Embedder` is a documented extra, a name the source still declares at `python/cocoindex/resources/embedder.py:15` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-014: Documented extra: ExistingCanonicalPolicy

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:57
**Export:** ExistingCanonicalPolicy

**Issue:** `references/ops.md:297` documents `ExistingCanonicalPolicy`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ExistingCanonicalPolicy` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:57` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-015: Documented extra: FileLike

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:56
**Export:** FileLike

**Issue:** `references/connectors-files.md:86` documents `FileLike`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `FileLike` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:56` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-016: Documented extra: FileMatch

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:179
**Export:** FileMatch

**Issue:** `references/ops.md:128` documents `FileMatch`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `FileMatch` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:179` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-017: Documented extra: FileMetadata

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:39
**Export:** FileMetadata

**Issue:** `references/connectors-files.md:233` documents `FileMetadata`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `FileMetadata` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:39` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-018: Documented extra: FilePathMatcher

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:207
**Export:** FilePathMatcher

**Issue:** `references/connectors-files.md:87` documents `FilePathMatcher`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `FilePathMatcher` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:207` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-019: Documented extra: Found

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_target.py:235
**Export:** Found

**Issue:** `references/connectors-files.md:775` documents `Found`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Found` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:235` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-020: Documented extra: IdGenerator

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/id.py:89
**Export:** IdGenerator

**Issue:** `references/resources.md:124` documents `IdGenerator`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `IdGenerator` is a documented extra, a name the source still declares at `python/cocoindex/resources/id.py:89` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-021: Documented extra: LiteLLMEmbedder

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/litellm.py:344
**Export:** LiteLLMEmbedder

**Issue:** `SKILL.md:261` documents `LiteLLMEmbedder`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiteLLMEmbedder` is a documented extra, a name the source still declares at `python/cocoindex/ops/litellm.py:344` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-022: Documented extra: LiteLLMTranscriber

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/litellm.py:612
**Export:** LiteLLMTranscriber

**Issue:** `references/ops.md:239` documents `LiteLLMTranscriber`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiteLLMTranscriber` is a documented extra, a name the source still declares at `python/cocoindex/ops/litellm.py:612` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-023: Documented extra: LiveMap

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/live_map.py:231
**Export:** LiveMap

**Issue:** `references/resources.md:196` documents `LiveMap`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiveMap` is a documented extra, a name the source still declares at `python/cocoindex/resources/live_map.py:231` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-024: Documented extra: LiveStream

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/live_component.py:164
**Export:** LiveStream

**Issue:** `references/connectors-files.md:457` documents `LiveStream`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiveStream` is a documented extra, a name the source still declares at `python/cocoindex/_internal/live_component.py:164` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-025: Documented extra: LiveStreamSubscriber

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/live_component.py:180
**Export:** LiveStreamSubscriber

**Issue:** `references/connectors-streams.md:80` documents `LiveStreamSubscriber`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LiveStreamSubscriber` is a documented extra, a name the source still declares at `python/cocoindex/_internal/live_component.py:180` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-026: Documented extra: LlmPairResolver

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/llm_resolver.py:56
**Export:** LlmPairResolver

**Issue:** `references/ops.md:323` documents `LlmPairResolver`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `LlmPairResolver` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/llm_resolver.py:56` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-027: Documented extra: ManagedBy

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectorkits/target.py:10
**Export:** ManagedBy

**Issue:** `references/connectors-graph.md:104` documents `ManagedBy`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ManagedBy` is a documented extra, a name the source still declares at `python/cocoindex/connectorkits/target.py:10` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-028: Documented extra: MatchAllFilePathMatcher

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:217
**Export:** MatchAllFilePathMatcher

**Issue:** `references/resources.md:74` documents `MatchAllFilePathMatcher`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MatchAllFilePathMatcher` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:217` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-029: Documented extra: MultiVectorSchema

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:49
**Export:** MultiVectorSchema

**Issue:** `references/connectors-vector.md:67` documents `MultiVectorSchema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MultiVectorSchema` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:49` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-030: Documented extra: MultiVectorSchemaProvider

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:43
**Export:** MultiVectorSchemaProvider

**Issue:** `references/resources.md:161` documents `MultiVectorSchemaProvider`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `MultiVectorSchemaProvider` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:43` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-031: Documented extra: ObjectStoreFilePath

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectorkits/_object_store.py:51
**Export:** ObjectStoreFilePath

**Issue:** `references/connectors-files.md:244` documents `ObjectStoreFilePath`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ObjectStoreFilePath` is a documented extra, a name the source still declares at `python/cocoindex/connectorkits/_object_store.py:51` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-032: Documented extra: PairDecision

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:46
**Export:** PairDecision

**Issue:** `references/ops.md:292` documents `PairDecision`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PairDecision` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:46` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-033: Documented extra: PairResolver

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:101
**Export:** PairResolver

**Issue:** `references/ops.md:288` documents `PairResolver`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PairResolver` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:101` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-034: Documented extra: PatternFilePathMatcher

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/file.py:229
**Export:** PatternFilePathMatcher

**Issue:** `references/connectors-files.md:204` documents `PatternFilePathMatcher`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `PatternFilePathMatcher` is a documented extra, a name the source still declares at `python/cocoindex/resources/file.py:229` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-035: Documented extra: QueryParam

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/bigquery/_target.py:96
**Export:** QueryParam

**Issue:** `references/connectors-sql.md:571` documents `QueryParam`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `QueryParam` is a documented extra, a name the source still declares at `python/cocoindex/connectors/bigquery/_target.py:96` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-036: Documented extra: RateLimiter

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/rate_limit.py:11
**Export:** RateLimiter

**Issue:** `references/connectors-streams.md:326` documents `RateLimiter`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RateLimiter` is a documented extra, a name the source still declares at `python/cocoindex/resources/rate_limit.py:11` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-037: Documented extra: ReadyAwaitable

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/live_component.py:138
**Export:** ReadyAwaitable

**Issue:** `references/connectors-streams.md:80` documents `ReadyAwaitable`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ReadyAwaitable` is a documented extra, a name the source still declares at `python/cocoindex/_internal/live_component.py:138` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-038: Documented extra: RecursiveSplitter

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/text.py:121
**Export:** RecursiveSplitter

**Issue:** `references/ops.md:65` documents `RecursiveSplitter`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `RecursiveSplitter` is a documented extra, a name the source still declares at `python/cocoindex/ops/text.py:121` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-039: Documented extra: ResolutionEvent

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:70
**Export:** ResolutionEvent

**Issue:** `references/ops.md:300` documents `ResolutionEvent`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ResolutionEvent` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:70` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-040: Documented extra: ResolvedEntities

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:125
**Export:** ResolvedEntities

**Issue:** `references/ops.md:280` documents `ResolvedEntities`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ResolvedEntities` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:125` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-041: Documented extra: SentenceTransformerEmbedder

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/sentence_transformers.py:53
**Export:** SentenceTransformerEmbedder

**Issue:** `references/ops.md:159` documents `SentenceTransformerEmbedder`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SentenceTransformerEmbedder` is a documented extra, a name the source still declares at `python/cocoindex/ops/sentence_transformers.py:53` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-042: Documented extra: SeparatorSplitter

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/text.py:40
**Export:** SeparatorSplitter

**Issue:** `references/ops.md:41` documents `SeparatorSplitter`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SeparatorSplitter` is a documented extra, a name the source still declares at `python/cocoindex/ops/text.py:40` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-043: Documented extra: SourceView

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/view.py:47
**Export:** SourceView

**Issue:** `references/resources.md:236` documents `SourceView`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `SourceView` is a documented extra, a name the source still declares at `python/cocoindex/resources/view.py:47` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-044: Documented extra: Stamp

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_target.py:219
**Export:** Stamp

**Issue:** `references/connectors-files.md:774` documents `Stamp`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `Stamp` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:219` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-045: Documented extra: TextPosition

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/chunk.py:9
**Export:** TextPosition

**Issue:** `references/resources.md:11` documents `TextPosition`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `TextPosition` is a documented extra, a name the source still declares at `python/cocoindex/resources/chunk.py:9` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-046: Documented extra: UuidGenerator

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/id.py:152
**Export:** UuidGenerator

**Issue:** `references/resources.md:128` documents `UuidGenerator`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `UuidGenerator` is a documented extra, a name the source still declares at `python/cocoindex/resources/id.py:152` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-047: Documented extra: VectorSchema

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:23
**Export:** VectorSchema

**Issue:** `references/connectors-sql.md:73` documents `VectorSchema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `VectorSchema` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:23` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-048: Documented extra: VectorSchemaProvider

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:17
**Export:** VectorSchemaProvider

**Issue:** `references/connectors-graph.md:88` documents `VectorSchemaProvider`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `VectorSchemaProvider` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:17` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-049: Documented extra: ViewSegment

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/view.py:15
**Export:** ViewSegment

**Issue:** `references/resources.md:242` documents `ViewSegment`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ViewSegment` is a documented extra, a name the source still declares at `python/cocoindex/resources/view.py:15` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-050: Documented extra: _BlobProperties

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/azure_blob/_source.py:29
**Export:** _BlobProperties

**Issue:** `references/connectors-files.md:375` documents `_BlobProperties`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `_BlobProperties` is a documented extra, a name the source still declares at `python/cocoindex/connectors/azure_blob/_source.py:29` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-051: Documented extra: _ContainerClient

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/azure_blob/_source.py:55
**Export:** _ContainerClient

**Issue:** `references/connectors-files.md:364` documents `_ContainerClient`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `_ContainerClient` is a documented extra, a name the source still declares at `python/cocoindex/connectors/azure_blob/_source.py:55` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-052: Documented extra: _EntrySpec

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/localfs/_target.py:91
**Export:** _EntrySpec

**Issue:** `references/connectors-files.md:126` documents `_EntrySpec`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `_EntrySpec` is a documented extra, a name the source still declares at `python/cocoindex/connectors/localfs/_target.py:91` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-053: Documented extra: _FunctionDecorator

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:2185
**Export:** _FunctionDecorator

**Issue:** `references/component-api.md:217` documents `_FunctionDecorator`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `_FunctionDecorator` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:2185` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-054: Documented extra: _GraphHandle

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/neo4j/_target.py:131
**Export:** _GraphHandle

**Issue:** `references/connectors-graph.md:58` documents `_GraphHandle`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `_GraphHandle` is a documented extra, a name the source still declares at `python/cocoindex/connectors/neo4j/_target.py:131` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-056: Documented extra: _get_persisted_app_names

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:235
**Export:** _get_persisted_app_names

**Issue:** `references/settings-cli.md:141` documents `_get_persisted_app_names`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `_get_persisted_app_names` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:235` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-057: Documented extra: _load_app

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:409
**Export:** _load_app

**Issue:** `references/settings-cli.md:141` documents `_load_app`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `_load_app` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:409` outside the enumerated surface, and its documentation stays. Its documented signature was not checked against that declaration.

### GAP-058: Documented extra: auth_group

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1420
**Export:** auth_group

**Issue:** `references/internals.md:155` documents `auth_group`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `auth_group` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1420` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-059: Documented extra: auth_sign_in_group

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1425
**Export:** auth_sign_in_group

**Issue:** `references/internals.md:156` documents `auth_sign_in_group`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `auth_sign_in_group` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1425` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-060: Documented extra: auth_sign_out_group

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1430
**Export:** auth_sign_out_group

**Issue:** `references/internals.md:157` documents `auth_sign_out_group`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `auth_sign_out_group` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1430` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-061: Documented extra: build_child_path

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/component_ctx.py:413
**Export:** build_child_path

**Issue:** `references/internals.md:19` documents `build_child_path`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `build_child_path` is a documented extra, a name the source still declares at `python/cocoindex/_internal/component_ctx.py:413` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-062: Documented extra: canonical_module_name

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/memo_fingerprint.py:95
**Export:** canonical_module_name

**Issue:** `references/internals.md:92` documents `canonical_module_name`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `canonical_module_name` is a documented extra, a name the source still declares at `python/cocoindex/_internal/memo_fingerprint.py:95` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-063: Documented extra: check_not_in_process_live

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/live_component.py:84
**Export:** check_not_in_process_live

**Issue:** `references/internals.md:83` documents `check_not_in_process_live`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `check_not_in_process_live` is a documented extra, a name the source still declares at `python/cocoindex/_internal/live_component.py:84` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-064: Documented extra: cli

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:637
**Export:** cli

**Issue:** `references/internals.md:149` documents `cli`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `cli` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:637` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-065: Documented extra: create_core_component_processor

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:2448
**Export:** create_core_component_processor

**Issue:** `references/internals.md:78` documents `create_core_component_processor`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `create_core_component_processor` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:2448` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-066: Documented extra: deadline_for_engine

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:61
**Export:** deadline_for_engine

**Issue:** `references/internals.md:41` documents `deadline_for_engine`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `deadline_for_engine` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:61` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-067: Documented extra: declared_fingerprint

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_target.py:134
**Export:** declared_fingerprint

**Issue:** `references/connectors-files.md:773` documents `declared_fingerprint`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `declared_fingerprint` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:134` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-068: Documented extra: decode_stored_data_deps

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:265
**Export:** decode_stored_data_deps

**Issue:** `references/internals.md:32` documents `decode_stored_data_deps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `decode_stored_data_deps` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:265` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-069: Documented extra: default_env_lazy

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:658
**Export:** default_env_lazy

**Issue:** `references/internals.md:59` documents `default_env_lazy`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `default_env_lazy` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:658` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-070: Documented extra: default_env_loop

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:538
**Export:** default_env_loop

**Issue:** `references/internals.md:56` documents `default_env_loop`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `default_env_loop` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:538` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-071: Documented extra: default_env_sync

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:663
**Export:** default_env_sync

**Issue:** `references/internals.md:60` documents `default_env_sync`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `default_env_sync` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:663` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-072: Documented extra: default_token_path

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_drive/_oauth.py:136
**Export:** default_token_path

**Issue:** `references/connectors-files.md:653` documents `default_token_path`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `default_token_path` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_drive/_oauth.py:136` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-073: Documented extra: deserialize

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:533
**Export:** deserialize

**Issue:** `references/internals.md:112` documents `deserialize`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `deserialize` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:533` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-074: Documented extra: detect_code_language

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/text.py:20
**Export:** detect_code_language

**Issue:** `SKILL.md:259` documents `detect_code_language`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `detect_code_language` is a documented extra, a name the source still declares at `python/cocoindex/ops/text.py:20` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-075: Documented extra: display_mode

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/update_stats.py:47
**Export:** display_mode

**Issue:** `references/internals.md:140` documents `display_mode`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `display_mode` is a documented extra, a name the source still declares at `python/cocoindex/_internal/update_stats.py:47` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-076: Documented extra: doc_url

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_target.py:82
**Export:** doc_url

**Issue:** `references/connectors-files.md:770` documents `doc_url`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `doc_url` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:82` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-077: Documented extra: drop

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1298
**Export:** drop

**Issue:** `references/internals.md:153` documents `drop`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `drop` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1298` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-078: Documented extra: enable_strict_serialize

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:225
**Export:** enable_strict_serialize

**Issue:** `references/internals.md:105` documents `enable_strict_serialize`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `enable_strict_serialize` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:225` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-079: Documented extra: execute_in_subprocess

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/runner.py:249
**Export:** execute_in_subprocess

**Issue:** `references/internals.md:99` documents `execute_in_subprocess`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `execute_in_subprocess` is a documented extra, a name the source still declares at `python/cocoindex/_internal/runner.py:249` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-080: Documented extra: exponential_backoff

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:98
**Export:** exponential_backoff

**Issue:** `references/internals.md:46` documents `exponential_backoff`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `exponential_backoff` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:98` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-081: Documented extra: fingerprint_call

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/memo_fingerprint.py:667
**Export:** fingerprint_call

**Issue:** `references/internals.md:95` documents `fingerprint_call`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `fingerprint_call` is a documented extra, a name the source still declares at `python/cocoindex/_internal/memo_fingerprint.py:667` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-082: Documented extra: fn_ret_deserializer

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/function.py:2498
**Export:** fn_ret_deserializer

**Issue:** `references/internals.md:79` documents `fn_ret_deserializer`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `fn_ret_deserializer` is a documented extra, a name the source still declares at `python/cocoindex/_internal/function.py:2498` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-083: Documented extra: generate_id

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/id.py:31
**Export:** generate_id

**Issue:** `references/resources.md:119` documents `generate_id`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `generate_id` is a documented extra, a name the source still declares at `python/cocoindex/resources/id.py:31` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-084: Documented extra: generate_uuid

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/id.py:61
**Export:** generate_uuid

**Issue:** `references/resources.md:121` documents `generate_uuid`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `generate_uuid` is a documented extra, a name the source still declares at `python/cocoindex/resources/id.py:61` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-085: Documented extra: get_context_from_ctx

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/component_ctx.py:402
**Export:** get_context_from_ctx

**Issue:** `references/internals.md:18` documents `get_context_from_ctx`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_context_from_ctx` is a documented extra, a name the source still declares at `python/cocoindex/_internal/component_ctx.py:402` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-086: Documented extra: get_default_db_path

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/setting.py:12
**Export:** get_default_db_path

**Issue:** `references/internals.md:119` documents `get_default_db_path`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_default_db_path` is a documented extra, a name the source still declares at `python/cocoindex/_internal/setting.py:12` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-087: Documented extra: get_deserialize_fn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:527
**Export:** get_deserialize_fn

**Issue:** `references/internals.md:111` documents `get_deserialize_fn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_deserialize_fn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:527` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-088: Documented extra: get_event_loop_or_default

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:676
**Export:** get_event_loop_or_default

**Issue:** `references/internals.md:62` documents `get_event_loop_or_default`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_event_loop_or_default` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:676` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-089: Documented extra: get_multi_vector_schema

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:58
**Export:** get_multi_vector_schema

**Issue:** `references/resources.md:168` documents `get_multi_vector_schema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_multi_vector_schema` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:58` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-090: Documented extra: get_param_annotation

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:543
**Export:** get_param_annotation

**Issue:** `references/internals.md:113` documents `get_param_annotation`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_param_annotation` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:543` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-091: Documented extra: get_registered_environment_infos

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:203
**Export:** get_registered_environment_infos

**Issue:** `references/internals.md:52` documents `get_registered_environment_infos`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_registered_environment_infos` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:203` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-092: Documented extra: get_vector_schema

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/resources/schema.py:33
**Export:** get_vector_schema

**Issue:** `references/resources.md:167` documents `get_vector_schema`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `get_vector_schema` is a documented extra, a name the source still declares at `python/cocoindex/resources/schema.py:33` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-093: Documented extra: google_docs_sign_in

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1511
**Export:** google_docs_sign_in

**Issue:** `references/internals.md:160` documents `google_docs_sign_in`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `google_docs_sign_in` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1511` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-094: Documented extra: google_docs_sign_out

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1535
**Export:** google_docs_sign_out

**Issue:** `references/internals.md:161` documents `google_docs_sign_out`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `google_docs_sign_out` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1535` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-095: Documented extra: google_drive_sign_in

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1472
**Export:** google_drive_sign_in

**Issue:** `references/internals.md:158` documents `google_drive_sign_in`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `google_drive_sign_in` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1472` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-096: Documented extra: google_drive_sign_out

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1495
**Export:** google_drive_sign_out

**Issue:** `references/internals.md:159` documents `google_drive_sign_out`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `google_drive_sign_out` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1495` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-097: Documented extra: has_browser

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_drive/_oauth.py:441
**Export:** has_browser

**Issue:** `references/connectors-files.md:654` documents `has_browser`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `has_browser` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_drive/_oauth.py:441` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-098: Documented extra: has_deadline

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:93
**Export:** has_deadline

**Issue:** `references/internals.md:45` documents `has_deadline`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `has_deadline` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:93` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-099: Documented extra: in_subprocess

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/runner.py:304
**Export:** in_subprocess

**Issue:** `references/internals.md:100` documents `in_subprocess`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `in_subprocess` is a documented extra, a name the source still declares at `python/cocoindex/_internal/runner.py:304` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-100: Documented extra: index_terms

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:223
**Export:** index_terms

**Issue:** `references/ops.md:134` documents `index_terms`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `index_terms` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:223` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-101: Documented extra: init

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1357
**Export:** init

**Issue:** `references/internals.md:154` documents `init`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `init` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1357` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-102: Documented extra: is_live_component_class

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/live_component.py:210
**Export:** is_live_component_class

**Issue:** `references/internals.md:87` documents `is_live_component_class`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `is_live_component_class` is a documented extra, a name the source still declares at `python/cocoindex/_internal/live_component.py:210` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-103: Documented extra: is_not_set

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/typing.py:47
**Export:** is_not_set

**Issue:** `references/internals.md:135` documents `is_not_set`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `is_not_set` is a documented extra, a name the source still declares at `python/cocoindex/_internal/typing.py:47` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-104: Documented extra: ls

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:666
**Export:** ls

**Issue:** `references/internals.md:150` documents `ls`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `ls` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:666` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-105: Documented extra: make_deserialize_fn

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:403
**Export:** make_deserialize_fn

**Issue:** `references/internals.md:109` documents `make_deserialize_fn`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `make_deserialize_fn` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:403` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-106: Documented extra: match_code

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:207
**Export:** match_code

**Issue:** `references/ops.md:133` documents `match_code`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `match_code` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:207` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-107: Documented extra: next_id

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/component_ctx.py:537
**Export:** next_id

**Issue:** `references/internals.md:20` documents `next_id`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `next_id` is a documented extra, a name the source still declares at `python/cocoindex/_internal/component_ctx.py:537` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-108: Documented extra: qualified_name

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:390
**Export:** qualified_name

**Issue:** `references/internals.md:108` documents `qualified_name`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `qualified_name` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:390` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-109: Documented extra: read_back

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_reader.py:101
**Export:** read_back

**Issue:** `references/connectors-files.md:766` documents `read_back`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `read_back` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_reader.py:101` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-110: Documented extra: readable_path

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/update_stats.py:56
**Export:** readable_path

**Issue:** `references/internals.md:141` documents `readable_path`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `readable_path` is a documented extra, a name the source still declares at `python/cocoindex/_internal/update_stats.py:56` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-111: Documented extra: register_not_memo_keyable

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/memo_fingerprint.py:443
**Export:** register_not_memo_keyable

**Issue:** `references/memoization.md:40` documents `register_not_memo_keyable`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `register_not_memo_keyable` is a documented extra, a name the source still declares at `python/cocoindex/_internal/memo_fingerprint.py:443` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-112: Documented extra: remaining_seconds

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:88
**Export:** remaining_seconds

**Issue:** `references/internals.md:44` documents `remaining_seconds`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `remaining_seconds` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:88` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-113: Documented extra: render_match

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/code.py:270
**Export:** render_match

**Issue:** `references/ops.md:135` documents `render_match`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `render_match` is a documented extra, a name the source still declares at `python/cocoindex/ops/code.py:270` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-114: Documented extra: reset_default_env_for_tests

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:667
**Export:** reset_default_env_for_tests

**Issue:** `references/internals.md:61` documents `reset_default_env_for_tests`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `reset_default_env_for_tests` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:667` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-115: Documented extra: resolve_awaitables_sync

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/context_keys.py:28
**Export:** resolve_awaitables_sync

**Issue:** `references/internals.md:24` documents `resolve_awaitables_sync`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `resolve_awaitables_sync` is a documented extra, a name the source still declares at `python/cocoindex/_internal/context_keys.py:28` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-116: Documented extra: resolve_entities

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/ops/entity_resolution/__init__.py:491
**Export:** resolve_entities

**Issue:** `references/ops.md:268` documents `resolve_entities`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `resolve_entities` is a documented extra, a name the source still declares at `python/cocoindex/ops/entity_resolution/__init__.py:491` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-117: Documented extra: restore

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:72
**Export:** restore

**Issue:** `references/internals.md:42` documents `restore`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `restore` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:72` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-118: Documented extra: retry_transient

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:134
**Export:** retry_transient

**Issue:** `references/internals.md:47` documents `retry_transient`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `retry_transient` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:134` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-119: Documented extra: serialize

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:507
**Export:** serialize

**Issue:** `references/internals.md:110` documents `serialize`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `serialize` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:507` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-120: Documented extra: short

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_target.py:110
**Export:** short

**Issue:** `references/connectors-files.md:772` documents `short`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `short` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:110` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-121: Documented extra: show

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:754
**Export:** show

**Issue:** `references/internals.md:151` documents `show`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `show` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:754` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-122: Documented extra: split_cause

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/batching.py:86
**Export:** split_cause

**Issue:** `references/internals.md:10` documents `split_cause`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `split_cause` is a documented extra, a name the source still declares at `python/cocoindex/_internal/batching.py:86` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-123: Documented extra: start_sync

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:643
**Export:** start_sync

**Issue:** `references/internals.md:57` documents `start_sync`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `start_sync` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:643` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-124: Documented extra: stop_sync

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/environment.py:649
**Export:** stop_sync

**Issue:** `references/internals.md:58` documents `stop_sync`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `stop_sync` is a documented extra, a name the source still declares at `python/cocoindex/_internal/environment.py:649` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-125: Documented extra: strip_non_existence_type

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:559
**Export:** strip_non_existence_type

**Issue:** `references/internals.md:114` documents `strip_non_existence_type`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `strip_non_existence_type` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:559` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-126: Documented extra: tag_of

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/google_docs/_target.py:97
**Export:** tag_of

**Issue:** `references/connectors-files.md:771` documents `tag_of`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `tag_of` is a documented extra, a name the source still declares at `python/cocoindex/connectors/google_docs/_target.py:97` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-127: Documented extra: to_file_path

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/connectors/localfs/_common.py:69
**Export:** to_file_path

**Issue:** `references/connectors-files.md:147` documents `to_file_path`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `to_file_path` is a documented extra, a name the source still declares at `python/cocoindex/connectors/localfs/_common.py:69` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-128: Documented extra: unregister_memo_type

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/memo_fingerprint.py:465
**Export:** unregister_memo_type

**Issue:** `references/memoization.md:40` documents `unregister_memo_type`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `unregister_memo_type` is a documented extra, a name the source still declares at `python/cocoindex/_internal/memo_fingerprint.py:465` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-129: Documented extra: unwrap_element_type

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/serde.py:578
**Export:** unwrap_element_type

**Issue:** `references/internals.md:115` documents `unwrap_element_type`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `unwrap_element_type` is a documented extra, a name the source still declares at `python/cocoindex/_internal/serde.py:578` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-130: Documented extra: update

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/cli.py:1184
**Export:** update

**Issue:** `references/internals.md:152` documents `update`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `update` is a documented extra, a name the source still declares at `python/cocoindex/cli.py:1184` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-131: Documented extra: validate_data_deps_async

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:380
**Export:** validate_data_deps_async

**Issue:** `references/internals.md:34` documents `validate_data_deps_async`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_data_deps_async` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:380` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-132: Documented extra: validate_data_deps_sync

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:364
**Export:** validate_data_deps_sync

**Issue:** `references/internals.md:33` documents `validate_data_deps_sync`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_data_deps_sync` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:364` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-133: Documented extra: validate_stored_data_deps

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/data_dep.py:395
**Export:** validate_stored_data_deps

**Issue:** `references/internals.md:35` documents `validate_stored_data_deps`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `validate_stored_data_deps` is a documented extra, a name the source still declares at `python/cocoindex/_internal/data_dep.py:395` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-134: Documented extra: without_deadline

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/deadline.py:82
**Export:** without_deadline

**Issue:** `references/internals.md:43` documents `without_deadline`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `without_deadline` is a documented extra, a name the source still declares at `python/cocoindex/_internal/deadline.py:82` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-135: Documented extra: wrap_batch_fn_async

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/batching.py:96
**Export:** wrap_batch_fn_async

**Issue:** `references/internals.md:11` documents `wrap_batch_fn_async`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `wrap_batch_fn_async` is a documented extra, a name the source still declares at `python/cocoindex/_internal/batching.py:96` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-136: Documented extra: wrap_batch_fn_sync

**Severity:** Info
**Category:** Structural (observation)
**Source:** python/cocoindex/_internal/batching.py:107
**Export:** wrap_batch_fn_sync

**Issue:** `references/internals.md:12` documents `wrap_batch_fn_sync`, which the enumerated source API surface lacks and the source still declares

**Remediation:** No change: `wrap_batch_fn_sync` is a documented extra, a name the source still declares at `python/cocoindex/_internal/batching.py:107` outside the enumerated surface, and its documentation stays. Signature scoring compares its documented signature with its declaration in the source.

### GAP-138: multi-denominator reporting: barrel vs documented surface

**Severity:** Info
**Category:** Coverage (multi-denominator)
**Source:** skills/oms-cocoindex/1.4.0/oms-cocoindex/metadata.json

**Issue:** barrel=412, documented=543

**Remediation:** No action required: the barrel and the documented surface measure different sets by design, and the report records both counts.

### GAP-139: Provenance line not verified for CodeAst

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
| 1 | I've got a folder of about 10k docs that changes every day. can you write something in python that splits and embeds them into our vector database, and only redoes the files that actually changed instead of the whole lot every night? | oms-cocoindex (high) | PASS |
| 2 | our nightly job that pulls files out of a cloud bucket and loads rows into the warehouse recomputes everything from scratch and it's killing our bill. can you rework it so it only touches what's new, and also gets rid of the rows when the source file goes away? | oms-cocoindex (high) | PASS |
| 3 | hey so right now our search index gets rebuilt once a day. I need it to stay current as new messages come in off our event stream, how would I set that up in python? | oms-cocoindex (high) | PASS |

Catalog: the 4 skills in the skills output folder. The prompts are synthesized, since SKILL.md holds no conversational prompt. Each went to its own router with no file or shell tool.

## Claim Checks (advisory)

Deterministic checks of the package against itself: no model ran and nothing was fetched. They are advice: no finding here changes the score, the verdict, the hard gate or the exit code, and none is in the Gap Report.

- **Checked:** package disagrees with itself (tier count, item total, T2 annotations, list count, corrected count); doc provenance not pinned (moving branch in doc_sources, moving branch in a citation, unversioned docs page); history stated as present (older version stated as current, contradicted by a later note)
- **Findings:** package disagrees with itself 0, doc provenance not pinned 0, history stated as present 0

No claim-check findings.
