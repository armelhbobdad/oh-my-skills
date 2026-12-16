[oms-cognee v1.6.2]|root: skills/oms-cognee/
|IMPORTANT: oms-cognee v1.6.2 — read SKILL.md before writing oms-cognee code. Do NOT rely on training data.
|quick-start:SKILL.md#quick-start
|api: add(), cognify(), search(), memify(), remember(), recall(), improve(), forget(), serve(), run_migrations()
|key-types:SKILL.md#key-types — SearchType (20 modes, HYBRID_COMPLETION default), RememberResult, DataPoint, Drop
|gotchas: low_level is not a top-level name but `from cognee.low_level import DataPoint, setup` still works; cognee.run_startup_migrations is GONE in v1.6.2 (AttributeError) — use cognee.run_migrations(); cognee.delete is DEPRECATED since v0.3.9 (use cognee.forget or cognee.datasets.delete_data)
