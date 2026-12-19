# Benchmark protocol

Status: measurements pending. This document defines a reproducible method, not performance claims.

## Record each configuration

- Device model, SoC, RAM, Android version and application version.
- Model name, exact file format, quantization, file size and checksum.
- Settings: context, thread count, backend, sampling settings and optimization mode.
- Power and thermal conditions; distinguish cold and warm runs.

## Inference measurements

Use the same prompt, deterministic settings and generation length across comparisons. Separate prompt processing, time to first token and output token rate. Repeat each configuration at least five times, disclose all completed and failed trials, and report median and range. Record peak process memory, device thermal state and battery conditions when available. For longer runs record sustained throughput and errors.

## Agentic workload evaluation

Prepare a fixed set of tasks (file generation, small Java app build, approved web reading, recovery after a tool error). For each record whether the task completed, whether verification passed, time, token count, tool calls, errors and human interventions. Compare equivalent tasks with the same model/settings and disclose changes.

## Current evidence

The 22.0 APK and source ZIP passed archive integrity checks. The APK SHA-256 matched the supplied README. The eight binary/dependency checksums in the source archive matched their manifest. The prior notes describe compiler tests, an Android test activity and simulated Chromium controller tests; this preparation did not repeat those tests or verify inference on a phone.
