# Checklist: reviewing the `update` settings of a Nomad job

For each question, find the setting in the job file (or note that the default applies) and compare it with the recommended value.
Recommended values are a starting point for a normal service job. "Lab" means what this repo uses. Defaults and rules come from the Nomad `update` documentation: https://developer.hashicorp.com/nomad/docs/job-specification/update

| # | Question | Recommended value | Why (one line) |
|---|---|---|---|
| 1 | Is there an `update` block? | Yes, written out for every service job | The defaults are Nomad's choice, not yours |
| 2 | Is `auto_revert` on? | `true` (default is `false`) | Without it, a failed deploy stays failed until a person acts |
| 3 | Does the service have a health check? | Yes: an HTTP check on a page that proves the app works | The deploy is then judged on the app answering, not only on the container starting |
| 4 | Does the check test the right thing? | The page and port the app really serves (lab: `/health` on the app port) | A wrong page fails a good app or passes a broken one |
| 5 | Is `canary` set? | `1` or more (lab: `1`) | A canary tests the new image on an extra copy while the old copies keep serving |
| 6 | Is `auto_promote` decided on purpose? | `true` if a pipeline must finish alone, `false` if a person must approve | If `false`, the deploy waits for `nomad deployment promote`, and a CI step waits too. With several groups, all must be `true` |
| 7 | Is `healthy_deadline` long enough? | Longer than the slowest normal start, including the first pull of a new image on a clean node (lab: `2m`) | Too short fails good deploys, too long delays the alarm. The docs do not say whether pull time counts, so test on a node without the image |
| 8 | Is `min_healthy_time` long enough? | At least the default `10s`, longer for slow-failing apps (lab: `10s`) | It catches a copy that starts fine and breaks seconds later |
| 9 | Is `progress_deadline` longer than `healthy_deadline`? | Yes. A non-zero value must be greater than `healthy_deadline` (lab: `4m` against `2m`). Default is `10m` | It sets how long a bad deploy runs before Nomad rolls back. `0` means the first unhealthy copy fails the deployment (docs wording) |
| 10 | Is `max_parallel` sensible? | `1` for small groups (default). Never `0` if you want rollbacks | `0` means forced updates instead of deployments, so there is no deployment to roll back |
| 11 | Is the setting at the right level? | Set it in one place. A group `update` block overrides the job-level one | The docs say the blocks are merged, with the group taking precedence, so a group can silently undo a job-level `auto_revert` |
| 12 | Do `restart` and `reschedule` fit inside the deadlines? | Total restart time well under `progress_deadline` (lab values were copied, not tuned) | A copy that keeps restarting can delay the verdict. This is my reasoning, not tested |
| 13 | Are there at least 2 copies? | `count` of 2 or more (lab: `2`) | If one copy fails, the others keep serving, and the canary is one copy out of several |
| 14 | How are images tagged? | By commit ID. Never `latest`. Never overwrite a tag (the lab's broken build uses `<commit>-broken`) | A revert re-runs the old job version with its old tag, so that tag must still mean the same good image |
| 15 | Are old images kept? | Yes, for as long as a revert to that version might be needed | If the old image is gone from the registry, the revert cannot start it. The docs do not describe this case, and it was not tested in the lab |
| 16 | Does the CI deploy step fail when the deploy fails? | Use `nomad job run` without `-detach` and without a `sleep`. It waits and exits with an error on a failed deployment | Lab: the `deploy` job turned red |
| 17 | Was the rollback tested? | Yes: a broken image on 2 or more copies, with the time written down | A rollback nobody has tried is a guess |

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