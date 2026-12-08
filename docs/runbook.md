# Runbook: a deploy went bad, what do I do

Service: `demo` on Nomad. Deploys run from GitHub Actions (job `deploy`, on the self-hosted runner labelled `nomad-lab`).

## 1. How you know a deploy went bad

- The `deploy` job in GitHub Actions is red. `nomad job run` exits with an error when the deployment does not succeed.
- Or: `nomad job status demo` shows a latest deployment with `Unhealthy` above 0, or a status of `failed`.

## 2. Look first (changes nothing)

```bash
nomad job status demo
nomad job deployments demo
nomad job history demo | grep -E "^Version|^Stable"
```

| Command | What it tells you |
|---|---|
| `nomad job status demo` | The latest deployment and the running copies |
| `nomad job deployments demo` | Every deployment and why it failed |
| `nomad job history demo` | Every version. `Stable = true` means that version was healthy |

If the deploy used a new image, the old copies are not touched while the canary is tested. Check that they are still serving before you do anything else.

## 3. If Nomad is already rolling back

The job has `auto_revert = true`. When a deployment fails, Nomad creates a new version with the last good settings by itself, and stops the canary.
This happens when the progress deadline runs out (`progress_deadline = "4m"` in `nomad/demo.nomad.hcl`). In the lab, the canary was removed about 4 minutes after it started (see `evidence/canary_live.txt`).
Do nothing and wait, unless that time is well past and nothing has happened.

## 4. Roll back by hand (faster)

1. Find the last stable version number (the newest one with `Stable = true`) from the history command above.
2. Run:

```bash
time nomad job revert demo <version>
```

In the lab this took about 14 seconds, and the command waited until the new deployment was successful (`evidence/manual_rollback.png`).

3. Check: `nomad job status demo` shows a successful latest deployment and 2 running copies.

Notes:
- A revert creates a new version number. It does not delete the broken one.

## 5. If the revert fails, or the old image is gone from GHCR

Not tested in the lab. The Nomad documentation for `job revert` does not describe what happens when the old version cannot start, so the steps below are the safe order to try, not a proven recipe.

1. Stop retrying the same command. Run `nomad job status demo` and check which copies are still running and whether they are healthy. In a canary deploy the old copies are usually still serving.
2. If the old copies are healthy, leave them alone. You have time. Go to step 4.
3. Check that the old image still exists. On the Nomad machine, run `docker pull ghcr.io/<owner>/nomad-canary:<commit ID>`, using the commit ID of the last good deploy (see `git log` and the GitHub run). If the pull fails, the image is gone.
4. Fix forward instead of reverting: make a pull request that reverts the bad change in git. When it merges to `main`, CI builds a new good image and the pipeline deploys it.
5. If nothing is serving, or the pull request cannot be merged in time, tell your supervisor now.
6. Afterwards, write down what failed, the version numbers involved and the times, so the next person can follow the same path.

## 6. Find the cause (after the service is safe)

```bash
nomad alloc status <alloc-id>
```

Look at `Recent Events` and the health check. Not tried in the lab: `nomad alloc logs <alloc-id>` for the app's own output.
Common causes to check: wrong health check path, wrong image tag, app not listening on the expected port.

## 7. Things to remember

- Do not push a new deploy on top of a broken one before you understand why it broke.
- Keep old images in the registry. A revert needs the old image to exist.
- Tag images by commit ID, and never reuse a tag. The broken demo build is tagged `<commit ID>-broken` so it cannot overwrite the good image.
- The runner terminal (`./run.sh` in `~/actions-runner`) must be running, or deploys wait forever.
- Nomad and Consul must be running (`scripts/setup.sh` starts them).

## 8. Evidence from the lab demo

| Case | Result |
|---|---|
| Broken image on 2 copies, nobody touching it | One canary was created (`Canaries 1`). It failed its health check while the 2 old copies kept passing. Nomad removed the canary after the 4-minute progress deadline and rolled back. See `evidence/canary_deploy_log.png` and `evidence/canary_live.txt` |
| Manual `nomad job revert` | About 14 seconds until healthy (`evidence/manual_rollback.png`) |
| CI | The `deploy` job turns red when the deployment fails (`evidence/red_deploy_job.png`) |