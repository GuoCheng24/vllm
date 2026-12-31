# Shared Kaggle GPU execution from GitHub Actions

**Status:** reusable workflow implemented in the Giraffe/vLLM validation branch; first end-to-end Kaggle API execution succeeded. Cross-repository call is the next verification gate.

## Why this exists

A single Kaggle account can be used by multiple GitHub repositories, but a repository secret is scoped to that repository. The Kaggle token is not automatically visible in other repositories. GitHub reusable workflows let each caller reuse the same execution logic while explicitly passing its own \`KAGGLE_API_TOKEN\` secret.

The current linked GitHub account has no organization memberships, so there is no existing organization-level Actions secret to share. For now, add the same Kaggle token as a repository Actions secret only to repositories that need Kaggle. Do not commit it, put it in notebooks, or paste it into chat.

## Reusable workflow

Workflow source:
- \`.github/workflows/reusable-kaggle-kernel.yml\`
- Public source repository: \`GuoCheng24/vllm\`
- Pin callers to the immutable commit SHA containing this workflow, not a moving branch name.

The workflow checks out the calling repository, installs pinned Kaggle CLI \`2.2.6\`, validates the kernel directory/metadata/slug/code file/timeout/secret, pushes the kernel, polls completion/failure/timeout, retrieves logs and outputs, and uploads a 30-day Actions artifact. It never prints the token or opens a public endpoint.

The caller controls GPU usage through its own \`kernel-metadata.json\` (\`enable_gpu\`, \`machine_shape\`). The reusable workflow does not silently turn GPU on.

## Add it to another repository

1. Open **Settings → Secrets and variables → Actions → New repository secret**.
2. Name it \`KAGGLE_API_TOKEN\`; paste the Kaggle token into GitHub's secret value field. Do not send it to an AI or commit it.
3. Add \`.github/workflows/kaggle-run.yml\`, replacing the kernel directory and slug:

\`\`\`yaml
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
      KAGGLE_API_TOKEN: \${{ secrets.KAGGLE_API_TOKEN }}
\`\`\`

4. Commit the kernel source and \`kernel-metadata.json\`. For GPU work, set \`enable_gpu\` to \`"true"\` and select a supported \`machine_shape\`; check Kaggle accelerator availability and quota before scheduling.
5. Run the workflow manually from Actions and download the artifact for logs and outputs.

## Current verified execution

Run: https://github.com/GuoCheng24/vllm/actions/runs/53013587871
- GitHub Actions read the repository secret without displaying its value.
- Kaggle CLI 2.2.6 pushed kernel version 1.
- Kaggle reported \`KernelWorkerStatus.RUNNING\`, then \`KernelWorkerStatus.COMPLETE\`.
- Notebook output and logs were uploaded as artifact \`18350555794\`.
- The CPU-only probe reached PyPI, both GitHub repositories, and Hugging Face with HTTP 200. \`wheels.vllm.ai\` root returned HTTP 404, proving DNS/HTTPS reachability but not a valid wheel-index path. The probe now distinguishes transport from resource existence.
- This run did not request a GPU, install vLLM, or download a model.

## Limits and security

- Reusing the workflow does not multiply Kaggle GPU quotas.
- GitHub concurrency groups are scoped to a repository; this is not a global cross-repository GPU queue.
- The linked GitHub account has no organization membership. Repository secrets therefore need to be configured separately in each personal repository. No repository migration is performed.
- Only pass the Kaggle token to trusted workflows. Do not use \`pull_request_target\` or expose it to untrusted fork code.
- Keep model-serving endpoints private/loopback; do not tunnel an unauthenticated vLLM endpoint publicly.
