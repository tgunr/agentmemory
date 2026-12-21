---
type: CommandRun
title: TurboQuant serve log shows ValueError during model inference
description: grep on /Users/davec/Library/Logs/turboquant-serve.err on 2026-10-01
resource: agentmemory://observation/obs_mupw74fi_23b02ec58618
tags: ["ValueError rms_norm tensor shape mismatch", "TurboQuant MLX model serving", "Python threading exception traceback", "commandrun"]
timestamp: 2026-10-01T18:53:34.633517+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 6
confidence: 1
---
# Summary

A terminal grep of the TurboQuant serve error log on Oct 1 2026 revealed a ValueError in rms_norm where a weight tensor has 5120 elements but does not match the last dimension of input x. The error occurred during model generation in Thread-1 (_generate) after successful chat completion requests, suggesting a shape mismatch during inference with the Qwen3.8-27B-tq4-g64 model.

## Facts
- Log file: /Users/davec/Library/Logs/turboquant-serve.err
- TurboQuant model path: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- Error line 3961: ValueError: [rms_norm] (*weight) must have the same size as the last dimension of x but has 5120 elements
- Exception occurs in Thread-1 (_generate) with truncated Python traceback
- Metal buffer-cache limit: 4.00 GiB (explicit)
- HTTP POST /v1/chat/completions returned 200 before the error

## Concepts
- ValueError rms_norm tensor shape mismatch
- TurboQuant MLX model serving
- Python threading exception traceback

## Files
- `/Users/davec/Library/Logs/turboquant-serve.err`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 6 · Confidence: 1_
