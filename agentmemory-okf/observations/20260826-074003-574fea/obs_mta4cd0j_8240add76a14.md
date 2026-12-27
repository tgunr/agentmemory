---
type: CommandRun
title: Unloaded 14B model and attempted to suspend GUI apps/Ollama
description: Resource cleanup before model switching, exit code 255
resource: agentmemory://observation/obs_mta4cd0j_8240add76a14
tags: ["model unloading / RAM management", "process suspension", "MLX / Apple Silicon inference", "TurboQuant model serving", "commandrun"]
timestamp: 2026-08-26T13:17:34.816032+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

The agent executed a two-step resource cleanup: first stopping TurboQuant to unload a 14B model from RAM (succeeded, exit 0), then attempting to suspend GUI apps and Ollama via suspend-mini.sh --ollama. The overall exit code was 255, suggesting the suspension step failed or produced an error, though no error text was captured in the tail output.

## Facts
- Step 1 ran `tq_switch.sh stop`, succeeded with exit code 0; output: "All TurboQuant serves stopped (model unloaded from RAM)"
- Step 2 ran `suspend-mini.sh --ollama` to suspend GUI apps and Ollama for headroom; no tail output shown
- Overall command exit code was 255, indicating failure in Step 2 or the compound command
- Script paths: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh and /Users/davec/.hermes/scripts/suspend-mini.sh
- Goal was to free RAM by unloading a 14B model and suspending GUI apps plus Ollama

## Concepts
- model unloading / RAM management
- process suspension
- MLX / Apple Silicon inference
- TurboQuant model serving

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/.hermes/scripts/suspend-mini.sh`

_Importance: 5 · Confidence: 1_
