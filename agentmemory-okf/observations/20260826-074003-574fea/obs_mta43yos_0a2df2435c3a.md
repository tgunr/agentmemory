---
type: CommandRun
title: Diagnostics: turboquant-serve log tail + CPU/RAM snapshot
description: Server health check during Qwen3.8-27B-tq4-g64 serving
resource: agentmemory://observation/obs_mta43yos_0a2df2435c3a
tags: ["PolarQuantized layers", "Ollama API compatibility", "OpenAI-compatible endpoint", "model reload", "commandrun"]
timestamp: 2026-08-26T13:11:02.877951+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

Diagnostic command tailed the turboquant-serve log and sampled system resources. The server is serving Qwen3.8-27B-tq4-g64 via OpenAI-compatible /v1/chat/completions (now 200 OK after earlier 500s), while Ollama-style endpoints remain unimplemented (404). Multiple model reloads (4x PolarQuantized layer replacement) suggest repeated loading. Resource snapshot did not capture PID 20567 memory due to truncation.

## Facts
- Serve log shows repeated 404s for Ollama-compat endpoints (/api/show, /api/tags, /api/v1/models, /v1/props, /props, /version) from probing clients
- Malformed path requests /v1/models//Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 return 404
- /v1/models returns 200 OK; /v1/chat/completions had two 500 errors then recovered to 200 OK
- Model Qwen3.8-27B-tq4-g64 loaded with 496 layers replaced by PolarQuantized versions
- Four separate "Replaced 496 layers" reload events occurred in the log tail
- Top CPU processes are macOS system daemons (mediaanalysisd, fileproviderd, WindowServer) plus node (hermes); no turboquant process in top 15
- RAM usage query for PID 20567 was truncated in output and not captured

## Concepts
- PolarQuantized layers
- Ollama API compatibility
- OpenAI-compatible endpoint
- model reload

## Files
- `/Users/davec/Library/Logs/turboquant-serve.log`

_Importance: 5 · Confidence: 1_
