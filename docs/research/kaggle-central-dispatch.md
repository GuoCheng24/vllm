# Central Kaggle dispatcher

**This is the only supported Kaggle execution entry point for the project fleet.** Store one `KAGGLE_API_TOKEN` repository secret in the central `GuoCheng24/vllm` repository. Individual project repositories (EdgeDesk, AIDrama, World Model Lab, AltcoinResearch, and others) do not need, receive, or forward a Kaggle token.

## Operating model

- **One Kaggle credential**: the central vLLM repository owns the sole `KAGGLE_API_TOKEN`.
- **Central-only GitHub read credential**: private source synchronization additionally requires one fine-grained, read-only GitHub token stored only as `CENTRAL_GITHUB_READ_TOKEN` in the central repository. Grant Contents: read-only only to private repositories in `kaggle/dispatch/allowed-sources.json`. Public allowlisted repositories can be read without this token. Do not create project-level secrets.

- **Verified source visibility (2027-01-01)**: `vllm` and `worldmodel-from-scratch` are public; `edgedesk`, `AIDrama`, and `AltcoinResearch` are private. The allowlist visibility metadata was corrected accordingly. Therefore the central read token only needs Contents: read on those three private repositories; it is not needed for World Model Lab.
- **Project repositories**: keep experiment code, manifests, dataset references, and research records; they do not contain Kaggle secrets.
- **Central runner**: validates the request against the explicit repository allowlist, checks out only the requested source directory, validates Kaggle metadata, submits the kernel, monitors completion, and stores a redacted execution record.
- **No secret forwarding**: neither central credential is passed to a project workflow or written into an artifact.
- **No per-project Actions dependency**: central execution runs on the central repository's runner.
- **Serialized account use**: a repository-wide concurrency group prevents concurrent jobs from racing the same Kaggle account.

## Current request path

The request file is `kaggle/dispatch/request.json`. The default `operation` is `run`. Set `operation` to `inspect` with only `kernel_slug` to retrieve the latest Kaggle execution logs and a small allowlisted set of diagnostic output files without pushing a new version or rerunning the kernel. Output retrieval uses Kaggle CLI's `--file-pattern` filter, avoiding large model/checkpoint files (see the [official Kaggle kernels CLI reference](https://github.com/Kaggle/kaggle-cli/blob/main/docs/kernels.md)). Existing-kernel run mode uses only `kernel_slug`. To sync source from a project repository, add all three fields:

```json
{
  "operation": "run",
  "kernel_slug": "kaggle-owner/kernel-slug",
  "timeout_minutes": 30,
  "require_gpu": true,
  "safe_to_publish_artifacts": false,
  "source_repository": "GuoCheng24/worldmodel-from-scratch",
  "source_ref": "main",
  "source_path": "kaggle/experiments/example"
}
```

