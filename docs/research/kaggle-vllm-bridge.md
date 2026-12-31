# Kaggle execution bridge — Giraffe × vLLM

**Status:** remote CPU preflight completed; reusable cross-repository workflow added for review.  
**Purpose:** let GitHub Actions push a dedicated Kaggle kernel, execute it, retrieve logs/output, and retain the evidence as a GitHub Actions artifact. This avoids replacing the user's existing interactive notebook.

## Current blocker

The user's existing interactive Kaggle notebook successfully detected two Tesla T4 GPUs (compute capability 7.5), but its outbound checks failed DNS resolution for PyPI, GitHub, Hugging Face, and the vLLM wheel index. Local loopback binding succeeded. That result blocks package/model downloads in that session; it is not a vLLM runtime failure.

## Dedicated kernel

- Kaggle kernel: [chengoogolx/giraffe-vllm-validation](https://www.kaggle.com/code/chengoogolx/giraffe-vllm-validation)
- Source: `kaggle/giraffe-vllm-validation/giraffe-vllm-validation.ipynb`
- Metadata explicitly enables Kaggle Internet.
- First stage requests CPU only. It checks DNS + HTTPS reachability and loopback, writes `kaggle-network-preflight.json`, and deliberately does not consume GPU quota or install packages.
- The existing interactive notebook `chengoogolx/notebookd508c1b71b` is not modified.

## Trigger and evidence

Workflow: `.github/workflows/kaggle-giraffe-preflight.yml`

A push to `research/giraffe-vllm-validation` touching the workflow, kernel folder, or this document triggers:
1. Install Kaggle CLI on a GitHub-hosted runner.
2. Read `KAGGLE_API_TOKEN` from GitHub Actions Secrets (never print it).
3. Push and execute the dedicated Kaggle kernel.
4. Poll execution status and collect Kaggle logs/output.
5. Upload evidence as a 30-day GitHub Actions artifact.

Required repository secret: `KAGGLE_API_TOKEN`. It must contain a Kaggle API token and must never be committed, pasted into chat, or placed in notebook source.

## Next gate

- The dedicated CPU preflight completed. PyPI, GitHub (vLLM), GitHub (Giraffe), and Hugging Face returned HTTP 200. `wheels.vllm.ai` root returned HTTP 404, proving DNS/HTTPS reachability but not resource existence; the notebook now classifies transport and resource status separately.
- A 404 from a host root is not evidence of DNS/network failure; test a known package/index URL before deciding whether a dependency source is unavailable.
- GPU validation must be a later explicit stage. It will pin the vLLM version, Giraffe source/release, model, and serving flags, and capture raw Prometheus snapshots plus HTTP/SSE and Realtime WebSocket event traces.
- A successful connectivity preflight is not a vLLM/Giraffe integration test.

## Shared execution

See [`kaggle-gpu-runner.md`](kaggle-gpu-runner.md) for the reusable workflow contract and per-repository secret setup. The shared workflow has been implemented in this branch; cross-repository invocation still needs its own verification.

## Security and scope

The workflow only uses the Kaggle API token as an environment secret. It does not expose a public endpoint or tunnel a Kaggle service to the internet. Keep all vLLM HTTP/WebSocket traffic on loopback. The original vLLM upstream PR #56923 remains separate and unchanged.
