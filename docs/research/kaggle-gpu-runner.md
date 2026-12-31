# Kaggle runner integration record

The reusable Kaggle kernel runner is maintained separately in [PR #2](https://github.com/GuoCheng24/vllm/pull/2), with its source at commit `ff4387b4698ba31eead9a43ec8331d4d9a659b25`.

This Giraffe/vLLM validation branch calls that reusable workflow by immutable commit SHA. The caller supplies its own `KAGGLE_API_TOKEN` repository secret and points to the kernel directory and Kaggle slug. The shared workflow handles push, status polling, log/output collection, and artifact upload.

The first end-to-end reusable-workflow run succeeded: [GitHub Actions run #53014817143](https://github.com/GuoCheng24/vllm/actions/runs/53014817143). It pushed the CPU-only connectivity notebook, observed Kaggle RUNNING then COMPLETE, and collected the report and logs as artifact [18349428395](https://github.com/GuoCheng24/vllm/actions/runs/53014817143/artifacts/18349428395).

This validates reusable-workflow orchestration and the Kaggle API path. It does not yet validate GPU inference, vLLM serving, or Giraffe endpoint integration. Per-repository secrets remain necessary on personal GitHub repositories; Kaggle quotas remain account-level.
