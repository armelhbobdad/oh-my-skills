[oms-cognee v1.6.14]|root: skills/oms-cognee/
|IMPORTANT: oms-cognee v1.6.14 — read SKILL.md before writing oms-cognee code. Do NOT rely on training data.
|quick-start:SKILL.md#quick-start
|api: add(), cognify(), search(), remember(), recall(), improve(), forget(), serve(), run_migrations(), update()
|key-types:SKILL.md#key-types — SearchType (22 modes, HYBRID_COMPLETION default), RememberResult, DataPoint, Drop
|gotchas: low_level is not a top-level name but `from cognee.low_level import DataPoint, setup` still works; cognee.delete is DEPRECATED since v0.3.9 (use cognee.forget or cognee.datasets.delete_data); `cognee.memify()` is deprecated and removed in the next release: it emits a FutureWarning and, given no tasks, runs nothing and returns {} — use `cognee.improve()` or `cognee.run_custom_pipeline()`
