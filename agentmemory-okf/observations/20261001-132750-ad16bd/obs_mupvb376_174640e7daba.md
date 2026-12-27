---
type: CommandRun
title: Inspect model/delegation config for default and develop profiles
description: Hermes profile configs at ~/.hermes/profiles/{default,develop}/config.yaml
resource: agentmemory://observation/obs_mupvb376_174640e7daba
tags: ["Hermes profile config", "turboquant provider", "delegation orchestrator", "commandrun"]
timestamp: 2026-10-01T18:28:40.047946+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

Inspected both Hermes profiles to compare their model and delegation configuration. The default profile runs a 14B model with no delegation settings, while the develop profile runs a larger 27B model and has delegation enabled with orchestrator support but empty subagent model/provider credentials.

## Facts
- default profile model: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, provider turboquant, base_url http://127.0.0.1:8000/v1, context_length 131072
- default profile has no delegation: block
- develop profile model: /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64, ollama_num_ctx 65536, provider turboquant, base_url http://127.0.0.1:8000/v1
- develop profile delegation block: empty model/provider/base_url/api_key/api_mode, inherit_mcp_toolsets true, max_iterations 250, child_timeout_seconds 600, reasoning_effort empty, max_concurrent_children 10, max_spawn_depth 1, orchestrator_enabled true, subagent_auto_approve false

## Concepts
- Hermes profile config
- turboquant provider
- delegation orchestrator

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 4 · Confidence: 1_
