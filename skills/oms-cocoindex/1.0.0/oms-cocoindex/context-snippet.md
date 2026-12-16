[oms-cocoindex v1.0.0]|root: skills/oms-cocoindex/
|IMPORTANT: oms-cocoindex v1.0.0 — read SKILL.md before writing oms-cocoindex code. Do NOT rely on training data.
|quick-start:SKILL.md#quick-start
|api: App, Environment, lifespan(), fn(), mount(), mount_each(), mount_target(), TargetState, declare_target_state(), Settings
|key-types:SKILL.md#key-types — UpdateStatus ("running"|"ready"), UpdateStats, UpdateHandle, StableKey, StablePath, NON_EXISTENCE
|gotchas: v0.3.37's `QueryInfo.similarity_metric` field is removed; cocoindex v1.0.0 does NOT preserve API stability across minor versions despite the 1.0 tag (0.3 → 1.0 was a wholesale rewrite): pin it in `requirements.txt` / `pyproject.toml`; All `mount*`, `App.update`, `App.drop`, `start`/`stop` and `coco.map` are async — wrap in `asyncio.run()` or use `update_blocking()` / `drop_blocking()` / `start_blocking()` / `stop_blocking()` from sync code
