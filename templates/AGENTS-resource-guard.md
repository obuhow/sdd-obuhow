# Resource Guard section for AGENTS.md

## CI-first and resource safety

- Prefer CI for full test suites, heavy builds, long experiments, and load tests.
- Locally run only fast, targeted checks.
- For any heavy local operation use Resource Guard:

```bash
resource-guard run --project <project> --task <task-id> --category <build|test|witness> \
  --config <path>/config/default.json -- <command>
```

- One heavy operation at a time across all repositories for the current user.
- Do not bypass Resource Guard. Do not raise limits, disable swap, clear caches, or kill unrelated processes.
- If Resource Guard returns `BLOCKED_RESOURCE` or `80`, do not retry in a loop; report the blocker.
- If cgroup controllers are unavailable, treat the environment as degraded and do not claim hard enforcement.

## Thresholds (initial)

- Min MemAvailable before start: 5 GiB; critical: 3 GiB.
- Swap admission: 80%; stop: 90%.
- Min free disk: 15 GiB.
- CPU quota: 400% when controller is available.
- Memory high/max/swap: 3 GiB / 4 GiB / 512 MiB.