- `source_repository` must exactly match an entry in `allowed-sources.json`.
- `source_ref` is a branch or tag.
- `source_path` is a repository-relative directory containing `kernel-metadata.json` and the notebook/script named by its `code_file`.
- The central dispatcher clones only the selected repository/ref and sparsely checks out that directory. It does not mirror the whole repository.
- The source metadata `id` must equal `kernel_slug`, and its title-derived slug must match. This prevents accidental submission to a different Kaggle kernel.
- The first CPU-only source-sync smoke passed in [run #53037057582](https://github.com/GuoCheng24/vllm/actions/runs/53037057582): the central runner cloned the allowlisted repository, sparse-checked out the declared directory, validated metadata, pushed Kaggle kernel version 1, observed completion, and uploaded a 3.4 KB redacted dispatch artifact. This validates the same-repository source path; private cross-repository reads still require the central-only read token. The inspect-only path also passed in [run #53037762114](https://github.com/GuoCheng24/vllm/actions/runs/53037762114), retrieving existing Kaggle logs and a filename-filtered diagnostic output artifact (about 4 KB) without pushing a new version or rerunning the GPU kernel. Do not point the dispatcher at trading/account data, personal data, or private datasets.

## Privacy and publication guard

- Pulled source is not uploaded as a GitHub artifact.
- Logs and outputs are downloaded only when `safe_to_publish_artifacts: true`. In run mode, output collection is filename-filtered to logs, manifests, and report JSON; it does not fetch model weights or checkpoints. Inspect mode also uses a small diagnostic filename allowlist. Keep this false for private/sensitive work, including trading/account data, personal data, private datasets, credentials, and unpublished research.
- Artifacts are stored in the central repository's Actions run and expire after 30 days.
- A redacted dispatch record is always retained in the run artifact. It records source repository/ref/path, not credentials.
- Kaggle quota and GPU availability remain account-level and are not multiplied by centralization.

## Credentials setup (central repository only)

1. In `GuoCheng24/vllm`, add repository secret `KAGGLE_API_TOKEN`.
2. Add repository secret `CENTRAL_GITHUB_READ_TOKEN` with fine-grained read-only Contents access to the allowlisted private repositories. It is only needed when source-sync mode targets a private repository; public source sync needs no second credential.
3. Do not add either secret to EdgeDesk, AIDrama, World Model Lab, AltcoinResearch, or any other project repository.

## Current limits

- The central dispatcher can rerun an existing Kaggle kernel, sync a declared directory from an allowlisted GitHub repository, or inspect logs from an existing kernel without rerunning it.
- It does not yet discover notebook directories automatically or execute arbitrary commands from project repositories; a project must explicitly provide the notebook directory and Kaggle metadata.
- The central GitHub read credential is a second central-only secret only for private source access; it is separate from the Kaggle credential. A GitHub App installation token can replace it in a later hardening pass.
- Kaggle execution is still subject to account quota, GPU availability, and Kaggle platform limits.


## Latest live GPU diagnostic (2026-12-31)

The central dispatcher was used for the vLLM × Giraffe GPU experiment in [run #53038014016](https://github.com/GuoCheng24/vllm/actions/runs/53038014016). Source clone, sparse staging, Kaggle metadata validation, and kernel push all passed. Kaggle then reported `KernelWorkerStatus.ERROR`.

The archived notebook stdout established the exact boundary:
- vLLM and Giraffe installed in separate environments; both dependency checks passed.
- vLLM server started and an OpenAI-compatible chat completion passed.
- `giraffe validate` passed.
- `giraffe run` exited 4 before executing the checks because the default disk preflight required 1 GiB but only 996.3 MiB remained (27.7 MiB short). No `report.json` was produced, so this is not a compatibility verdict.
- A non-fatal `sitecustomize` warning about missing `wrapt` was also present; it was not the cause of the run failure.

The experiment notebook now uses a unique output directory and passes `--min-free-disk 768MiB`. Giraffe's pinned source defines a 256 MiB maximum per-run storage budget; the 768 MiB preflight therefore leaves a 512 MiB reserve after that maximum. A targeted GPU rerun is still required to verify this adjustment and produce a real report.

After the GPU attempt, the default `kaggle/dispatch/request.json` was restored to a CPU-only source-sync smoke job (`require_gpu: false`, 10-minute timeout). Its source ref is `infra/kaggle-gpu-runner` because the smoke fixture is currently on that branch and is not yet present on `main`. This prevents an ordinary future dispatch from accidentally consuming GPU quota.


The default CPU-only request was revalidated after the GPU experiment in [run #53043786671](https://github.com/GuoCheng24/vllm/actions/runs/53043786671). It cloned the allowlisted source from `infra/kaggle-gpu-runner`, validated metadata, pushed the CPU smoke kernel, observed `KernelWorkerStatus.COMPLETE`, and collected a smoke report with `"status": "passed"`. The request remains CPU-only and does not consume GPU allocation.


A targeted GPU retry with the 768 MiB preflight fix and unique output directory was submitted in [run #53043962721](https://github.com/GuoCheng24/vllm/actions/runs/53043962721). The request file was immediately restored to the CPU-only smoke configuration; the corresponding run is queued behind the GPU job by the repository-wide concurrency lock. The GPU run has not yet produced a final status or report, so no integration verdict is claimed.


## Latest targeted GPU retry and CPU regression (2027-01-01)

- GPU run [#53043962721](https://github.com/GuoCheng24/vllm/actions/runs/53043962721) completed with Kaggle `KernelWorkerStatus.COMPLETE`. Central source sync, metadata validation, and Kaggle kernel push passed. The archived execution log confirms vLLM and Giraffe dependency checks passed, vLLM started, OpenAI-compatible chat inference passed, `giraffe validate` exited 0, and `giraffe run` exited 0 in 44.07 seconds. This resolves the earlier 1 GiB disk-preflight blocker with the 768 MiB setting.
- The notebook proceeded to save its experiment manifest. Its success path parses the Giraffe `report.json` before completing; however, the central artifact did not include the nested report/manifest files, so the actual Giraffe verdict and check-level results have **not yet been independently inspected**. Do not call this a full telemetry compatibility pass until those contents are retrieved.
- The CPU-only default request was then executed in [#53043971635](https://github.com/GuoCheng24/vllm/actions/runs/53043971635). Kaggle returned `KernelWorkerStatus.COMPLETE`; its output explicitly reports `central_dispatch_source_sync_smoke: passed`, with `gpu_requested: false` and `network_requested: false`. This confirms the restored safe default and serial queue behavior.
- The GPU retry artifact is [18363084093](https://github.com/GuoCheng24/vllm/actions/runs/53043962721/artifacts/18363084093); the CPU regression artifact is [18364133809](https://github.com/GuoCheng24/vllm/actions/runs/53043971635/artifacts/18364133809). Both are retained under the central Actions runs.


## Evidence-export hardening (2027-01-01)

The successful GPU run demonstrated that the Giraffe command can finish, but its nested report and manifest were not present in the central artifact. The experiment notebook has now been hardened to copy `report.json` and `experiment-manifest.json` to the top level of `/kaggle/working`, print a compact verdict/check summary plus the JSON report to Kaggle stdout, and export the two raw Prometheus snapshots and vLLM server log. The central dispatcher collection patterns now explicitly include report JSON, manifest JSON, Prometheus snapshots, and logs. Notebook commit: `0be96fb41737313de6bd7489b92ebbe42aac79e6`; central workflow commit: `5440998cae77151a0c36744478774a08ca1a901f`.

The workflow-file change automatically triggers a fresh CPU-only smoke run using the restored default request. After that passes, a second GPU run will use the new evidence-export path. Do not infer a Giraffe telemetry verdict from the previous run's successful exit code alone.


## Second GPU evidence-export run and CPU restoration (2027-01-01)

- GPU run [#53095861418](https://github.com/GuoCheng24/vllm/actions/runs/53095861418) completed successfully at the dispatcher level; Kaggle returned `KernelWorkerStatus.COMPLETE`. Artifact [18386560359](https://github.com/GuoCheng24/vllm/actions/runs/53095861418/artifacts/18386560359) was downloaded and inspected.
- The central artifact did not include the copied top-level JSON or raw Prometheus files. The Kaggle stdout log did include the complete `GIRAFFE_REPORT_JSON=` record, which was reconstructed and parsed. Report `overall: pass`; required `access`, `serving`, and `first_output` checks passed. Prefill was inconclusive because request-attributed engine timings were unavailable; optional GPU/load checks were not selected. See `docs/research/giraffe-vllm-validation.md` for the exact measurements and non-claims.
- The request file was restored to CPU-only safe config in commit `a1126d36b869067a9cbbe31e89be41ef725b9de6`. CPU regression [#53095883369](https://github.com/GuoCheng24/vllm/actions/runs/53095883369) has completed successfully; every dispatcher step passed.
- The pinned Giraffe implementation and tests have since been inspected: vLLM's engine/model-labelled Prometheus histograms intentionally do not expose request IDs, and Giraffe deliberately keeps those results server-wide rather than fabricating per-request prefill rates. The live report's server-wide rows passed their consistency checks. The remaining work is raw-metric evidence inspection and a final run with isolated pre/post-Giraffe snapshots, not a speculative parser rewrite.

## Raw-metrics export and provenance hardening (2027-01-01)

- The notebook emits bounded Prometheus snapshots in stdout; the central workflow decodes only the explicit allowlist: `metrics-before.prom`, `metrics-after_chat_smoke.prom`, and `metrics-after_giraffe.prom` (each capped at 256 KiB).
- The central workflow reconstructs `report.json` and the notebook-level `experiment-manifest.json` from the Kaggle stdout log. It prefers the structured output log and uses `kaggle-logs.txt` only as a fallback, preventing duplicate evidence extraction. The report and manifest parsers were exercised locally against archived run #53095861418 logs.
- Dispatch records now include exact `source_commit` and `workflow_sha`, in addition to requested repository/ref/path.
- Relevant commits: notebook third-snapshot export `3f913c63d14acdb60361a2fddf3d0def17123744`; explicit telemetry config `78ed0f93323fbfc9515173c7efe302d2495e00d9`; metrics allowlist `876e2a543d024e5260abc17822ec5fceaef76be8`; manifest extraction `166a25afc169be8b4c5c44a1b1198cf1650e3235`; duplicate-log guard `94a2c2479c79f219b075f82d8fd655af298a6b5b`; source provenance `01b19a3bfa0ae9901dfe63b5efc0526827102c41`.
- GPU rerun [#53103233716](https://github.com/GuoCheng24/vllm/actions/runs/53103233716) completed successfully. Kaggle returned `KernelWorkerStatus.COMPLETE`; artifact [18389330957](https://github.com/GuoCheng24/vllm/actions/runs/53103233716/artifacts/18389330957) was downloaded and inspected. The Giraffe report was recovered as `output/report.json` and reports `overall: pass` for required access, serving, and first-output checks. Optional prefill remained inconclusive for request-attributed timing; server-wide measurements were present and passed consistency checks.
- The artifact contains two raw Prometheus snapshots: 59,646-byte baseline (440 samples) and 61,437-byte after-run snapshot (455 samples), each with 130 metric families and all three required prefill/cache metric families present. Counter deltas over the entire interval were 61,442 prompt tokens, 10,560 cached prompt tokens, 144 generation tokens, and 22 successful requests. These aggregate deltas include the preliminary chat smoke, Giraffe suite, and any other traffic; they do not isolate Giraffe-only or per-request behavior.
- The experiment manifest was recoverable and parsed from the archived Kaggle stdout locally, but was not emitted as a separate file by this run because it predates the manifest-extraction workflow revision. The durable check-level record is `docs/research/evidence/giraffe-vllm-live-gpu-2027-01-01-run-53103233716.json`.
- This run saw two Tesla T4 GPUs, but the vLLM server was pinned to `CUDA_VISIBLE_DEVICES=0`, so inference used one T4. No DCGM or node_exporter metrics were collected.
- CPU regression [#53104775381](https://github.com/GuoCheng24/vllm/actions/runs/53104775381) also completed successfully. Its artifact confirms Kaggle `KernelWorkerStatus.COMPLETE`, the latest source commit `93f14f2cba71bf9429b24dd338e0194a934b8a99`, and workflow SHA `94a2c2479c79f219b075f82d8fd655af298a6b5b`. This run validates the CPU safe-default path and source provenance; its empty structured-evidence list is expected for the CPU smoke fixture.
- The CPU-safe request remains restored. The current notebook/workflow revisions add the third post-chat/pre-Giraffe snapshot, explicit telemetry settings, and manifest extraction; the above GPU run predates those changes. One targeted GPU rerun is justified to validate those specific evidence improvements, not to repeat the same workload for performance claims.


## Final evidence-path validation in progress (2027-01-01)

- The targeted GPU run [#53108951577](https://github.com/GuoCheng24/vllm/actions/runs/53108951577) has successfully validated request/credentials, cloned the allowlisted source, staged the notebook, validated Kaggle metadata, and pushed the GPU kernel version. It is currently waiting for Kaggle completion; report/artifact status is not yet known.
- Immediately after submitting that GPU request, `kaggle/dispatch/request.json` was restored and re-read as CPU-only `central-dispatch-source-sync-smoke` (`require_gpu: false`). The restore push's queued run #53108955833 was cancelled; the subsequent allowlist metadata correction created the current pending safe-default run [#53109136103](https://github.com/GuoCheng24/vllm/actions/runs/53109136103). Do not submit another dispatcher run while the GPU job holds the account concurrency slot.
- The allowlist's `worldmodel-from-scratch` visibility was corrected to `public` after checking live GitHub repository metadata. The other private allowlisted sources remain EdgeDesk, AIDrama, and AltcoinResearch.


## GPU completion-detection finding and recovery (2027-01-01)

- Original GPU dispatch [#53108951577](https://github.com/GuoCheng24/vllm/actions/runs/53108951577) reached the Kaggle push step, then the 60-minute status poll timed out. The 120 captured status samples progressed from `QUEUED` to `RUNNING`; no terminal state was returned.
- Inspect-only run [#53127455582](https://github.com/GuoCheng24/vllm/actions/runs/53127455582) retrieved the completed notebook stdout without pushing a new version. It recovered the report, experiment manifest, three base64-embedded Prometheus snapshots, and notebook/HTML export completion markers. The Giraffe report is `overall: pass` for required access, serving, and first-output checks; optional prefill remains inconclusive. Full interpretation and hashes are in [the validation record](https://github.com/GuoCheng24/vllm/blob/research/giraffe-vllm-validation/docs/research/giraffe-vllm-validation.md#final-three-snapshot-gpu-evidence-recovery--run-53108951577-2027-01-01) and [structured evidence JSON](https://github.com/GuoCheng24/vllm/blob/research/giraffe-vllm-validation/docs/research/evidence/giraffe-vllm-live-gpu-2027-01-01-run-53108951577.json).
- Root cause: Kaggle's status endpoint remained `RUNNING` even though the notebook log contained a completed report, saved experiment manifest, and completed nbconvert HTML export. This is a status/completion-detection mismatch, not evidence of a failed Giraffe run.
- Workflow fix: after the configured status wait expires, retrieve the Kaggle logs once and accept evidence-based completion only when all three independent markers exist: `GIRAFFE_REPORT_JSON=`, `Saved experiment manifest:`, and `Converting notebook __notebook__.ipynb to html`. The final-status artifact explicitly says this is inferred completion, not a Kaggle `KernelWorkerStatus.COMPLETE` response. The structured extractor now runs for both `run` and `inspect` operations, so inspect-only recovery can produce report, manifest, and allowlisted metrics files.
- The CPU-only safe request was restored after inspection. It remains `chengoogolx/central-dispatch-source-sync-smoke`, `require_gpu: false`, 10-minute timeout. The central repo remains the only holder of `KAGGLE_API_TOKEN`; private cross-repo sync still requires the optional central `CENTRAL_GITHUB_READ_TOKEN`.


## Regression of completion fallback and inspect evidence extraction (2027-01-01)

- Corrected workflow syntax is active in commit `f979ebdf3144c97a266d1ae589e0f003ccfa1d22`. CPU-only regression [#53131638563](https://github.com/GuoCheng24/vllm/actions/runs/53131638563) passed all dispatcher steps; Kaggle explicitly returned `KernelWorkerStatus.COMPLETE`. Its dispatch record confirms `require_gpu: false`, CPU smoke source, and exact source/workflow SHA.
- Inspect-only extraction regression [#53131786569](https://github.com/GuoCheng24/vllm/actions/runs/53131786569) passed all applicable steps without pushing or rerunning the GPU kernel. Its artifact [18397889975](https://github.com/GuoCheng24/vllm/actions/runs/53131786569/artifacts/18397889975) contains `output/report.json`, `report-summary.json`, `experiment-manifest.json`, and all three allowlisted raw Prometheus snapshots. The extracted-evidence index lists exactly those three snapshots (59,663 / 61,113 / 61,436 bytes). This confirms the new inspect-mode evidence extraction path end to end.
- The original GPU completion fallback (status API timeout followed by log-marker inference) is implemented and the workflow parses/runs correctly, but the fallback branch itself has not yet been exercised on a live GPU job after the fix. The GPU result is recovered and verified via inspect mode; do not claim the fallback branch is live-GPU validated yet.
- After the inspect regression, `kaggle/dispatch/request.json` was restored again to the CPU-only safe default. No GPU request remains in the checked-in request file.


- Final post-inspection restore regression [#53131856767](https://github.com/GuoCheng24/vllm/actions/runs/53131856767) also passed all dispatcher steps. Its downloaded artifact [18397689009](https://github.com/GuoCheng24/vllm/actions/runs/53131856767/artifacts/18397689009) confirms Kaggle `KernelWorkerStatus.COMPLETE`, `require_gpu: false`, the CPU smoke source path, and exact source/workflow commit `bb6dcc4583aadc3815ad30bf11229167ea3e6358`. The checked-in request is again CPU-only.


## Per-dispatch identity and submitted-notebook provenance (2027-01-01)

A further review found that the Kaggle logs endpoint can expose logs from a previous execution of the same kernel slug. The timeout fallback now fails closed unless the retrieved logs contain the exact unique dispatch ID injected into the notebook for the current GitHub Actions run, in addition to all three existing completion markers: `GIRAFFE_REPORT_JSON=`, `Saved experiment manifest:`, and completed nbconvert HTML export. The workflow records both the dispatch ID and SHA-256 of the exact staged notebook submitted to Kaggle. For non-`.ipynb` code files, no marker is injected and the timeout fallback intentionally cannot infer completion.

- CPU-only regression [#53134726522](https://github.com/GuoCheng24/vllm/actions/runs/53134726522) passed; its artifact [18399926063](https://github.com/GuoCheng24/vllm/actions/runs/53134726522/artifacts/18399926063) confirmed the injected dispatch ID was printed by Kaggle and persisted in the dispatch record. Kaggle returned `KernelWorkerStatus.COMPLETE`.
- Follow-up regression [#53134962013](https://github.com/GuoCheng24/vllm/actions/runs/53134962013) passed and confirmed the exact submitted-notebook SHA-256 was persisted in the artifact record. This also caught an nbformat warning caused by missing cell IDs in the original smoke notebook; the injected cell already had a valid ID.
- The final regression after normalizing missing IDs in all staged notebook cells passed in [#53135107969](https://github.com/GuoCheng24/vllm/actions/runs/53135107969). Artifact [18400196082](https://github.com/GuoCheng24/vllm/actions/runs/53135107969/artifacts/18400196082) confirms: CPU-only request, Kaggle `KernelWorkerStatus.COMPLETE`, smoke output `passed`, exact dispatch ID in Kaggle logs and dispatch record, submitted notebook SHA-256 recorded, and no `MissingIDFieldWarning`. Durable structured evidence: [kaggle-central-dispatch-2027-01-01-run-53135107969.json](evidence/kaggle-central-dispatch-2027-01-01-run-53135107969.json).
- One intermediate attempt (#53134496989) failed at Kaggle push due to newline escaping in the first marker-injection patch. That was corrected before the successful regression sequence; the later runs above passed. The first post-fix pass (#53134547824) also exposed a misplaced dispatch-record environment binding, corrected and verified by #53134726522.
- The live-GPU timeout-fallback branch remains **not yet exercised on a new GPU dispatch after this change**. The original GPU result remains independently recovered and verified through inspect mode. No extra GPU rerun was spent solely to manufacture a green test; CPU-only regressions validate the notebook mutation, exact identity propagation, evidence record, and normal Kaggle completion path.

The checked-in request remains CPU-only safe default. PR #2 remains Draft and unmerged.


## Private cross-repository source sync probe (2027-01-01)

A controlled CPU-only probe targeted the existing AIDrama fixture at `GuoCheng24/AIDrama@main:kaggle/runner-smoke`, Kaggle kernel `chengoogolx/aidrama-runner-smoke`, with `require_gpu=false` and `safe_to_publish_artifacts=false`. Request validation succeeded and confirmed the central Kaggle credential was present (value redacted). The clone step then failed closed because the central runner environment had an empty `CENTRAL_GITHUB_READ_TOKEN`; no project source was cloned, no notebook was staged or pushed, and no Kaggle execution occurred. This is direct evidence that the central read secret is currently absent/unavailable to the workflow, not evidence of an invalid Kaggle API token.

- Probe run [#53136365254](https://github.com/GuoCheng24/vllm/actions/runs/53136365254), artifact [18400925245](https://github.com/GuoCheng24/vllm/actions/runs/53136365254/artifacts/18400925245), and [durable structured evidence](evidence/kaggle-central-dispatch-2027-01-01-run-53136365254-private-source-blocked.json). The job log explicitly reports `CENTRAL_GITHUB_READ_TOKEN is required for private source repositories other than the central repository`; the environment value was blank.
- The AIDrama repository's old project-scoped reusable-workflow caller has been deleted. Its CPU smoke notebook and Kaggle metadata remain as the central source-sync fixture. AIDrama's historical note now records the central-only architecture transition.
- Immediately after the probe, `request.json` was restored to the known CPU-only central self-source smoke request (`require_gpu=false`). This avoids leaving a private-source request as the default and avoids accidental repeated failures.

**Required user-side setup to complete private sync:** create a fine-grained GitHub PAT with Contents: read access only to `GuoCheng24/AIDrama`, `GuoCheng24/edgedesk`, and `GuoCheng24/AltcoinResearch`, then add it as the single `CENTRAL_GITHUB_READ_TOKEN` repository secret in `GuoCheng24/vllm`. Do not put it in any project repository. Never paste the token into chat or commit it. After the secret is saved, rerun the AIDrama CPU-only probe; the workflow should then proceed through clone, sparse staging, metadata validation and Kaggle push. The existing Kaggle API token remains central-only and was not modified.


## Restored CPU-only central regression after private-source probe (2027-01-01)

After the private-source probe failed due to the missing central read token, the request was immediately restored to the known CPU-only self-source fixture. The restored run [#53136464315](https://github.com/GuoCheng24/vllm/actions/runs/53136464315) passed end-to-end:

- Kaggle returned `KernelWorkerStatus.COMPLETE` (not a timeout inference).
- Kernel version 19 was successfully pushed.
- Kaggle stdout contains the exact unique dispatch ID recorded in the dispatch record.
- The smoke notebook printed `"status": "passed"`, Python 3.13.18, `gpu_requested=false`, and `network_requested=false`.
- Submitted notebook SHA-256 was recorded as `f4ea3b431d0b78ab552398eb2eabee5027b318600c58f085e08390e9a67d0ae4`.
- Artifact [18400580990](https://github.com/GuoCheng24/vllm/actions/runs/53136464315/artifacts/18400580990) contains the redacted dispatch record, final status, both status samples, Kaggle logs, and smoke output. Structured evidence: [kaggle-central-dispatch-2027-01-01-run-53136464315.json](evidence/kaggle-central-dispatch-2027-01-01-run-53136464315.json).

This confirms that the central self-source path remains healthy after the private-source test and that the checked-in request is back to CPU-only safe defaults. It does not resolve the separate missing `CENTRAL_GITHUB_READ_TOKEN` blocker for private project repositories.


## Project-side Kaggle execution reference audit (2027-01-01)

A read-only audit of the current default-branch workflow trees and workflow contents was performed for the approved project repositories:

- `GuoCheng24/edgedesk`: no `.github/workflows/` files were present in the inspected default-branch tree.
- `GuoCheng24/AIDrama`: the former `.github/workflows/kaggle-runner-smoke.yml` caller was deleted. The remaining `consumer-grade-pipeline.yml` and `lead-response-prototype.yml` were inspected; no `KAGGLE_API_TOKEN`, Kaggle CLI execution, or reusable Kaggle runner reference was found.
- `GuoCheng24/AltcoinResearch`: all 16 current workflow files were inspected; no `KAGGLE_API_TOKEN`, Kaggle CLI execution, or reusable Kaggle runner reference was found.
- `GuoCheng24/worldmodel-from-scratch`: no workflow tree was found in the inspected default-branch view.

This is a source/workflow audit only. GitHub Actions secrets are not exposed by the repository contents API, so it does **not** prove that old project-level Kaggle secrets have been deleted. Those should be removed manually from any project repository settings where they were previously added. The architecture remains: one `KAGGLE_API_TOKEN` in the central `GuoCheng24/vllm` repository; no project-level Kaggle token configuration or forwarding.

## Central GitHub read-token handling review

The private clone step reads `secrets.CENTRAL_GITHUB_READ_TOKEN` only into the step environment, uses a one-command Git `http.extraheader` override (not a credential-bearing remote URL), and unsets the shell variables immediately after cloning. The workflow grants its built-in `GITHUB_TOKEN` only `contents: read`. The central read PAT must remain fine-grained, Contents: read, and restricted to the three private project repositories; never put it into notebook metadata, Kaggle secrets, artifacts, or source files.

## Private AIDrama source dispatch passed after central token configuration (2027-01-01)

The user confirmed that `CENTRAL_GITHUB_READ_TOKEN` was added to the central repository. A real CPU-only integration test then completed successfully:

- Run [#53138165617](https://github.com/GuoCheng24/vllm/actions/runs/53138165617) completed successfully; artifact [18401262082](https://github.com/GuoCheng24/vllm/actions/runs/53138165617/artifacts/18401262082).
- Private source clone, staging, metadata validation, dispatch marker insertion, Kaggle push, and the workflow completion wait all passed.
- Source: `GuoCheng24/AIDrama@main:kaggle/runner-smoke`, commit `5020ade86d25a555f78bf9a2c9a825304fe80e88`.
- Kaggle kernel: [chengoogolx/aidrama-runner-smoke](https://www.kaggle.com/code/chengoogolx/aidrama-runner-smoke), version 1.
- Dispatch ID: `53138165617-1-8950d55d65404ea9a6f9fe64ba0e7c21`; submitted notebook SHA-256: `5e454ce8b91d0a7563c20b13382df5c275ff186419859605fc9e6138e1844e25`.
- `require_gpu=false` and `safe_to_publish_artifacts=false`. No GPU was requested and notebook output was not collected.
- Structured evidence: [kaggle-central-dispatch-2027-01-01-run-53138165617-aidrama-private-source.json](evidence/kaggle-central-dispatch-2027-01-01-run-53138165617-aidrama-private-source.json).

### Defects found and fixed during the live test

1. The original `--filter=blob:none` partial clone caused sparse checkout to fetch blobs later through a promisor remote after the one-command authorization header had ended. The central clone now avoids the partial-blob filter, so the private source is fully present before credentials are unset.
2. The metadata validator incorrectly required the human-readable title slug to equal the Kaggle kernel ID. It now checks that the title is non-empty and separately validates the metadata ID and notebook file. The AIDrama fixture title was changed to `AIDrama Runner Smoke`, which resolves to the intended Kaggle URL slug.
3. The intermediate run #53137997627 pushed successfully but queried status using the non-canonical slug, so it failed at the wait step. The corrected run #53138165617 completed successfully.

The old `CENTRAL_GITHUB_READ_TOKEN` missing-token blocker recorded earlier in this document is now resolved. That historical failure remains in the revision trail, but it is no longer the current state.

After the successful private-source test, `kaggle/dispatch/request.json` was restored to the safe CPU-only central self-source fixture (`chengoogolx/central-dispatch-source-sync-smoke`, `require_gpu=false`, `safe_to_publish_artifacts=true`). The restoration triggered a fresh self-source regression run [#53138306682](https://github.com/GuoCheng24/vllm/actions/runs/53138306682); its completion is tracked separately and must not be inferred from the private-source pass.

## Restored self-source CPU regression passed (2027-01-01)

The request restoration triggered run [#53138306682](https://github.com/GuoCheng24/vllm/actions/runs/53138306682), which completed successfully after the private-source test. The request is therefore left at the intended safe self-source CPU-only default.

- Kaggle kernel version 20: [central-dispatch-source-sync-smoke](https://www.kaggle.com/code/chengoogolx/central-dispatch-source-sync-smoke).
- Artifact [18400683499](https://github.com/GuoCheng24/vllm/actions/runs/53138306682/artifacts/18400683499).
- Dispatch ID: `53138306682-1-4b2b28b08c1548cb822450e3215752a5`; notebook SHA-256: `ba5b538adb7afedce338b522d220b82028c8e08e0345ed36110f9bbb17aa2959`.
- `require_gpu=false`; bounded evidence collection passed.
- Structured evidence: [kaggle-central-dispatch-2027-01-01-run-53138306682-restored-self-source.json](evidence/kaggle-central-dispatch-2027-01-01-run-53138306682-restored-self-source.json).

Together, runs #53138165617 and #53138306682 establish both private AIDrama source access through the single central read token and a subsequent successful restoration/regression of the central CPU-only default.

## Private source validation expanded to EdgeDesk and AltcoinResearch (2027-01-01)

Two more allowlisted private repositories were tested through the same central dispatcher. Each received a deliberately minimal CPU-only, no-network fixture under `kaggle/central-source-smoke/`; no project data was read or published.

### EdgeDesk — passed

- Central run [#53140599218](https://github.com/GuoCheng24/vllm/actions/runs/53140599218); artifact [18402610205](https://github.com/GuoCheng24/vllm/actions/runs/53140599218/artifacts/18402610205).
- Kaggle kernel [edgedesk-central-source-smoke](https://www.kaggle.com/code/chengoogolx/edgedesk-central-source-smoke), version 1.
- Private clone, staging, metadata validation, push, and explicit status progression QUEUED → RUNNING → COMPLETE all passed. The downloaded `final-status.txt` explicitly says `KernelWorkerStatus.COMPLETE`.
- Source commit `3b3b28c35898b7a10cc7a9783f3bbf20ec07177a`; dispatch ID `53140599218-1-5c2ced2669c548b296af309d7f026dd7`; notebook SHA-256 `1d38ecd8fa679c3fdea0d2457c2d4132ba7d4957d8ba859214afaae259778c9a`.
- GPU disabled; output collection disabled. Project-side result note: [EdgeDesk RESULTS.md](https://github.com/GuoCheng24/edgedesk/blob/main/kaggle/central-source-smoke/RESULTS.md).
- Structured evidence: [EdgeDesk run JSON](evidence/kaggle-central-dispatch-2027-01-01-run-53140599218-edgedesk-private-source.json).

### AltcoinResearch — passed

- Central run [#53140895698](https://github.com/GuoCheng24/vllm/actions/runs/53140895698); artifact [18402520636](https://github.com/GuoCheng24/vllm/actions/runs/53140895698/artifacts/18402520636).
- Kaggle kernel [altcoinresearch-central-source-smoke](https://www.kaggle.com/code/chengoogolx/altcoinresearch-central-source-smoke), version 1.
- Private clone, staging, metadata validation, push, and explicit QUEUED → COMPLETE status all passed. The downloaded `final-status.txt` explicitly says `KernelWorkerStatus.COMPLETE`.
- Source commit `192478b763dbda4d864d7f726285c1c13d463790`; dispatch ID `53140895698-1-e02f98debdbe45479b339a5b70df6fdd`; notebook SHA-256 `afebb7b15c8cbd2f27f484549da0ef216ceef8fe358a66b7198ec84eb7ca1ce1`.
- GPU disabled; output collection disabled. Project-side result note: [AltcoinResearch RESULTS.md](https://github.com/GuoCheng24/AltcoinResearch/blob/main/kaggle/central-source-smoke/RESULTS.md).
- Structured evidence: [AltcoinResearch run JSON](evidence/kaggle-central-dispatch-2027-01-01-run-53140895698-altcoinresearch-private-source.json).

### Safe central default restored and re-tested

After both private-source tests, `kaggle/dispatch/request.json` was restored to the central self-source CPU-only fixture. Run [#53141125528](https://github.com/GuoCheng24/vllm/actions/runs/53141125528), artifact [18401957101](https://github.com/GuoCheng24/vllm/actions/runs/53141125528/artifacts/18401957101), passed. The artifact confirms `KernelWorkerStatus.COMPLETE`; Kaggle stdout includes `CENTRAL_DISPATCH_ID=53141125528-1-2d3dad7e578d4c859333aa6ecd227d12`, `status: passed`, `gpu_requested: false`, and `network_requested: false`. Structured evidence: [restored self-source JSON](evidence/kaggle-central-dispatch-2027-01-01-run-53141125528-restored-self-source.json).

### Current validated coverage and boundaries

- Private repository source + CPU notebook execution: AIDrama, EdgeDesk, AltcoinResearch — all passed. The central self-source regression also passed.
- Public World Model Lab is allowlisted, but it has not yet been given a fixture or tested in this validation sequence.
- These are source transport and minimal notebook execution checks, not validation of each project's real workloads, data-provider access, model quality, or GPU capacity.
- The repository content audit found no project-scoped Kaggle workflow/token forwarding in the reviewed EdgeDesk, AIDrama, or AltcoinResearch workflow trees. This does not prove whether old project-level GitHub Actions secrets still exist; GitHub's accessible content APIs do not reveal secret values or secret names. Remove any legacy project-level `KAGGLE_API_TOKEN` secrets manually if they remain.
- The single central `KAGGLE_API_TOKEN` and `CENTRAL_GITHUB_READ_TOKEN` architecture remains unchanged. Do not add project-scoped Kaggle credentials or restore project-scoped Kaggle workflows.

## World Model Lab public-source path migrated and validated (2027-01-01)

The public repository `GuoCheng24/worldmodel-from-scratch` already had a Kaggle fixture but also retained a legacy project workflow that passed `${secrets.KAGGLE_API_TOKEN}` to the reusable central workflow. That caller was removed from `.github/workflows/kaggle-runner-smoke.yml` (deletion commit `5f211cca4e935593c10463fc4ce485360811d4cc`). This closes a gap in the central-only credential migration.

The first central push [#53141424480](https://github.com/GuoCheng24/vllm/actions/runs/53141424480) succeeded but Kaggle status lookup failed because the title `World Model Kaggle Runner Smoke` generated a different canonical slug from `chengoogolx/worldmodel-runner-smoke`. The metadata title was corrected to `Worldmodel Runner Smoke`; this was a metadata/slug mismatch, not a source-access or token failure.

The corrected public-source run [#53141545148](https://github.com/GuoCheng24/vllm/actions/runs/53141545148), artifact [18401434007](https://github.com/GuoCheng24/vllm/actions/runs/53141545148/artifacts/18401434007), passed and its `final-status.txt` explicitly reports `KernelWorkerStatus.COMPLETE`. Kernel [worldmodel-runner-smoke](https://www.kaggle.com/code/chengoogolx/worldmodel-runner-smoke), version 2. Source commit `2d35c9bd1d63a40ae4831f1e456a3d3ad87bca44`; dispatch ID `53141545148-1-0e26f3edaa774a4a8964db92da6f3a7b`; notebook SHA-256 `122f420b23cf6c81f1b55255fb4d068d3cc57eba88b3280ded3d80cc4b4fda63`. GPU disabled; output collection disabled. Project-side migration and result note: [World Model Lab RESULTS.md](https://github.com/GuoCheng24/worldmodel-from-scratch/blob/main/kaggle/runner-smoke/RESULTS.md). Structured evidence: [World Model Lab public-source JSON](evidence/kaggle-central-dispatch-2027-01-01-run-53141545148-worldmodel-public-source.json).

## Final safe-default regression after the full source matrix

After testing AIDrama, EdgeDesk, AltcoinResearch, and World Model Lab, the request was restored again to the central self-source CPU-only fixture. Final run [#53141756443](https://github.com/GuoCheng24/vllm/actions/runs/53141756443), artifact [18402343072](https://github.com/GuoCheng24/vllm/actions/runs/53141756443/artifacts/18402343072), passed. Its artifact confirms `KernelWorkerStatus.COMPLETE`; Kaggle stdout reports `status: passed`, `gpu_requested: false`, and `network_requested: false`. Structured evidence: [final self-source JSON](evidence/kaggle-central-dispatch-2027-01-01-run-53141756443-final-self-source.json).

## Consolidated result

- Private source dispatch: AIDrama, EdgeDesk, AltcoinResearch — all passed with the central read token.
- Public source dispatch: World Model Lab — passed with the central dispatcher.
- Central self-source CPU regression — passed both before and after the expanded project matrix.
- Project-level Kaggle workflow callers: AIDrama was retired earlier; World Model Lab's remaining legacy caller was retired in this pass. EdgeDesk and AltcoinResearch had no project Kaggle workflows in their reviewed trees.
- Project-level GitHub Actions secrets cannot be enumerated or verified through the available repository content interface. If any legacy `KAGGLE_API_TOKEN` secret remains in a project repository, it must still be deleted manually. The central architecture itself uses the single central Kaggle token and central GitHub read token.
- These smoke tests validate source retrieval, notebook staging, metadata validation, and minimal CPU execution only. They do not certify application-specific workloads, real data-provider connectivity, GPU performance, or research/production correctness.
