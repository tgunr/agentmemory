---
type: CommandRun
title: TTFT benchmark failed on TurboQuant stream
description: Comparison script did not receive a content delta from the TurboQuant endpoint
resource: agentmemory://observation/obs_mtbm2yju_572b15318af6
tags: ["TTFT benchmarking", "SSE streaming", "OpenAI-compatible chat completions", "commandrun"]
timestamp: 2026-08-27T14:21:55.429891+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 4
confidence: 1
---
# Summary

The benchmark script successfully started and sent the first TurboQuant streaming request, but it did not observe any content token, leaving the first-token time as None. Formatting that None value caused the script to abort before reaching the Ollama comparison. The endpoint may be returning reasoning-only deltas, an error, or a nonstandard SSE payload.

## Facts
- Script /tmp/ttft.py compared http://localhost:8000 model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 against http://localhost:11434 model qwen3:latest-128k
- Prompts were a 3-line ocean haiku and a one-sentence closure explanation
- The TurboQuant request returned no choices delta with content, so first remained None
- Python raised TypeError: unsupported format string passed to NoneType.__format__ at line 29 before printing Ollama results
- The command reported exit_code 0 despite the traceback

## Concepts
- TTFT benchmarking
- SSE streaming
- OpenAI-compatible chat completions

## Files
- `/tmp/ttft.py`

_Importance: 4 · Confidence: 1_
