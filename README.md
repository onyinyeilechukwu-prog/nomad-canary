# nomad-canary

A demo service that deploys to Nomad as a canary and rolls back by itself when its health check fails.

Push to `main` -> GitHub Actions builds and pushes the image -> a self-hosted runner deploys it to Nomad -> Nomad starts a canary (one extra new copy next to the old copies), waits for it to be healthy, promotes it, or throws it away and rolls back.

## What is in the repo

| Path | What it is |
|---|---|
| `app/` | The demo service (nginx with a `/health` page) and its Dockerfile. A build setting, `HEALTH_CODE`, decides what `/health` answers (200 normally, 500 for the broken demo build) |
| `nomad/demo.nomad.hcl` | The Nomad job: 2 copies, canary 1, auto revert, `healthy_deadline` 2m, `progress_deadline` 4m, Consul health check |
| `.github/workflows/ci.yml` | Build, test, push the image, then deploy. It has a manual "broken" switch for the demo |
| `scripts/setup.sh` | One-command lab setup |
| `docs/runbook.md` | A deploy went bad, what do I do |
| `docs/update-checklist.md` | Questions for reviewing any Nomad job's `update` settings, and a comparison of 7 real job specs |
| `evidence/` | Proof from the lab demo (see "Evidence" below) |

## You need

- Linux or WSL2, with Docker, Nomad and Consul installed (the lab used Nomad 2.1.1 and Consul 2.1.0)
- A GitHub repo with Actions on, and its own container registry (the lab used GHCR)

## One-command setup

```bash
scripts/setup.sh <image-tag>
```

This starts Consul and Nomad in dev mode if they are not running, waits until they are ready, and deploys the job. The image tag is a commit ID that CI has already built and pushed (for example `git rev-parse HEAD` on `main`).

If you use your own registry, change the image name in `nomad/demo.nomad.hcl`.

## Image tags

- A normal build is tagged with the commit ID.
- The broken demo build is tagged `<commit ID>-broken`, so it never overwrites the good image of the same commit. A revert can then still pull the good image.
- Keep old images in the registry. A revert needs the old image to exist.

## Connect the pipeline (once)

The deploy job runs on a self-hosted runner, because GitHub's servers cannot reach a Nomad on your own machine.

1. In the repo: Settings > Actions > Runners > New self-hosted runner. Choose Linux, x64, and follow the page's download steps.
2. When you run `./config.sh`, use these answers:
   - Runner group: press Enter (default).
   - Runner name: `wsl-lab` (any name works).
   - Additional labels: **`nomad-lab`**. The workflow asks for this exact label (`runs-on: [self-hosted, nomad-lab]`). If the label is different, the deploy job waits forever.
   - Work folder: press Enter (default).
3. The token on that page is a secret and expires quickly. Type it only in your own terminal. Never put it in the repo or in chat.
4. Start the runner with `./run.sh` and keep that terminal open. In the Runners page it should show `Idle`.
5. The repo is public, so in Settings > Actions > General choose "Require approval for all outside collaborators".

Variables and secrets:

- No secrets are needed in the repo. The workflow uses the built-in `GITHUB_TOKEN` to push the image.
- No variables are needed. (The workflow can read an optional repo variable `HEALTH_PATH` to change the health check page. If it does not exist, the check uses `/health`. The demo no longer needs it.)

The deploy job only runs on pushes to `main` and on manual runs on `main`, never on pull requests. Nomad and Consul must be running on the same machine as the runner (`scripts/setup.sh` starts them).

## Try a broken deploy

A job's first deploy has no canary, so deploy a good version first. Check that `nomad job status demo` shows 2 healthy copies.

1. In the repo: Actions > Build and push > Run workflow. Choose branch `main`, tick **broken**, and run it.
2. The workflow builds an image whose `/health` answers 500 (tag `<commit ID>-broken`), checks that it does, pushes it, and deploys it.
3. Watch the `deploy` step log. Nomad starts one new copy, the canary. The deployment table shows `Canaries 1` and `Placed 1`. The two old copies are not touched.
4. The canary fails its health check. After the progress deadline (4 minutes), Nomad stops the canary and rolls back by itself, and the `deploy` job turns red.
5. To roll back by hand instead, see `docs/runbook.md`.

In the lab, the canary was removed about 4 minutes after it started, and a manual `nomad job revert` took about 14 seconds until healthy.

## Evidence

| File | What it shows |
|---|---|
| `evidence/canary_deploy_log.png` | The deploy log of a broken-image deploy (GitHub run 48123760944): only one new copy is created. The table shows `Canaries 1` and `Placed 1`. The deploy fails and rolls back |
| `evidence/canary_live.txt` | A recording every 20 seconds (2026-12-08, 18:51 to 19:00). Two old copies stay `passing` while a third copy, the canary, is `critical`. Then the canary is removed |
| `evidence/red_deploy_job.png` | The red `deploy` job after a failed rollout (an earlier demo, 2026-12-04) |
| `evidence/nomad_rollback.png` | Nomad output of an automatic rollback (first demo, 2026-11-26) |
| `evidence/manual_rollback.png` | `time nomad job revert demo 4`: about 14 seconds until healthy (first demo, 2026-11-26) |
