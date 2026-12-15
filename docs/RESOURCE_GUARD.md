# Resource Guard (Common)

Resource Guard is a reusable, versioned guard for safe local development with AI agents.
It implements three layers:

1. Agent Policy (`templates/AGENTS-resource-guard.md`).
2. Resource Guard wrapper (`tools/resource-guard`).
3. OS-level enforcement via systemd scope/cgroup v2 (when controllers are delegated).

## Installation

1. Copy `tools/resource-guard/` into the target repository or keep it in this shared location.
2. Ensure Python 3.10+ is available.
3. Make the wrapper executable: `chmod +x tools/resource-guard/resource-guard`.
4. Optional: symlink `tools/resource-guard/resource-guard` to `~/.local/bin/resource-guard`.
5. Select or create a JSON config (see `config/default.json` and `config/examples/`).

## Usage

Preflight only:

```bash
resource-guard preflight --config tools/resource-guard/config/default.json
```

Run a guarded command:

```bash
resource-guard run --project MyProject --task T-1 --category build \
  --config tools/resource-guard/config/default.json -- make -j2
```

The `--` separator is optional; everything after the options is treated as the command.

## Exit codes

- `0` success
- `2` blocked by resource policy (preflight/lock)
- `3` timeout
- `4` required cgroup/systemd mechanism unavailable
- `80` lock busy (`BLOCKED_RESOURCE`)
- `90` stopped due to critical resource condition

## Resource policy

Defaults:

- One heavy operation across participating repositories (flock).
- `CPUQuota=400%` (only if CPU controller is delegated).
- `MemoryHigh=3 GiB`, `MemoryMax=4 GiB`, `MemorySwapMax=512 MiB`.
- `TasksMax=1024`.
- Minimum `MemAvailable` before start: 5 GiB.
- Critical `MemAvailable`: 3 GiB.
- Swap admission threshold: 80%; stop threshold: 90%.
- Minimum free disk: 15 GiB.
- Monitoring interval: 3 seconds.

Stricter limits from RESOURCE-GUARD-001 are preserved: no automatic limit increases, no swap disabling, no cache clearing, no killing unrelated processes.

## Degraded mode

On this host user delegation exposes only `memory` and `pids` controllers.
CPU and IO quotas are not enforced unless delegation is configured.
By default CPU/IO are optional; missing optional controllers are recorded in the log as `degraded`.
If a required controller is missing, the guard fails closed with exit code `4`.

## Logs

Structured JSONL log. Fields include timestamp, project, task ID, duration, peaks, exit status, stop reason, degraded controllers.
Command arguments are not logged to avoid leaking credentials (only program name and argc).

## Rollback

- Stop using the wrapper; direct commands remain possible.
- Remove symlink and tool directory.
- Logs can be deleted; they are local state.
- No system settings are changed by the guard.

## CI-first

Local runs are for fast, targeted checks. Full test suites and heavy builds belong in GitHub Actions.
