# Giraffe × vLLM validation research note

**Status:** source review and cloud execution of the existing Giraffe prefill test suite complete; live vLLM runtime/session validation not yet performed  
**Scope:** assess Giraffe as a self-hosted LLM endpoint acceptance/regression tool, with emphasis on vLLM Prometheus semantics.  
**This note is research evidence, not a vLLM upstream change.** Keep it separate from the existing `metrics/prompt-tokens-help-text` branch and PR #56923.

## 1. Source snapshots reviewed

| Component | Snapshot reviewed | Evidence |
|---|---|---|
| Giraffe Alpha | `0.1.0a3` tag | [telemetry.py](https://github.com/0dust/giraffe/blob/v0.1.0a3/src/giraffe/telemetry.py), [client.py](https://github.com/0dust/giraffe/blob/v0.1.0a3/src/giraffe/client.py) |
| Giraffe current development source | `main` at `6145d3099f2fe200f7b3fd92111119f04dc97c15`; `pyproject.toml` declares `0.1.0a4.dev0` (not a published release) | [telemetry.py](https://github.com/0dust/giraffe/blob/main/src/giraffe/telemetry.py), [prefill implementation](https://github.com/0dust/giraffe/blob/main/src/giraffe/prefill.py), [prefill tests](https://github.com/0dust/giraffe/blob/main/tests/test_prefill_vllm.py), [pyproject.toml](https://github.com/0dust/giraffe/blob/main/pyproject.toml) |
| vLLM metrics semantics | this fork's `metrics/prompt-tokens-help-text` branch and upstream PR #56923 | [metrics design](https://github.com/GuoCheng24/vllm/blob/metrics/prompt-tokens-help-text/docs/design/metrics.md), [PR #56923](https://github.com/vllm-project/vllm/pull/56923) |
| vLLM runtime reference | current `main` source snapshot | [request.py](https://github.com/vllm-project/vllm/blob/main/vllm/v1/request.py), [scheduler.py](https://github.com/vllm-project/vllm/blob/main/vllm/v1/core/sched/scheduler.py), [metrics stats](https://github.com/vllm-project/vllm/blob/main/vllm/v1/metrics/stats.py), [metrics loggers](https://github.com/vllm-project/vllm/blob/main/vllm/v1/metrics/loggers.py), [output processor](https://github.com/vllm-project/vllm/blob/main/vllm/v1/engine/output_processor.py) |

Do not silently mix the released Alpha with the development branch. Any runtime report must state the exact Giraffe package version/commit, vLLM version/commit, engine mode, model, tokenizer, and relevant serving flags.

## 2. Findings from source inspection

### 2.1 Alpha 0.1.0a3

The inspected Alpha telemetry profile maps `vllm:prompt_tokens_total` as a prompt-token counter. This is useful as a measure of prompt tokens counted by the engine, but it is **not a direct measurement of newly computed prefill KV tokens**.

The vLLM metric contract documented in this fork's PR branch is:

- Prefix-cache-hit prompt tokens are included in `vllm:prompt_tokens_total`.
- Parallel-sampling children count their prompt separately; for `n > 1`, the counter can exceed client-facing `usage.prompt_tokens`.
- A streaming-input session counts only its first input chunk in this counter; later chunks extend the session prompt without a new prefill record.
- The source counter is distinct from actual local-compute prefill work.

Therefore, any Alpha report that labels a rate derived from `prompt_tokens_total` as GPU-computed prefill throughput would overstate what the source metric proves. It should be labelled as prompt-token accounting/rate, with cache and sampling caveats, not actual prefill compute throughput.

### 2.2 Giraffe current development branch

The inspected development telemetry contains a separate vLLM prefill contract, including:

- `vllm:request_prefill_kv_computed_tokens_sum`
- `vllm:request_prefill_kv_computed_tokens_count`
- `vllm:request_prefill_time_seconds_sum`
- `vllm:request_prefill_time_seconds_count`
- `vllm:prompt_tokens_by_source_total`

It also contains explicit checks intended to withhold a rate when the scrape cannot establish a trustworthy measurement (for example, missing or reset series, stale/out-of-window samples, ambiguous model/engine labels, multiple server processes, unrelated traffic, or missing source accounting).

The current repository's published README install example still pins `giraffe-llm==0.1.0a3`, while `main` declares `0.1.0a4.dev0` in `pyproject.toml`. Treat the latter as development code, not as an available release. The Giraffe `main` HEAD (`6145d3099f2fe200f7b3fd92111119f04dc97c15`, 2026-12-30) has five completed GitHub Actions checks, all successful: product tests on Python 3.11 (19,679 passed, 34 skipped), pytest on Python 3.12 (20,063 passed, 35 skipped), Windows x64 on Python 3.11 and 3.12, and Ruff. This is strong evidence that the repository's own CI suite is green, but it is not a live vLLM/GPU integration run. The current `tests/test_prefill_vllm.py` has substantial coverage for measurement integrity (counter resets, process replacement, model/engine ambiguity, cache accounting, unrelated traffic, and unavailable metrics). It does not contain a dedicated regression test for vLLM resumable streaming-input sessions. This is a test-coverage observation, not proof that the implementation is wrong.

### 2.3 Important terminology boundary: streamed output vs streaming input

Giraffe's documented `stream_options.include_usage` and `continuous_usage_stats` settings concern **streamed generated responses** (server-to-client SSE) and generation-pace measurement. Its `sessions` workload concerns multi-turn conversations. Neither is automatically the same as vLLM's **resumable streaming-input session**, where a client appends new prompt chunks to an existing request after earlier output. Do not claim that Giraffe tests the latter merely because it supports streaming output or multi-turn sessions.

The current Giraffe prefill workload issues controlled prompt requests and computes a server-wide diagnostic. Its telemetry interval compares deltas for the computed-token histogram, prefill-time histogram, and `prompt_tokens_by_source_total{source="local_compute"}`. The code returns an unavailable reason if the series do not cover the same requests or their computed-token totals disagree. That guard is the key safety mechanism to test under unrelated or resumable-session traffic.

### 2.4 Streaming-input: a sharper source-level question

A current-main source pass makes this test more specific:

- `Request` initializes `prefill_stats` once. `take_prefill_stats()` returns that object and clears the field.
- `Scheduler._update_request_as_session()` extends `session.prompt_token_ids` and updates `session.num_prompt_tokens` for each appended chunk; the inspected implementation does not reinitialize `prefill_stats`.
- The scheduler takes and clears prefill stats when output is emitted. The engine's iteration logger accumulates `iteration_stats.prompt_token_stats.computed` into the local-compute source counter.
- `RequestState.apply_streaming_update()` rebuilds the accumulated prompt token list and updates `req_state.prompt_len` to its new length on each appended chunk.
- `RequestState.observe_prefill()` updates `num_cached_tokens` only when a non-null `output.prefill_stats` is present; after the one-shot prefill stats have been consumed, later updates can take the `stats is None` return path.
- On completion, `_update_stats_from_finished()` passes `req_state.prompt_len` and `req_state.num_cached_tokens` into `FinishedRequestStats`. The Prometheus histogram then observes `num_prompt_tokens - max(num_cached_tokens, 0)`. This is a different accounting path from the one-shot `PrefillStats` source counter.
- Giraffe current-main telemetry compares the local-compute source-counter delta with the computed-token histogram delta and withholds the rate if they disagree.

Relevant source: [request.py](https://github.com/vllm-project/vllm/blob/main/vllm/v1/request.py), [scheduler.py](https://github.com/vllm-project/vllm/blob/main/vllm/v1/core/sched/scheduler.py), [stats.py](https://github.com/vllm-project/vllm/blob/main/vllm/v1/metrics/stats.py), [loggers.py](https://github.com/vllm-project/vllm/blob/main/vllm/v1/metrics/loggers.py), [output_processor.py](https://github.com/vllm-project/vllm/blob/main/vllm/v1/engine/output_processor.py), [Giraffe telemetry parser](https://github.com/0dust/giraffe/blob/main/src/giraffe/telemetry.py), [Giraffe prefill tests](https://github.com/0dust/giraffe/blob/main/tests/test_prefill_vllm.py).

This produces a concrete falsifiable hypothesis: after a session appends later input chunks, the finished-request histogram can use the enlarged `prompt_len` while the `PrefillStats`-derived local-compute source counter reflects only the initial prefill. Because the cached-token value can also remain tied to the last non-null prefill stats, the exact histogram delta must be captured rather than guessed. If the deltas diverge, Giraffe's equality guard should return unavailable/inconclusive rather than publish a misleading rate. This is a source-supported hypothesis, not yet a reproduced runtime result. It also means the missing Giraffe regression case is specifically *contamination by vLLM resumable input sessions*, not ordinary streamed output.

### 2.5 What the existing simulated tests already prove

A closer read of `tests/test_prefill_vllm.py` changes the assessment slightly: although it has no fixture that drives a vLLM resumable input session, it already exercises two metric shapes that are directly relevant to the suspected contamination:

- `unfinished_foreign_request` adds locally computed prompt tokens without adding a finished-request histogram observation. The parametrized `test_counters_that_cover_other_work_withhold_only_that_length` expects the affected length to be `unavailable` and forbids `tokens_per_second`.
- `decode_worker` makes the histogram's computed-token/time observations disagree with the local-compute source counter. The same test expects `unavailable`, not a rate.
- The implementation's `vllm_prefill_interval()` independently enforces exact equality between the local-compute source-counter delta and computed-token histogram delta, and checks that request-count and time-histogram coverage agree.

This means the current code already has a fail-closed guard for the *observable mismatch pattern* that a resumable input session could create. The missing piece is not another synthetic mismatch test with the same numbers. It is a session-shaped fixture or controlled runtime trace proving which counters actually move, when they move, and whether the session's later chunks create either mismatch in the deployed vLLM version.

**Updated assessment:** no confirmed Giraffe defect. The source-level hypothesis remains plausible, and the guard appears designed to withhold a rate if the suspected mismatch reaches these series. The highest-value next test is therefore a session-aware integration test that captures raw metric deltas around initial input, later appended chunks, and completion, then asserts the resulting Giraffe state. A duplicate unit test would add little confidence.

Evidence:
- [Existing Giraffe simulated vLLM tests](https://github.com/0dust/giraffe/blob/6145d3099f2fe200f7b3fd79948f1d4e119ee62b/tests/test_prefill_vllm.py#L130-L151)
- [Giraffe vLLM interval consistency guard](https://github.com/0dust/giraffe/blob/6145d3099f2fe200f7b3fd79948f1d4e119ee62b/src/giraffe/telemetry.py#L1306-L386)
- [Giraffe prefill test implementation](https://github.com/0dust/giraffe/blob/6145d3099f2fe200f7b3fd79948f1d4e119ee62b/src/giraffe/prefill.py#L205-L225)

### 2.6 Previously reported preflight issue

Giraffe's earlier validation record reported a vLLM HTTP 400 when a non-streaming preflight request carried streaming-only `stream_options`. Issue #135 and the inspected Alpha client code show handling was added to omit that field for non-streaming requests. Treat this as a historical regression case, not a current confirmed defect.

Evidence: [Giraffe issue #135](https://github.com/0dust/giraffe/issues/135).

## 3. Validation matrix

Run the same controlled workload against the released Alpha and the development revision where possible. Capture raw `/metrics` before and after each isolated workload, the Giraffe JSON/HTML report, request payloads, server logs, and exact version metadata.

| Case | Controlled workload | Expected invariant / acceptance condition |
|---|---|---|
| Baseline prompt accounting | One ordinary request, `n=1`, no prefix-cache hit | Client usage and server prompt accounting should reconcile according to the documented metric contract; do not equate this alone with GPU compute throughput. |
| Prefix cache | Repeat an identical prompt with prefix caching enabled | Prompt accounting may include cached tokens; computed-prefill rate must use local-compute evidence and must not count cache hits as new GPU prefill work. |
| Parallel sampling | Same prompt with `n>1` | Server sequence-level prompt counter may scale with child sequences; report must not compare it naively with one client request's `usage.prompt_tokens`. |
| Streaming-input session | Extend one session with multiple input chunks after first output | Verify whether prompt counter and prefill histograms account only the initial prefill or subsequent work. Giraffe must not infer later-chunk compute from a counter that does not record it. |
| Unrelated concurrent traffic | Send requests outside the Giraffe workload during measurement | Giraffe must withhold or qualify a server-wide rate if the metrics cannot isolate the workload. |
| Counter reset / process replacement | Restart server or reset series between scrapes | Rate must become unavailable/inconclusive rather than negative, infinite, or silently understated. |
| Model/engine ambiguity | Expose multiple model labels or engine instances | Do not combine unlike series into a single rate. |
| Streaming vs non-streaming API | Run both request modes and preflight | No streaming-only fields on non-streaming requests; validate actual endpoint responses and report classification. |

### Proposed regression test: streaming-input contamination

Add a focused integration/regression case (preferably in Giraffe's vLLM prefill tests, plus a vLLM-side metrics test if the runtime semantics need to be locked down):

1. Start from a clean vLLM process and capture all five relevant cumulative metric families.
2. Create one resumable request, send an initial input chunk, receive output, then append at least two later input chunks to the same session.
3. Run a separate normal Giraffe HTTP/SSE prefill workload against the same engine while the Realtime WebSocket session is active or completes. Giraffe itself does not generate the WebSocket session in this experiment; use a separate deterministic client.
4. Capture metrics after each phase and retain request/session timestamps.
5. Verify the local-compute source-counter delta against the computed-token histogram and prefill-time histogram.
6. Expected Giraffe result: a valid measured rate only if all deltas demonstrably cover the same requests; otherwise `unavailable`/`inconclusive` with a reason. It must never publish a plausible-looking rate from mismatched totals.

Keep at least two variants: (a) the streaming-input session completes inside the scrape interval; (b) the session receives later chunks but remains unfinished at the end of the interval. Include a no-streaming-session control. This isolates whether the histogram is recorded on final completion while source accounting is tied to the initial prefill.

### Critical streaming-input case: evidence required

Do not mark this case passed based only on a plausible displayed rate. Preserve:

1. The exact session/chunk request sequence and timestamps.
2. Per-request client usage and session identifiers (redacted where needed).
3. Raw Prometheus snapshots immediately before and after each chunk.
4. Relevant vLLM histogram/counter deltas and their labels.
5. Giraffe's parsed observations, reason codes, and final displayed rate.
6. A comparison against the vLLM source behavior for the exact version under test.

If the endpoint/runtime does not expose enough evidence to attribute later chunk work, the correct outcome is **inconclusive/unavailable**, not a fabricated per-session throughput value.

## 4. Execution protocol

1. Install the exact Alpha package in an isolated environment; record `python --version`, `pip show giraffe-llm`, and package provenance.
2. Pin a supported vLLM release and record the exact server command, model revision, tokenizer revision, hardware, dtype, tensor parallelism, prefix-cache setting, and request limits.
3. Start vLLM and verify `/health`, OpenAI-compatible API behavior, and `/metrics` independently of Giraffe.
4. Run a short one-request smoke test, then each matrix case in isolation. Keep concurrency at one except in the explicit contamination test.
5. Save raw request/response evidence, metrics snapshots, Giraffe reports, server logs, and environment metadata as one immutable run bundle.
6. Repeat the same cases against the Giraffe development commit. Compare Alpha and development outputs; do not substitute development behavior for Alpha behavior in feedback about the Alpha release.
7. Only report a defect after a controlled reproduction. If evidence is insufficient, report the limitation and the exact missing instrumentation.

## 5. Acceptance rules

- **Pass:** expected invariant is demonstrated by raw source metrics and the Giraffe result.
- **Fail:** reproducible contradiction between raw metrics/source semantics and Giraffe's reported interpretation, or an API request fails under a supported documented configuration.
- **Inconclusive:** missing metrics, unsupported runtime/version, contaminated server-wide series, insufficient session attribution, or unavailable hardware/runtime.
- A green test suite or a plausible aggregate rate does not by itself prove per-request correctness or production capacity.

## 6. Current completion state

| Work item | State |
|---|---|
| Read Alpha telemetry/client implementation | Source-reviewed |
| Read development prefill telemetry and tests | Source-reviewed |
| Cross-check vLLM prompt-token semantics against PR #56923 | Source-reviewed |
| Pin current Giraffe main snapshot and distinguish published Alpha from dev version | Verified: main `6145d30`; published docs pin `0.1.0a3`, main declares `0.1.0a4.dev0` |
| Review current vLLM main request/session and metrics paths | Source-reviewed |
| Review Giraffe's current simulated vLLM prefill regression suite | Source-reviewed; no resumable-input-session fixture found |
| Check Giraffe current-main CI | Five checks successful; Python test suites report 19,679 and 20,063 passes (different OS/Python matrices) |
| Smoke-test published Giraffe Alpha CLI (`0.1.0a3`) | **Passed** in isolated Python 3.12 environment: PyPI install, `pip check` clean, `pip show` confirms 0.1.0a3, `giraffe --help` and `giraffe run --help` both successful (run #53006236902) |
| Run Giraffe's existing `tests/test_prefill_vllm.py` in cloud CI | **92 passed in 17.33s** on AnyIO 4.16.0; `pip check` clean; `WorkerThread.stop` assertion passed; JUnit artifact uploaded (run #53005964405) |
| Identify dedicated streaming-input regression coverage gap in inspected prefill test module | Identified; needs controlled reproduction |
| Trace vLLM streaming-input engine and public Realtime API surfaces | Verified at vLLM commit `5e068f6`; engine E2E is CUDA/XPU-gated; Realtime WebSocket adapter uses `StreamingInput` |
| Check whether Giraffe can generate that workload itself | Not supported in inspected commit: current transport is HTTP/SSE; WebSocket RTT explicitly `not_applicable` |
| Execute existing Giraffe prefill test suite in a clean cloud dependency environment | Passed twice: 92/92 in 19.85s and 17.33s; clean dependency check; reports retained |
| Smoke-test published Giraffe Alpha release | Passed: isolated 0.1.0a3 install and CLI startup/help commands; no endpoint test yet |
| Run Giraffe Alpha against a live vLLM endpoint | Not run |
| Run Giraffe development revision against a live vLLM endpoint | Not run |
| Verify GPU-computed prefill throughput on real hardware | Not run |
| Send feedback to Giraffe maintainer | Deferred until evidence exists |

**Environment limitation:** no live vLLM endpoint or GPU runtime was available in the current execution context. The cloud run above executes Giraffe's existing test suite and its simulated metrics fixtures; it is not a live vLLM endpoint test, resumable-input-session reproduction, or GPU throughput measurement.

## 7. Feedback threshold

Do not send generic praise or speculative bug reports. The most valuable maintainer feedback will be one of:

- a minimal reproducible case showing a wrong metric interpretation;
- a missing regression test with raw metric snapshots and expected result;
- a clear Alpha-versus-development behavior difference;
- a documented unsupported configuration that should be rejected or labelled inconclusive.

Until one of those exists, keep the follow-up email deferred.

### 2.7 Cloud CI compatibility finding (2026-12-31)

The first GitHub Actions run of the pinned `tests/test_prefill_vllm.py` suite installed dependencies successfully, but all 92 collected test cases errored during fixture setup before their test bodies ran. The common root cause was:

```
AttributeError: type object 'WorkerThread' has no attribute 'stop'
```

The failure originates in the pinned Giraffe test harness (`tests/conftest.py`), which assigns `stop_worker = WorkerThread.stop`. The workflow installs the editable development project with pip rather than syncing `uv.lock`; the actual first-run install log resolved AnyIO 4.17.0, whose `WorkerThread` no longer exposes that method. The installed version from the job log is the authoritative evidence. This is a test-harness/dependency compatibility failure, not evidence of a prefill telemetry regression or a failing assertion in the target tests.

An initial CI-only workaround pinned AnyIO 4.9.0. That allowed the suite to execute, but the completed job log exposed a resolver conflict: `httpx2 2.18.4` requires `anyio>=4.10`. The run nevertheless completed with **92 passed in 18.01s**; this is useful test evidence, but the dependency set was not clean and should not be retained as the final workaround.

A source-level version check identified a compatible pin. The exact AnyIO 4.16.0 source still defines `WorkerThread.stop`, while the 4.17.0 source no longer does; 4.16.0 also satisfies `httpx2`'s `anyio>=4.10` requirement. The workflow now pins `anyio==4.16.0`, runs `pip check`, and asserts that `WorkerThread.stop` is available before pytest. The clean rerun completed successfully: **92 passed in 19.85s**, `pip check` reported `No broken requirements found`, the API assertion passed, and the JUnit artifact uploaded successfully. This resolves the CI-only test-harness compatibility issue for the pinned Giraffe snapshot; it does not establish that Giraffe's unconstrained installation dependencies are universally compatible.

Evidence: [failed Actions run #53002363161](https://github.com/GuoCheng24/vllm/actions/runs/53002363161), [92-pass run with temporary conflicting AnyIO 4.9.0 #53005050822](https://github.com/GuoCheng24/vllm/actions/runs/53005050822), [clean AnyIO 4.16.0 run #53005357758](https://github.com/GuoCheng24/vllm/actions/runs/53005357758) (92 passed; `pip check` clean; [JUnit artifact](https://github.com/GuoCheng24/vllm/actions/runs/53005357758/artifacts/18345313712)), [Giraffe conftest.py at the pinned commit](https://github.com/0dust/giraffe/blob/6145d3099f2fe200f7b3fd92111119f04dc97c15/tests/conftest.py#L54-L65), [AnyIO 4.16.0 source](https://github.com/agronholm/anyio/blob/4.16.0/src/anyio/_backends/_asyncio.py), and [AnyIO 4.17.0 source](https://github.com/agronholm/anyio/blob/4.17.0/src/anyio/_backends/_asyncio.py).


### 2.8 The real streaming-input surface and a testability boundary

A further source pass resolves an important ambiguity: vLLM's resumable streaming-input feature is not the same thing as an OpenAI Chat Completions request with `stream=true`.

- vLLM's own end-to-end coverage is in [`tests/v1/e2e/general/test_streaming_input.py`](https://github.com/vllm-project/vllm/blob/5e068f6543b1c72edfa67a6c2ea0518e3fdc9c7e/tests/v1/e2e/general/test_streaming_input.py). It calls `AsyncLLM.generate()` with an async generator yielding `StreamingInput` objects. The module explicitly skips unless the platform is CUDA-alike or XPU and uses `facebook/opt-125m`. It covers bunched/spaced chunks, output equivalence, cancellation, and session completion. This is vLLM engine-level E2E coverage, not Giraffe coverage and not an OpenAI-compatible HTTP test.
- The public-facing vLLM Realtime speech-to-text API is a WebSocket surface (`/v1/realtime`) with `input_audio_buffer.append` and `input_audio_buffer.commit` events. Its serving layer converts audio into `StreamingInput` objects and passes the generator to `engine_client.generate()`. See [Realtime API docs](https://github.com/vllm-project/vllm/blob/5e068f6543b1c72edfa67a6c2ea0518e3fdc9c7e/docs/serving/online_serving/speech_to_text.md), [realtime serving adapter](https://github.com/vllm-project/vllm/blob/5e068f6543b1c72edfa67a6c2ea0518e3fdc9c7e/vllm/entrypoints/speech_to_text/realtime/serving.py), and [connection handler](https://github.com/vllm-project/vllm/blob/5e068f6543b1c72edfa67a6c2ea0518e3fdc9c7e/vllm/entrypoints/speech_to_text/realtime/connection.py).
- Giraffe's current performance implementation explicitly identifies its inference transport as HTTP/SSE and sets `websocket_rtt` to `not_applicable`, with a reason that HTTP/SSE requests have no WebSocket round trip. The inspected Giraffe tree has no WebSocket client/workload path. See [Giraffe performance implementation](https://github.com/0dust/giraffe/blob/6145d3099f2fe200f7b3fd92111119f04dc97c15/src/giraffe/performance.py).

**Implication:** Giraffe cannot itself originate the vLLM Realtime WebSocket traffic that exercises this public streaming-input path. The absence of a session fixture in `test_prefill_vllm.py` is therefore only part of the gap; there is also a transport/workload capability boundary. This is not a Giraffe bug if WebSocket/realtime support is outside its stated scope.

**Best end-to-end experiment:** on a supported GPU/XPU host, run one vLLM server exposing both its normal OpenAI-compatible HTTP/SSE endpoint and Realtime WebSocket endpoint. Run Giraffe's controlled HTTP prefill workload while a separate WebSocket client sends a deterministic, multi-chunk audio session (append/commit sequence) through the same engine. Capture raw `/metrics` snapshots before the session, after each chunk, during overlap, and after completion; retain WebSocket events/timestamps, Giraffe report/reason codes, server version/model/flags, and the exact test audio hash. Compare source-counter, computed-token histogram, prefill-time histogram, and finished-request deltas. Include an HTTP-only control and an idle-WebSocket control. If the model/runtime cannot provide comparable evidence or the telemetry is server-wide and contaminated, the correct result remains unavailable/inconclusive.

Do not substitute the engine-level `AsyncLLM.generate(StreamingInput)` test for the WebSocket integration experiment: it proves the engine feature but does not prove the deployed API-server metrics path or Giraffe's interpretation.


### 2.9 Published Alpha CLI smoke test (2026-12-31)

The published PyPI package `giraffe-llm==0.1.0a3` was installed in a fresh Python 3.12 virtual environment in GitHub Actions, separate from the development checkout and its dependency pins. `pip check` reported no broken requirements; `pip show` confirmed package version `0.1.0a3`; both `giraffe --help` and `giraffe run --help` completed successfully. Evidence: [Actions run #53006236902](https://github.com/GuoCheng24/vllm/actions/runs/53006236902).

This is a published-package installation and CLI-entrypoint smoke test only. It does not yet exercise a real OpenAI-compatible endpoint, execute a benchmark workload, or validate vLLM metrics. Keep it separate from the development-branch 92-test suite above.


## 7. Kaggle GPU host and remote execution bridge

The user's interactive Kaggle notebook was successfully allocated **2 × Tesla T4** (15 GiB each; compute capability 7.5), with CUDA available in PyTorch. However, its outbound checks failed DNS resolution for PyPI, GitHub, Hugging Face, and the vLLM wheel index. Local loopback binding succeeded. This is a host/network prerequisite failure, not a vLLM or Giraffe test failure.

To avoid overwriting that notebook and to avoid spending GPU quota while diagnosing networking, a separate Kaggle kernel and GitHub Actions bridge are being prepared. The first remote run requests CPU only, explicitly enables Kaggle Internet, checks DNS/HTTPS and loopback, and writes a JSON report. Only after that report proves network access should a separate pinned GPU runtime be attempted.

See [Kaggle execution bridge](kaggle-vllm-bridge.md) for workflow, kernel identity, secret handling, and next gates. A successful network preflight is not evidence of vLLM runtime integration.

## Live T4 ×2 integration attempt and dependency isolation (2027-01-01)

The first real Kaggle GPU endpoint run [#53022961179](https://github.com/GuoCheng24/vllm/actions/runs/53022961179) confirmed both T4 devices were visible, installed vLLM 0.33.0 successfully in a fresh Python 3.13 environment, cloned and pinned Giraffe to `6145d3099f2fe200f7b3fd92111119f04dc97c15`, and installed Giraffe. It stopped before starting the vLLM server because installing Giraffe into the same environment downgraded `opentelemetry-api` from 1.46.2 to 1.45.3, conflicting with vLLM's `opentelemetry-sdk==1.46.2` requirement.

This is a real dependency incompatibility, not a GPU, network, model, or Giraffe metric failure. The experiment now uses two isolated environments: vLLM server in `/kaggle/working/vllm-venv`, Giraffe HTTP/Prometheus client in `/kaggle/working/giraffe-venv`. Each environment receives its own `uv pip check`; neither check is weakened or bypassed. The server and client interact only through loopback HTTP/SSE and Prometheus metrics, matching the actual deployment boundary.

The corrected notebook is committed in this branch at `7da486e008ccd244184e92aac1d37d4b17f070da`. A fresh Kaggle run is triggered by that commit. No live inference or Giraffe verdict is claimed until the rerun produces its structured report and raw metrics.


### 2.10 Live GPU execution reached report generation (2027-01-01)

The centrally dispatched retry [#53043962721](https://github.com/GuoCheng24/vllm/actions/runs/53043962721) completed with Kaggle `KernelWorkerStatus.COMPLETE`. Its archived stdout confirms:

- vLLM 0.33.0 installed and its dependency check passed.
- Giraffe was checked out at `6145d3099f2fe200f7b3fd92111119f04dc97c15`, installed in its own environment, and its dependency check passed.
- vLLM server started; the OpenAI-compatible chat completion returned HTTP 200.
- `giraffe validate` exited 0.
- `giraffe run` exited **0** in 44.07 seconds, and the notebook proceeded to save `experiment-manifest.json`.
- The final Kaggle status was `KernelWorkerStatus.COMPLETE`; the 768 MiB disk preflight therefore no longer blocked execution.

This is the first successful live execution of the Giraffe workload command against the pinned vLLM endpoint on the Kaggle GPU host. However, the central artifact currently contains the Kaggle execution log but did not include the nested Giraffe `report.json` or experiment manifest. The notebook's success path parses `report.json` before writing the manifest and raising no exception; combined with the completed kernel status, this establishes that report generation/parsing did not abort the notebook. It does **not** establish the report's verdict or individual check results because the JSON contents were not retrieved. Therefore, record this as **live execution/report-generation pass; telemetry verdict not yet independently inspected**, not as a full Giraffe compatibility pass.

Next evidence hardening: copy the parsed Giraffe report and a compact result summary to predictable top-level output files, print the verdict/check summary to Kaggle stdout, and ensure the central artifact retrieves both JSON files. Then inspect the exact check outcomes, metrics, and any unavailable/inconclusive reason before deciding whether the integration is fully passed.


### 2.11 Evidence-export hardening after first live execution

The notebook now exports the parsed Giraffe `report.json` and experiment manifest to top-level `/kaggle/working` files, prints the report verdict/check summary and JSON to stdout, and copies raw Prometheus snapshots plus the vLLM server log to the same output root. The central dispatcher now collects report JSON, manifest JSON, `.prom` snapshots, and logs. This directly addresses the evidence gap from run #53043962721; the next GPU rerun must be inspected at check level before any compatibility verdict is assigned.


### 2.12 Second GPU run and report inspection (2027-01-01)

The evidence-export rerun [#53095861418](https://github.com/GuoCheng24/vllm/actions/runs/53095861418) completed with Kaggle `KernelWorkerStatus.COMPLETE`. The central artifact [18386560359](https://github.com/GuoCheng24/vllm/actions/runs/53095861418/artifacts/18386560359) contained the Kaggle stdout log. Although the separate JSON files and raw Prometheus snapshots were not returned by `kaggle kernels output`, the notebook's `GIRAFFE_REPORT_JSON=` stdout record contained the complete machine-readable Giraffe report; it was reconstructed from the archived log and parsed independently.

Observed result:

- Giraffe report `overall: pass`, schema version 8, suite `0.1.0a4.dev0`.
- Required checks: `access: pass`, `serving: pass`, `first_output: pass`.
- Serving: 7/7 valid and complete responses, 0 failures, 0% error rate; p50 completion 198.9 ms, p95 242.2 ms; median first-output 63.5 ms; median generation rate 35.1 tokens/s. Four scored responses were 4/4 correct. These are small smoke-workload measurements, not capacity or production benchmarks.
- First-output: 6/6 completed; p95 63.6 ms against the configured 10,000 ms limit.
- Prefill: `inconclusive` for both 2,048- and 8,192-token prompts. All request-attributed engine timing samples were unavailable (5/5 cold samples at each length and the repeated-prompt cache sample); therefore no request-scoped prefill tokens/s or cache-hit verification can be claimed.
- The report separately recorded server-wide vLLM prefill estimates: 5,339 tokens/s for the 2,048-token workload and 1,681 tokens/s for the 8,192-token workload. These are aggregate server-wide measurements and must not be substituted for request-attributed prefill results.
- The host exposed 2 × Tesla T4, but the vLLM server process was explicitly pinned with `CUDA_VISIBLE_DEVICES=0`; this run therefore exercised one visible T4 for inference. Giraffe's optional GPU telemetry check was not selected, so GPU utilization/temperature/throttling were not validated.
- Load, context, correctness, and other optional checks were not selected. The report warns that other traffic and replica identity are unknown.

The correct conclusion is **live endpoint + basic serving/streaming smoke pass; request-attributed prefill telemetry remains unresolved**. Prefill was explicitly optional (`required: false`) in this run, so its inconclusive status does not negate the overall pass. The report's top-level `overall: pass` reflects only the required access, serving, and first-output checks and must not be misrepresented as a complete prefill/GPU/performance certification.

The central request was restored to the CPU-only safe default in commit `a1126d36b869067a9cbbe31e89be41ef725b9de6`. CPU regression [#53095883369](https://github.com/GuoCheng24/vllm/actions/runs/53095883369) also completed successfully, with all dispatcher steps passing. The request file remains CPU-only.

### 2.13 Interpretation of vLLM prefill telemetry and next evidence gate

The absence of per-request prefill timings is consistent with the pinned Giraffe implementation and is not, by itself, evidence of a parser defect:

- Giraffe labels its per-request scope as `per_request`, but vLLM's Prometheus prefill histograms are aggregated by engine/model labels rather than request ID. The pinned Giraffe code therefore emits a separate `server_wide` row and explicitly states that it is never a per-request sample and is never compared as one.
- Giraffe's pinned test `test_each_length_gets_a_labelled_server_wide_rate` explicitly expects vLLM's server-wide rate to be measured while the per-request cold/cache-hit rows remain unavailable and the prefill check remains inconclusive. This is deliberate epistemic separation, not a failing compatibility assertion.
- vLLM 0.33.0 source confirms the relevant metric contracts: `request_prefill_kv_computed_tokens` and `request_prefill_time_seconds` histograms, plus `prompt_tokens_by_source` counters labelled by source. The latter distinguish `local_compute`, `local_cache_hit`, and `external_kv_transfer`; they are still cumulative engine/model-level counters, not request-ID traces.
- In this live run, Giraffe's consistency checks accepted the aggregate vLLM measurements for both prompt lengths: 5 requests and 9,980 locally computed tokens over 1.8692 seconds (5,339 tokens/s) at 2,048 tokens; 5 requests and 40,685 computed tokens over 24.2007 seconds (1,681 tokens/s) at 8,192 tokens. These are valid server-wide aggregates for the measured interval, not individual-request rates and not proof of a cache hit for the exact-repeat request.

Pinned source references:
- [Giraffe prefill implementation](https://github.com/0dust/giraffe/blob/6145d3099f2fe200f7b3fd92111119f04dc97c15/src/giraffe/prefill.py)
- [Giraffe vLLM telemetry parser](https://github.com/0dust/giraffe/blob/6145d3099f2fe200f7b3fd92111119f04dc97c15/src/giraffe/telemetry.py)
- [Giraffe vLLM prefill tests](https://github.com/0dust/giraffe/blob/6145d3099f2fe200f7b3fd92111119f04dc97c15/tests/test_prefill_vllm.py)
- [vLLM 0.33.0 metrics logger](https://github.com/vllm-project/vllm/blob/v0.33.0/vllm/v1/metrics/loggers.py)
- [vLLM 0.33.0 prompt token accounting](https://github.com/vllm-project/vllm/blob/v0.33.0/vllm/v1/metrics/stats.py)

Next work should focus on **raw evidence preservation and contract verification**, not inventing per-request attribution that this Prometheus interface does not provide: retain bounded, redacted `.prom` snapshots in the central artifact; verify exact metric names, labels, counter deltas and process identity; keep server-wide rates explicitly labelled; and test the cache-source accounting without claiming request-level causality. The next notebook revision adds a third snapshot immediately after the one-request chat smoke and before Giraffe starts, so the Giraffe-only aggregate delta can be separated from the preliminary chat request.

The report manifest has `metrics: false`, but `metrics_url` was explicitly configured. Giraffe's runner starts the runtime sampler when a metrics endpoint is configured, even if that top-level flag is false; the report confirms **35 periodic snapshots × 36 parsed series**, with no missing metric families. Thus the generic `vllm-v1` parser was exercised as well as the prefill-specific reader. Server-wide derived results over 34 valid intervals included 50,828 local-compute prompt tokens, 10,544 local-cache-hit prompt tokens, 0 external-KV-transfer tokens, a 17.18% prefix-cache hit ratio over 61,372 prompt tokens, 1,774.3 prompt tokens/s, and 3.38 generated tokens/s. Server TTFT mean was 1,356.9 ms; p95 4,500 ms and p99 4,900 ms were histogram estimates, not client request percentiles. They are not directly comparable to the 63.6 ms first-output p95 from the six-request Giraffe client check: the server histogram covered 20 observations including the long-prefill workload, while the client check is a different request subset and measures first body output. Peak observed running requests was 1, waiting 0, and cache occupancy 0.83%; the configured 90% cache-pressure threshold was never approached, so cache-pressure behavior was not exercised. These values are server-wide and include the preliminary chat smoke plus Giraffe traffic; they do not attribute cache hits or throughput to a particular request. The `vllm-v1` profile does not support server queue/inference duration families, and no DCGM GPU or node_exporter host metrics were available. The next run is configured explicitly with `metrics: true`, `metrics_interval_seconds: 1`, `metrics_max_samples: 64`, `metrics_max_series: 128`, and `metrics_runtime_version: 0.33.0`; it also uses the new post-chat baseline to tighten version provenance and isolate Giraffe-only counter deltas.

Evidence limitation for the earlier run #53095861418: its central artifact preserved the full stdout report but did not include separately copied `report.json`, manifest, raw `.prom` snapshots, or `vllm-server.log`. This limitation was partially closed by the later GPU run #53103233716, whose central artifact contains the reconstructed `report.json` and both raw Prometheus snapshots. The new run is documented below; it still predates the third post-chat snapshot and separate Manifest JSON export.

A compact, versioned evidence record preserving the run metadata, check-level measurements, GPU scope, and explicit non-claims is committed at [`docs/research/evidence/giraffe-vllm-live-gpu-2027-01-01-run-53095861418.json`](evidence/giraffe-vllm-live-gpu-2027-01-01-run-53095861418.json). The original stdout/report artifact remains available from the Actions run linked above.

The central extractor has since been hardened to reconstruct the notebook-level `EXPERIMENT_MANIFEST` from Kaggle stdout and save it as `experiment-manifest.json` alongside `report.json` and the allowlisted Prometheus snapshots. The parser was exercised against the archived #53095861418 log and recovered Python version, GPU inventory, and model/server metadata. This will apply to subsequent dispatcher artifacts; the archived #53095861418 artifact remains unchanged.


## Follow-up GPU run #53103233716 (2027-01-01)

- Kaggle completed with `KernelWorkerStatus.COMPLETE`; [central Actions artifact 18389330957](https://github.com/GuoCheng24/vllm/actions/runs/53103233716/artifacts/18389330957) was downloaded and inspected. The full `report.json` was recovered and reports `overall: pass`: required access, serving, and first-output checks passed. Serving had 7/7 valid responses, 0 failures, 0% error rate, client completion p50 170.4 ms / p95 226.2 ms, first-output p95 63.7 ms, and median generation rate 39.0 tokens/s. Four of four scored responses were correct.
- Optional prefill remained inconclusive for request-attributed cold and exact-repeat cache timings. Server-wide measurements passed consistency checks: 2,048-token case 9,980 computed tokens / 1.918 s / 5,204.6 tokens/s; 8,192-token case 40,685 computed tokens / 24.274 s / 1,676.1 tokens/s. These do not establish per-request prefill speed or cache hits.
- Two raw Prometheus snapshots were recovered and parsed: before 59,646 bytes / 440 samples / 130 families; after 61,437 bytes / 455 samples / 130 families. The three required prompt-source/prefill metric families were present in both. Across the entire interval, counter deltas were 61,442 prompt tokens, 10,560 cached prompt tokens, 144 generation tokens, and 22 successful requests (aggregate cache ratio 17.18%). This interval includes chat smoke, Giraffe traffic, and any other traffic; it is not Giraffe-only or request-attributed.
- The notebook experiment manifest was reconstructed from the archived Kaggle stdout locally. It confirms Python 3.13.16, vLLM 0.33.0, pinned Giraffe commit `6145d3099f2fe200f7b3fd92111119f04dc97c15`, Qwen2.5-0.5B-Instruct, two visible Tesla T4 devices, and one-device inference via `CUDA_VISIBLE_DEVICES=0`. The manifest was not a separate artifact in this run because the central extraction revision landed later.
- The durable structured evidence is [`giraffe-vllm-live-gpu-2027-01-01-run-53103233716.json`](evidence/giraffe-vllm-live-gpu-2027-01-01-run-53103233716.json). It records hashes, raw-counter deltas, checks, hardware scope, and non-claims.
- This run still used only the two-snapshot method and predates the post-chat/pre-Giraffe baseline plus explicit `metrics: true` / `metrics_runtime_version: 0.33.0` settings. One final GPU run is justified only to validate that new evidence path. It is not a reason to claim a performance uplift or production readiness.


## Final three-snapshot GPU evidence recovery — run #53108951577 (2027-01-01)

- The original dispatch [#53108951577](https://github.com/GuoCheng24/vllm/actions/runs/53108951577) pushed the GPU notebook successfully but its wait step timed out after 60 minutes because Kaggle status polling remained `KernelWorkerStatus.RUNNING`. The initial artifact therefore had 120 status samples (first `QUEUED`, then `RUNNING`) and no structured output.
- A later inspect-only dispatch [#53127455582](https://github.com/GuoCheng24/vllm/actions/runs/53127455582) did not push or rerun the notebook. It retrieved the completed Kaggle stdout. The log contains `GIRAFFE_REPORT_JSON`, the complete experiment manifest, all three `EVIDENCE_FILE_BASE64` metric snapshots, and nbconvert's completed notebook/HTML export. This establishes completed notebook execution from output evidence, although the Kaggle status API never returned `COMPLETE`.
- Recovered report run ID `e57fea8f64604bf487637149dbfcd524`, Giraffe suite `0.1.0a4.dev0`, overall `pass`. Required checks: access pass; serving pass (7/7 valid, 0 failed, 0% errors; completion p50 187.36 ms / p95 238.30 ms); first-output pass (p95 62.4 ms across 6 requests). Optional prefill is **inconclusive**: request-attributed engine timing was absent for all 5 cold and 1 exact-repeat requests at both tested context sizes. Generation/load/context/correctness/JSON/cancellation/recovery/dedicated-GPU checks were not selected.
- Giraffe `validate` and `run` both exited 0; run duration 45.08 seconds. Manifest: Python 3.13.16, vLLM 0.33.0, CUDA runtime 13.0, torch 2.11.0+cu130, Qwen/Qwen2.5-0.5B-Instruct, pinned Giraffe commit `6145d3099f2fe200f7b3fd92111119f04dc97c15`; two Tesla T4 devices were visible. Visible device count alone does not establish how many GPUs were used for inference.
- Three raw Prometheus snapshots were recovered and SHA-256 recorded in [the durable evidence JSON](evidence/giraffe-vllm-live-gpu-2027-01-01-run-53108951577.json). Baseline: 59,663 bytes / 440 samples; after chat smoke: 61,113 bytes / 455 samples; after Giraffe: 61,436 bytes / 455 samples. All three included the required prompt-source and prefill metric families.
- Phase-isolated engine-wide counter deltas after the post-chat baseline: 21 prefill requests, 32.3943 prefill seconds, 50,845 local-compute prompt tokens, 10,560 local-cache-hit prompt tokens, 120 generation tokens, and 21 successful requests. These are **server/model-wide aggregates**, not per-request results. The 10,560 cached tokens cannot be attributed to individual Giraffe requests or promoted into a request-level cache-hit rate. Server-wide prefill measurements for the 2,048-token and 8,192-token batches were respectively 5,342.7 and 1,673.3 tokens/s; they are not request-attributed.
- The central Actions failure is therefore a **completion-detection defect**, not a Giraffe execution failure. The durable record includes raw snapshot hashes and the recovered check-level results. The complete raw snapshots and stdout are in the inspect Actions artifact [18396389116](https://github.com/GuoCheng24/vllm/actions/runs/53127455582/artifacts/18396389116), retained for 30 days.
- Remaining limitations: no DCGM or node_exporter host telemetry; no dedicated load/capacity benchmark; optional correctness and recovery checks were not selected; prefill request attribution remains unresolved. This validates the current integration smoke path, not production readiness or a performance uplift.
