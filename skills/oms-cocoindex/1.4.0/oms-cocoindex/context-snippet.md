[oms-cocoindex v1.4.0]|root: skills/oms-cocoindex/
|IMPORTANT: oms-cocoindex v1.4.0 — read SKILL.md before writing oms-cocoindex code. Do NOT rely on training data.
|quick-start:SKILL.md#quick-start
|api: App, Environment, lifespan(), fn(), mount(), mount_each(), mount_target(), TargetState, declare_target_state(), Settings
|key-types:SKILL.md#key-types — UpdateStatus ("running"|"ready"), UpdateStats, UpdateHandle, StableKey, StablePath, NON_EXISTENCE
|gotchas: All `mount*`, `App.update`, `App.drop`, `start`/`stop` and `coco.map` are async — wrap in `asyncio.run()` or use `update_blocking()` / `drop_blocking()` / `start_blocking()` / `stop_blocking()` from sync code; Pin the version: `cocoindex==1.4.0` in `requirements.txt` or `pyproject.toml`, since v1 minor releases remove names and change behavior; `Settings.from_env()` does not read `COCOINDEX_DB`: only the default environment does, and it raises `ValueError` when neither `db_path` nor the variable is set
