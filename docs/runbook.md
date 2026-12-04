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

## 3. If Nomad is already rolling back

The job has `auto_revert = true`. When a deployment fails, Nomad creates a new version with the last good settings by itself.
This happens when the progress deadline runs out (`progress_deadline = "4m"` in `nomad/demo.nomad.hcl`). In the lab it took about 4 minutes 22 seconds, measured as the time the `deploy` step ran until it failed. With Nomad's default of 10 minutes it took about 10 minutes.
Do nothing and wait, unless that time is well past and nothing has happened.

## 4. Roll back by hand (faster)

1. Find the last stable version number (the newest one with `Stable = true`) from the history command above.
2. Run:

```bash
time nomad job revert demo <version>
```

In the lab this took about 14 seconds, and the command waited until the new deployment was successful.

3. Check: `nomad job status demo` shows a successful latest deployment and one running copy.

Notes:
- A revert creates a new version number (reverting to 4 created version 6). It does not delete the broken one.
- If you revert while a deploy is still running, that deployment is cancelled and the `deploy` job in GitHub turns red. That is expected.

## 5. Find the cause (after the service is safe)

```bash
nomad alloc status <alloc-id>
```

Look at `Recent Events` and the health check. Not tried in the lab: `nomad alloc logs <alloc-id>` for the app's own output.
Common causes to check: wrong health check path, wrong image tag, app not listening on the expected port.

## 6. Things to remember

- Do not push a new deploy on top of a broken one before you understand why it broke.
- The runner terminal (`./run.sh` in `~/actions-runner`) must be running, or deploys wait forever. In the lab the runner lost its connection twice (timeouts) and reconnected.
- Nomad and Consul must be running (`scripts/setup.sh` starts them).

## 7. Evidence from the lab demo

| Case | Result |
|---|---|
| Broken deploy, nobody touching it (default `progress_deadline`, 10m) | Failed at the progress deadline, rolled back to the last good version, about 10 minutes |
| Broken deploy, nobody touching it (`progress_deadline = "4m"`) | Failed at the progress deadline, rolled back to the last good version, the `deploy` step ran 4 minutes 22 seconds |
| Manual `nomad job revert` | About 14 seconds |
| CI | The `deploy` job turns red when the deployment fails (screenshot in `evidence/red_deploy_job.png`) |