---
type: CommandRun
title: Inspected Hermes config.yaml sections via Python script
description: Extracted top-level keys and immediate children for agent, delegation, kanban, model from /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_mupvay4h_1f334a636a7e
tags: ["Hermes config", "YAML configuration", "AI agent configuration", "subagent delegation", "kanban auto-decomposition", "Hermes 設定", "commandrun"]
timestamp: 2026-10-01T18:28:33.467593+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

A Python one-liner parsed the Hermes YAML config and printed the agent, delegation, kanban, and model sections with their child keys. The output reveals key runtime settings such as agent retry/turn limits, delegation spawn limits and orchestrator flags, kanban auto-decomposition and dispatch intervals, and the model gateway provider/base URL. The auto_decomposer and dispatcher targets were requested but did not appear in the output.

## Facts
- Config file path: /Users/davec/.hermes/config.yaml
- agent: api_max_retries: 3, max_turns: 150, parallel_tool_call_guidance: true, reasoning_effort: medium, verbose: false, personalities: hype/kawaii/surfer
- delegation: child_timeout_seconds: 600, max_concurrent_children: 10, max_iterations: 250, max_spawn_depth: 1, inherit_mcp_toolsets: true, orchestrator_enabled: true, subagent_auto_approve: false
- kanban: auto_decompose: true, auto_decompose_per_tick: 3, dispatch_in_gateway: true, dispatch_interval_seconds: 60, failure_limit: 2, worker_log_rotate_bytes: 2097152
- model: base_url: https://api.kilo.ai/api/gateway, default: kilo-auto/efficient, ollama_num_ctx: 65536, provider: kilocode
- Requested targets auto_decomposer and dispatcher produced no output (sections not present or not matched)
- Exit code 0, no error

## Concepts
- Hermes config
- YAML configuration
- AI agent configuration
- subagent delegation
- kanban auto-decomposition
- Hermes 設定

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
