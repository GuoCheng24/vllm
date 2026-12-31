# Central Kaggle dispatcher

This workflow is a fallback for private GitHub repositories whose own hosted Actions runner cannot be allocated. It runs in the public vLLM runner repository, which already has the central `KAGGLE_API_TOKEN` secret, and pulls an existing notebook directly from the same Kaggle account.

## How to submit

Edit `kaggle/dispatch/request.json` and push that change to branch `infra/kaggle-gpu-runner`. The central workflow then:

1. Pulls the existing Kaggle kernel source and metadata using `kaggle kernels pull`.
2. Validates the owner/slug, title-derived slug, code file and optional GPU requirement.
3. Pushes a new version and waits for completion with fail-fast permission handling.
4. Stores a redacted dispatch record.

Kaggle CLI documents `kernels pull` as retrieving an existing notebook/script and metadata, and `kernels push` as updating/running a kernel. See the official [Kaggle CLI kernel reference](https://github.com/Kaggle/kaggle-cli/blob/main/docs/kernels.md).

## Privacy guard

- The pulled notebook source is not uploaded as a GitHub artifact.
- By default, the workflow does not download kernel logs or outputs.
- Set `safe_to_publish_artifacts: true` only when the notebook output/logs contain no secrets, personal data, trading/account data, or other private material. These artifacts live in the public vLLM repository.
- For private or sensitive kernels, leave it false; only a minimal status/dispatch record is retained.
- The Kaggle kernel must already exist and be accessible to the account represented by the central Kaggle token. The dispatcher reruns it; it does not fetch source files from a private GitHub repository.

## Request schema

```json
{
  "kernel_slug": "owner/kernel-slug",
  "timeout_minutes": 30,
  "require_gpu": false,
  "safe_to_publish_artifacts": false
}
```

The workflow uses a repository-wide concurrency group so requests sent through this central path are serialized. This does not serialize independent direct reusable-workflow calls from other repositories.
