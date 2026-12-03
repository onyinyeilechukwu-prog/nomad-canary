# Checklist: reviewing the `update` settings of a Nomad job

1. Is there an `update` block at all?
2. Is `auto_revert = true`?
3. Does the job have a real health check (`check` in the `service` block)?
4. Does the health check test the page or port that proves the app works?
5. Is `canary` set (a count, not a percent)?
6. If `canary` is set, is `auto_promote` decided on purpose?
7. Is `healthy_deadline` longer than the app's real start time?
8. Is `min_healthy_time` long enough to catch a copy that starts and then breaks?
9. Is `progress_deadline` a time the team is willing to wait for a bad deploy to roll back?
10. Is `max_parallel` sensible for the size of the group?
11. Do `restart` and `reschedule` fit with the deadlines?
12. Does the CI deploy step fail when the deploy fails?
13. Was the rollback tested with a deliberately broken deploy, and was the time written down?

# Comparison: update settings in real Nomad job specs

Checked on 2026-12-03. Columns follow `docs/update-checklist.md`.

## Where the specs come from

The Nomad Pack community registry, a public repo of ready-made Nomad jobs: https://github.com/hashicorp/nomad-pack-community-registry (commit `7a9eee6c26cbcfa7907b1bf170662e85dcb98e1c`). All 7 jobs below are `service` jobs.

These files are templates. Some settings are placeholders filled from a pack variable, so the table shows the pack's **default** value. A user can change it.
Where a job has no setting, Nomad's own default applies (from the Nomad `update` documentation): `auto_revert = false`, `canary = 0`, `healthy_deadline = 5m`, `progress_deadline = 10m`.

## Table

| # | Job (pack) | `update` block? | `auto_revert` | `canary` | `healthy_deadline` | `progress_deadline` | Lacks `auto_revert`? | Lacks `canary`? |
|---|---|---|---|---|---|---|---|---|
| 1 | hello_world | No | not set (false) | not set (0) | default 5m | default 10m | **YES** | **YES** |
| 2 | hashicups | No | not set (false) | not set (0) | default 5m | default 10m | **YES** | **YES** |
| 3 | haproxy | No | not set (false) | not set (0) | default 5m | default 10m | **YES** | **YES** |
| 4 | redis | Yes | true (default) | not set (0) | 5m (default) | 10m (default) | no | **YES** |
| 5 | wordpress (3 groups: mariadb, wordpress, phpmyadmin) | Yes, each group | true (default) | not set (0) | 5m (default) | 10m (default) | no | **YES** |
| 6 | tfe_fdo_nomad (`tfe.nomad.tpl`) | Yes | not set (false) | not set (0) | 12m | 15m | **YES** | **YES** |
| 7 | rabbitmq | Yes, but only `max_parallel = 1` | not set (false) | not set (0) | default 5m | default 10m | **YES** | **YES** |

## What the table shows

- **5 of 7** jobs lack `auto_revert`: 1, 2, 3, 6, 7.
- **7 of 7** jobs lack `canary`. None of them uses it.
- Three jobs (1, 2, 3) have no `update` block at all, so nobody chose their update behaviour.
- Job 7 has an `update` block, but it sets only one value, so it adds no safety.
- Jobs 4 and 5 set `auto_revert = true`, but only as the pack default. No rollback test is mentioned in these packs.
- `rabbitmq` has no job-level `type` line, so Nomad's default (`service`) applies.

## Nomad documentation examples (for comparison)

These are partial snippets from the Nomad documentation, not full jobs, so they are not in the count above.

| Example (page) | `auto_revert` | `canary` | `auto_promote` |
|---|---|---|---|
| Rolling update, job `geo-api-server` | not set | not set | not set |
| Rolling update, auto-revert example | true | not set | not set |
| Canary example, job `docs` | true | 1 | false |
| Blue/green example, job `docs` | true | 5 | false |

Docs pages: https://developer.hashicorp.com/nomad/docs/job-declare/strategy/rolling and https://developer.hashicorp.com/nomad/docs/v1.11.x/job-declare/strategy/blue-green-canary

## How this was checked

Every `*.nomad.tpl` file in the registry's `packs` folder was scanned for a job-level `type` and for `update` blocks. Seven `service` jobs were then chosen to cover different cases (no `update` block, an `update` block with and without `auto_revert`, and a block with only one setting). The values were read from the template and, where a placeholder was used, from the pack's `variables.hcl` file.

## Limits

- Only one source repo was used, and the 7 jobs were chosen by me, so the counts are not a statistic about all Nomad jobs.
- Defaults can be overridden when a pack is run, so the table shows what the packs ship with, not what any cluster runs.