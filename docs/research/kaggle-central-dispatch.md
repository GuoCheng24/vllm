# Central Kaggle dispatcher

**This is the only supported Kaggle execution entry point for the project fleet.** Store one `KAGGLE_API_TOKEN` repository secret in the central `GuoCheng24/vllm` repository. Individual project repositories (EdgeDesk, AIDrama, World Model Lab, AltcoinResearch, and others) do not need, receive, or forward a Kaggle token.

## Operating model

- **One credential**: the central vLLM repository owns the sole Kaggle API secret.
- **Project repositories**: keep experiment code, manifests, datasets references, and research records; they do not contain Kaggle secrets.
- **Central runner**: validates the request, accesses the Kaggle account, queues work under a repository-wide concurrency lock, starts the kernel, monitors it, and stores a redacted execution record.
- **No secret forwarding**: no project workflow receives the central secret, and no token is passed as an input or artifact.
- **No per-project Actions dependency**: central execution runs on the central repository's runner, avoiding the need to allocate a runner in each private project repository.

## Current request path

1. Update `kaggle/dispatch/request.json` in the central repository.
2. Push the change to `main` (after this PR is merged) or to `infra/kaggle-gpu-runner` while validating this PR.
3. The central workflow runs automatically. It can also be started manually from Actions using `workflow_dispatch`.
4. Inspect the GitHub Actions run and its `kaggle-central-dispatch-<run-id>` artifact.

The current implementation reruns a kernel that already exists in the central Kaggle account. The notebook must be accessible to that account. It does **not yet** fetch source files from private GitHub project repositories; adding that capability requires a separate, centrally-held GitHub App installation credential and explicit repository allow-list, never project-level Kaggle tokens.

## Privacy and publication guard

- The pulled notebook source is not uploaded as a GitHub artifact.
- Logs and outputs are downloaded only when `safe_to_publish_artifacts: true`.
- Leave this false for private/sensitive work, including trading/account data, personal data, private datasets, credentials, or unpublished research.
- Artifacts are stored in the central repository's Actions run and expire after 30 days.
- A redacted dispatch record is always retained in the run artifact.

## Request schema

```json
{
  "kernel_slug": "owner/kernel-slug",
  "timeout_minutes": 30,
  "require_gpu": false,
  "safe_to_publish_artifacts": false
}
```

`require_gpu` checks that GPU is enabled in Kaggle kernel metadata; actual GPU availability and account quota are still controlled by Kaggle.

## Compatibility

The older reusable workflow remains only as a temporary compatibility/diagnostic path. It requires a caller-provided secret and is **not** the standard fleet architecture. New projects and new jobs must use the central dispatcher; do not add `KAGGLE_API_TOKEN` secrets to project repositories.
