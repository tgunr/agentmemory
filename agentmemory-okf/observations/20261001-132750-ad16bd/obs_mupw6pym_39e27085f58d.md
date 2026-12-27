---
type: CommandRun
title: Grep turboquant-serve error log for crash context
description: Searched /Users/davec/Library/Logs/turboquant-serve.err for rms_norm, Traceback, and Error patterns
resource: agentmemory://observation/obs_mupw6pym_39e27085f58d
tags: ["MLX LLM server error log analysis", "rms_norm dimension mismatch", "token queue timeout", "jinja2 template error reasoning effort", "commandrun"]
timestamp: 2026-10-01T18:53:15.883411+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Ran a terminal grep against the turboquant-serve stderr log to identify root causes of crashes. Found three distinct error categories: an rms_norm weight dimension mismatch (5120 elements), repeated 600s token generation timeouts, and jinja2 template errors caused by an unsupported "reasoning effort high" value (only xhigh/medium/low are valid). This surfaces configuration and model-compatibility issues affecting the OpenAI-compatible MLX server.

## Facts
- Log file path: /Users/davec/Library/Logs/turboquant-serve.err
- ValueError at line 51: rms_norm weight has 5120 elements but does not match last dimension of x
- RuntimeError timeout: waited 600s for next generated token, suggests increasing MLX_VLM_TOKEN_QUEUE_TIMEOUT or reducing prompt size
- jinja2 TemplateError repeated 3 times: "Unexpected reasoning effort high. Supported types are xhigh (default), medium, and low."
- Server loads TurboQuant model from /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64
- Backend is mlx_lm.server running on 127.0.0.1 port 8083
- Environment uses Python 3.13 venv at /Users/davec/MCP_Local/turboquant-mlx/.venv

## Concepts
- MLX LLM server error log analysis
- rms_norm dimension mismatch
- token queue timeout
- jinja2 template error reasoning effort

## Files
- `/Users/davec/Library/Logs/turboquant-serve.err`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 5 · Confidence: 1_
