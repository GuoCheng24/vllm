# Reusable Kaggle kernel runner

This repository publishes a reusable GitHub Actions workflow for running a Kaggle Notebook from another repository, including private caller repositories.

## What it does

The workflow at `.github/workflows/reusable-kaggle-kernel.yml` is callable with `workflow_call`. It:

1. Checks out the **calling repository** at the triggering commit.
2. Installs Kaggle CLI 2.2.6.
3. Validates the relative kernel directory, metadata ID, code file, timeout, and presence of the Kaggle token.
4. Pushes the notebook with Kaggle CLI and polls its status.
5. Retrieves Kaggle logs and output files.
6. Uploads a 30-day GitHub Actions artifact.

It does not enable GPU by itself. The caller's `kernel-metadata.json` controls `enable_gpu` and `machine_shape`.

## Set up a caller repository

### 1. Add the Kaggle secret

In each repository that needs Kaggle, open:

**Settings → Secrets and variables → Actions → New repository secret**

Create a secret named `KAGGLE_API_TOKEN` and paste the Kaggle API token into its value. The token must never be committed, embedded in a notebook, or printed in logs.

A repository secret is not automatically shared with other repositories. On a personal GitHub account without an organization, configure the same secret separately in each repository that needs it.

### 2. Add a caller workflow

Create `.github/workflows/kaggle-run.yml` in the caller repository. Replace the example kernel path and Kaggle slug. Pin the reusable workflow to a full commit SHA rather than a branch or tag:

```yaml
name: Run Kaggle GPU job

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  kaggle:
    uses: GuoCheng24/vllm/.github/workflows/reusable-kaggle-kernel.yml@<PINNED_COMMIT_SHA>
    with:
      kernel_dir: kaggle/my-gpu-job
      kernel_slug: chengoogolx/my-gpu-job
      timeout_minutes: 90
    secrets:
      KAGGLE_API_TOKEN: ${{ secrets.KAGGLE_API_TOKEN }}
```

### 3. Add a Kaggle kernel directory

The directory must contain:
- `kernel-metadata.json`
- The notebook or script named by the metadata's `code_file`

The metadata `id` must exactly match `kernel_slug`. For GPU execution, set `enable_gpu` to `"true"` and choose a supported `machine_shape`. Keep the kernel private unless public publication is intentional.

### 4. Run and collect

Open **Actions → Run Kaggle GPU job → Run workflow**. The run waits for Kaggle completion and uploads logs and outputs as an artifact. A successful GitHub workflow means the Kaggle kernel completed and the artifact collection step succeeded; it does not mean the notebook's scientific or application-level checks passed. Those checks must be evaluated from the output files.

## Inputs

| Input | Required | Default | Meaning |
|---|---:|---:|---|
| `kernel_dir` | yes | — | Safe repository-relative directory containing metadata and code |
| `kernel_slug` | yes | — | Kaggle owner/kernel slug; must match metadata ID |
| `timeout_minutes` | no | 60 | Wait limit, 1–300 minutes |

Required secret: `KAGGLE_API_TOKEN`.

## Security and resource limits

- Only pass the token to trusted workflows. Do not invoke this workflow from `pull_request_target` or expose the secret to untrusted fork code.
- The workflow never prints the token. It validates only that the secret is present.
- It checks out the caller's repository and only uploads task logs/results as an artifact.
- Keep model endpoints on loopback/private networks; do not expose an unauthenticated inference server publicly.
- Kaggle quotas belong to the Kaggle account. Reusing this workflow does not multiply GPU hours or guarantee an available accelerator.
- GitHub concurrency groups are repository-scoped. They prevent overlapping jobs for the same kernel within one caller repository, but do not provide a global queue across all repositories.
- Private caller repositories may invoke this public reusable workflow. The caller must explicitly pass its own `KAGGLE_API_TOKEN` secret.

## Current validation

The implementation was exercised from a GitHub Actions caller workflow in the public vLLM fork:
- Kaggle API authentication succeeded without revealing the token.
- Kaggle CLI pushed a kernel successfully.
- Kaggle status moved from RUNNING to COMPLETE.
- Notebook output and logs were downloaded and uploaded as a GitHub artifact.

That initial run is a CPU-only connectivity preflight. It validates the orchestration path, not GPU inference performance or any model-specific workload.


## Network-call timeouts (2027-01-01)

The reusable runner bounds each external Kaggle CLI operation: kernel push (35 minutes), each status poll (20 seconds), log retrieval (90 seconds), and output retrieval (120 seconds). This prevents a stalled DNS/API connection from occupying a GitHub runner indefinitely. The overall status-poll deadline remains the caller's `timeout_minutes` input. The per-kernel concurrency key prevents duplicate runs of the same Kaggle slug within a single repository; GitHub concurrency is not a cross-repository account-wide queue.


## Additional execution evidence — 2027-01-01

- Same-repository reusable invocation: [run #53015369339](https://github.com/GuoCheng24/vllm/actions/runs/53015369339) resolved the workflow by immutable SHA, pushed the CPU-only network preflight kernel, waited for completion and collected artifact [18351185570](https://github.com/GuoCheng24/vllm/actions/runs/53015369339/artifacts/18351185570).
- Real accelerator allocation: [run #53015727020](https://github.com/GuoCheng24/vllm/actions/runs/53015727020) requested Kaggle T4 x2. Both Tesla T4 devices were visible and each passed a CUDA matrix multiplication; artifact [18350028355](https://github.com/GuoCheng24/vllm/actions/runs/53015727020/artifacts/18350028355) holds the machine-readable evidence.
- Cross-repository public caller: [worldmodel-from-scratch run #53020858191](https://github.com/GuoCheng24/worldmodel-from-scratch/actions/runs/53020858191) resolved this reusable workflow from a different repository, checked out that caller, installed the CLI and reached the explicit secret-presence check. It stopped because that repository's KAGGLE_API_TOKEN was empty. This is positive evidence for cross-repository workflow resolution, not successful Kaggle authentication.
- Cross-repository private caller: [AIDrama run #53020685048](https://github.com/GuoCheng24/AIDrama/actions/runs/53020685048) failed before runner allocation (runner ID 0, no steps); rerun attempt 2 did the same. The Kaggle secret was not evaluated. This is consistent with the previously observed private-repository Actions compute/spending restriction, but the exact account billing condition is not confirmed by this run.

The reusable workflow was hardened at commit `f1933fa7b27be922eede9cccfbbff6c55961094c`: each Kaggle CLI network operation now has a bounded timeout. Cross-repository use from a private repository still needs a successful run after GitHub runner availability is restored and that repository's own secret is confirmed present.
