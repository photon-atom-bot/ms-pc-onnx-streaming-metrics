---
name: ms-pc-onnx-streaming-metrics
description: Use when changing or reviewing this repository’s pinned upstream ONNX streaming-metrics validator consumer, its workflow, or its verification and documentation.
---

# ms-pc-onnx-streaming-metrics

## Repository role

This repository is a Microsoft PC Management validator consumer, not the upstream implementation. Its README says it invokes one validation from a pinned reusable suite using validator ID `onnx-streaming-metrics`. The documented purpose is to exercise streaming generation with a real ONNX GenAI model and check publication of metrics. It is not a performance benchmark or model-quality evaluation.

## Use this skill for

- Editing or reviewing `.github/workflows/validate-upstream.yml` or its documented invocation behavior.
- Updating the upstream reusable-suite/source revision or validator ID.
- Clarifying documented test prerequisites, limitations, or evidence.

## Workflow

1. Read this repository’s `README.md` and the relevant workflow file before changing consumer configuration. Keep changes within the consumer’s workflow and documentation unless the task explicitly asks for broader work.
2. Preserve the single-validator purpose and the documented ID `onnx-streaming-metrics`. When intentionally upgrading the upstream revision, update both documented pins together and verify their consistency against the intended upstream revision. Do not silently substitute an unpinned or different source.
3. Match verification to the request. For syntax-only changes, use syntax/static checks only (for example, parse/check the changed YAML and inspect the diff); do not run inference or imply runtime or hardware validation. Use only repository-documented checks rather than inventing commands.
4. Do not manually dispatch or otherwise initiate model inference, expensive tests, or hardware-affecting workloads unless explicitly requested. If runtime validation is explicitly requested, first confirm that a compatible model directory and required ONNX GenAI native runtime/backend dependencies are available.
5. Report exactly what changed and what checks actually ran. Separate static/configuration checks from real inference evidence, and state environment prerequisites or limitations.

## Scope and evidence boundaries

- This consumer reports upstream validation results; it should not patch, conceal, or claim to fix failures in upstream implementation.
- The README documents that without `OPENCLAW_ONNX_GENAI_MODEL` pointing to an existing directory, the test may return early and pass without running inference. A passing result in that condition is not evidence of streaming or metrics behavior.
- The documented check concerns streaming chunks and metrics (including `LastMetrics`, generated tokens up to 8, non-empty prompt, and non-negative rate); do not infer additional guarantees.
- Do not describe results as a benchmark, performance comparison, or model-quality assessment. Distinguish README-documented expectations from observed run results, and do not claim runtime, hardware, or integration validation unless it actually ran under the required conditions.
- The README flags possible upstream test/build issues. Treat these as documented caveats, not as independently verified current failures; report observed errors without masking them.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
