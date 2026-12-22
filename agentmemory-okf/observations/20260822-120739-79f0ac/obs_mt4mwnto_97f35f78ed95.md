---
type: FileRead
title: Read apply_classify.py script (truncated at line 60 of 132)
description: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py
resource: agentmemory://observation/obs_mt4mwnto_97f35f78ed95
tags: ["MCP server configuration management", "YAML config update with dry-run safety", "idempotent configuration flips", "/classify suggestion application", "fileread"]
timestamp: 2026-08-22T17:10:37.977232+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 3
confidence: 1
---
# Summary

Read the apply_classify.py script which is a CLI tool invoked by the agent only after user accepts a /classify suggestion. It safely toggles MCP server enabled flags in YAML config with dry-run default and validation. The file content was truncated at line 60, so the remainder (lines 61-132) has not been observed yet.

## Facts
- Script applies /classify suggestions by flipping mcp_servers `enabled` flags in ~/.hermes/config.yaml
- Only the `enabled` key under `mcp_servers` is changed; `command`, `args`, `env`, secrets preserved
- Idempotent: re-running with same set is a no-op (no churn)
- Dry-run by default; --apply required to actually write config.yaml
- Takes --enable server-name arguments; validates all requested servers exist in config
- Truncated: output shows lines 1-60 of 132; hint says use offset=61 to continue

## Concepts
- MCP server configuration management
- YAML config update with dry-run safety
- idempotent configuration flips
- /classify suggestion application

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 3 · Confidence: 1_
