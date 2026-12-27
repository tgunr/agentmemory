---
type: discovery
title: Explored turboquant-mlx repo structure and serve CLI
description: Listed project root and printed turboquant_mlx.serve --help
resource: agentmemory://observation/obs_mupw4ske_569bc27403a4
tags: ["MLX server", "OpenAI-compatible HTTP server", "TurboQuant prompt cache", "speculative decoding", "CLI interface", "discovery"]
timestamp: 2026-10-01T18:51:45.945900+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Ran ls on the turboquant-mlx project root and printed the serve module CLI help to understand available server options and project layout. The server exposes an OpenAI-compatible HTTP API with MLX backend, speculative decoding support, and TurboQuant prompt-cache management with disk-cache restore for evicted states.

## Facts
- Working directory: /Users/davec/MCP_Local/turboquant-mlx
- Serve module is an OpenAI-compatible HTTP server backed by mlx_lm.server, TurboQuant-aware loader
- Default host: 127.0.0.1, default port: 8080
- Prompt-cache byte cap defaults to auto (caps only when working-set headroom is tight)
- Evicted KV states restore from --disk-cache when enabled
- Key CLI flags: --model, --adapter-path, --host, --port, --allowed-origins, --draft-model, --num-draft-tokens, --trust-remote-code, --log-level, --chat-template, --temp, --top-p, --top-k, --min-p, --max-tokens, --decode-concurrency, --prompt-concurrency, --prefill-step-size, --prompt-cache-size, --prompt-cache-bytes, --pipeline
- Command exit code: 0

## Concepts
- MLX server
- OpenAI-compatible HTTP server
- TurboQuant prompt cache
- speculative decoding
- CLI interface

## Files
- `/Users/davec/MCP_Local/turboquant-mlx`
- `turboquant_mlx/serve.py`

_Importance: 5 · Confidence: 1_
