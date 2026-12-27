---
type: file_edit
title: Changed turboquant8 API port from 8008 to 8000
description: Hermes ollama provider config.yaml patch
resource: agentmemory://observation/obs_mt9uyq1z_fd1cd8a0590b
tags: ["ollama provider config", "Hermes profile configuration", "LLM API endpoint", "file_edit"]
timestamp: 2026-08-26T08:55:01.987615+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

A patch operation updated the ollama provider configuration for turboquant8, switching its API endpoint from port 8008 to port 8000. The change was applied successfully to config.yaml, though a warning notes the file was previously modified by a sibling subagent that this agent did not read, posing a potential overwrite risk.

## Facts
- Modified /Users/davec/.hermes/profiles/ollama/config.yaml
- Changed turboquant8 provider api from http://127.0.0.1:8008/v1 to http://127.0.0.1:8000/v1
- Model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 context_length: 131072
- Model /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 context_length: 262144
- Patch succeeded with diff showing single-line api URL change
- Warning: file was modified by sibling subagent 20260825_145114_b2f55c but this agent never read it

## Concepts
- ollama provider config
- Hermes profile configuration
- LLM API endpoint

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 4 · Confidence: 1_
