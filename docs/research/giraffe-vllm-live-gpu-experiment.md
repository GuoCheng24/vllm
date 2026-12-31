# Live vLLM x Giraffe GPU experiment

## Planned environment

- Kaggle GPU T4 x2 allocation (machine_shape NvidiaTeslaT4); vLLM initially restricted to GPU 0 to avoid adding tensor-parallel/NCCL variables to the first serving test.
- Python 3.13, CUDA 13.0.
- vLLM 0.33.0, installed into a fresh uv-managed virtual environment with the CUDA 13.0 PyTorch backend.
- Model: Qwen/Qwen2.5-0.5B-Instruct (public, small enough for one T4).
- Giraffe source pinned to 6145d3099f2fe200f7b3fd92111119f04dc97c15, including the Hugging Face tokenizer extra.
- Loopback-only vLLM OpenAI-compatible server; no public tunnel.

## Experiment sequence

1. Record the base CUDA/PyTorch allocation.
2. Install vLLM and Giraffe into a fresh virtual environment; record versions and dependency check.
3. Start vLLM with FP16, a bounded context, prefix caching and eager execution.
4. Confirm /health, /v1/models, one chat completion, and /metrics.
5. Run Giraffe access, serving, first_output and prefill checks. Prefill uses 2,048 and 8,192 input-token lengths, five cold repeats, an exact repeat and an eight-token output cap.
6. Preserve raw Prometheus snapshots before and after the run, server logs, Giraffe report, command logs and a machine-readable manifest.

## Interpretation boundary

- The experiment distinguishes installation/server startup, successful inference, Giraffe run completion, and each individual Giraffe check verdict.
- A Giraffe fail, inconclusive or blocked result is evidence to inspect, not something to relabel as a pass.
- The first server run uses one of the two T4s. The previous GPU smoke independently verified both T4 devices with CUDA matrix multiplication.
- This experiment does not yet exercise vLLM Realtime WebSocket audio streaming or resumable streaming-input sessions. That requires a separate protocol workload and should not be inferred from SSE output.

## Sources

- vLLM CUDA installation: https://docs.vllm.ai/en/stable/getting_started/installation/gpu/
- vLLM quick start: https://docs.vllm.ai/en/latest/getting_started/quickstart/
- Giraffe vLLM configuration: https://github.com/0dust/giraffe/blob/6145d3099f2fe200f7b3fd92111119f04dc97c15/examples/vllm.yaml
- Giraffe prefill configuration: https://github.com/0dust/giraffe/blob/6145d3099f2fe200f7b3fd92111119f04dc97c15/examples/prefill.yaml
