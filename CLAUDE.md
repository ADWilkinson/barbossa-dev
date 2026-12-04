# Legacy Barbossa Python developer

The active personal orchestrator lives at `~/projects/personal/barbossa-company-agent`. This repository's schedules, authentication notes and version history describe the older Python implementation. Check current units and configuration before operating it. Keep inactive agents stopped.

Read current configuration for runtime modes, schedules, repository permissions and `do_not_touch` boundaries. Preserve non-root containers and deployment isolation.

For source validation, use the tests in `tests/`. Inspect `scripts/validate.py` before running its credential or network checks. Source work must not launch agents, restart containers or generate or install cron.

Use variable names and non-secret status checks. Never print `.env`, authenticated environment dumps, `gh auth token` or secret values. Use the approved credential recovery path and obtain authority for secret or permission changes.

Issue creation, notifications, merges and runtime changes require authority for the affected target. Verify their effects independently.
