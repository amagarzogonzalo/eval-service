# Reproducing experiments from work items

This is the contract for re-running any evaluation from a GitHub issue
(a **work item**) without a long-lived server. The AWS runner used during
development was torn down on **2026-12-08** to stop recurring charges; the
evidence and the CV videos are archived in the private
[`eval-service-archive`](https://github.com/amagarzogonzalo/eval-service-archive)
repo, release `teardown-2026-12-08`.

The point of this document: an experiment must be reproducible from the repo
plus a work item, not from a machine that happens to be running.

## Principles

- **The work item is the source of truth.** Every run links to one issue that
  records the commit, the suite, the models, the budget, and the decision.
- **Baselines are explicit.** A baseline is a stored run produced from a known
  commit; never compare against an ad-hoc local run.
- **Evidence is immutable and exported.** Runs are appended to the store and
  copied off the runner; nothing depends on the VM surviving.
- **No secrets in issues, commits, or evidence.** API keys stay in the
  launching environment (`.env`, SSM, or CI secrets). See `SECURITY.md`.

## 1. Open the work item

Create an issue titled `<target>: <question>`, for example
`digest_agent: does the new prompt keep 6/6 trials green?`.

Label it `eval-request` and put exactly one fenced request block in the body.
This is the same contract `eval watch` consumes (see [`watch.md`](watch.md)):

````markdown
```eval-request
{"suite": "integrations/digest_agent/suite.yaml"}
```
````

Add a short **Reproduction** section to the issue with:

| Field | Example |
|---|---|
| Commit | `3b53c6a` |
| Suite | `integrations/digest_agent/suite.yaml` |
| Target ref | `main` |
| Model | `openai/gpt-4o-mini` |
| Budget | `--max-cost-usd 0.25` |
| Expected | PASS, 3/3 cases, 6/6 trials |

The issue cannot override paths, the store, the ref, or the environment; those
come from `watch.toml` or the command line. That is deliberate: an issue may
request work but may never change platform policy.

## 2. Get a runtime

Two options, in order of preference:

### Local (no cloud, no cost)

```sh
make build
./target/debug/eval schema            # grader kinds, suite keys, exit codes
./target/debug/eval check SUITE.yaml --probe
```

Python target dependencies go in a venv outside `target/`, for example:

```sh
python3 -m venv /tmp/eval-venv
/tmp/eval-venv/bin/pip install -r <target>/requirements.txt
```

### Rebuilt AWS runner

The Terraform stack in [`../infra/aws`](../infra/aws/README.md) is disposable.
Rebuild it when a suite genuinely needs a Linux/ARM64 host or a Docker sandbox:

```sh
cd infra/aws/bootstrap
terraform init && terraform apply          # recreates the state bucket
cd ..
terraform init -backend-config="bucket=eval-tfstate-<account>-eu-north-1"
terraform apply -var="protect_instance=false"   # do not protect while iterating
```

`cloud-init` installs the toolchain. Load the repo, build, and read secrets
from SSM at job time (the instance role can read only `/eval/*`).

**Cost floor:** a stopped instance is not free. A public IPv4 plus a 30 GiB gp3
volume is roughly **$5–6/month** even when the instance is stopped. Destroy the
stack when the experiment is finished; do not leave it idle.

## 3. Record the baseline

```sh
./target/debug/eval run SUITE.yaml --ref baseline --set-baseline \
  --store eval-runs --origin live
```

Only a `live` run can be promoted as a baseline. `origin=replay` is offline
evidence and is never promotable (see [`pr-gate.md`](pr-gate.md)).

## 4. Make the change and run the candidate

```sh
./target/debug/eval run SUITE.yaml --ref work --store eval-runs --origin live
```

For live LLM observation route traffic through the proxy so token counts come
from the provider's own usage block (see [`proxy.md`](proxy.md)):

```sh
./target/release/eval proxy --key-env OPENROUTER_API_KEY \
  --provider openrouter --project digest-agent --tag work-item-<n> \
  --max-requests 200 --max-cost-usd 0.25 \
  --store eval-runs https://openrouter.ai/api/v1
```

## 5. Compare and decide

```sh
./target/debug/eval compare --suite SUITE.yaml
# exit 0 = pass, 1 = regression, 2 = infrastructure error
```

`compare` writes `decision.json` into the store. Post the decision, the run id,
and the commit SHA back on the work item, then close it (or reopen on failure).
Never merge on a replay-only or missing-provenance run.

## 6. Export the evidence

The store is a directory tree (`runs/`, `baselines/`, `cassettes/`). Export the
whole tree, not individual files:

```sh
tar -czf eval-runs-$(date +%F).tgz eval-runs
sha256sum eval-runs-$(date +%F).tgz > SHA256SUMS.txt
```

Attach the archive to the work item, or upload it as a release asset in
`eval-service-archive`. Include `SHA256SUMS.txt`. Never export `.env`, SSM
values, or the private UI token.

To restore:

```sh
tar -xzf eval-runs-YYYY-MM-DD.tgz
aws s3 sync eval-runs s3://<bucket>/eval-runs   # optional mirror
```

## 7. Automate it (optional)

`eval watch` polls labelled issues and runs the allow-listed suite with a
locked-down sandbox. It is read-only on GitHub: it never comments, labels, or
closes. Wire it as a systemd unit or CI job:

```sh
export EVAL_WATCH_TOKEN="$(cat /run/credentials/eval-watch.service/watch-token)"
eval watch --config eval-watch.toml
```

See [`watch.md`](watch.md) for the full configuration and the sandbox
requirements. The production scheduler during development was GitHub Actions
(`.github/workflows/live-production.yml`); a rebuilt runner can use the same
workflow with a self-hosted runner label.

## Checklist

- [ ] Work item opened with label `eval-request` and a reproduction table
- [ ] `eval check SUITE --probe` exits 0
- [ ] Baseline stored from a known commit (`--set-baseline`)
- [ ] Candidate run uses the same suite and model
- [ ] `eval compare` exit code recorded on the issue
- [ ] Evidence archive + checksums attached; no secrets
- [ ] AWS stack destroyed (if one was created)

## Related documents

- [`watch.md`](watch.md) — labelled-issue runs, queue, heartbeat
- [`pr-gate.md`](pr-gate.md) — provenance, replay gate, live promotion
- [`integration.md`](integration.md) — adapter/suite contract
- [`proxy.md`](proxy.md) — live observation, budgets, cassettes
- [`runbook.md`](runbook.md) — operator path for a private deployment
- [`../infra/aws/README.md`](../infra/aws/README.md) — Terraform runner
