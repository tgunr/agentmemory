---
type: CommandRun
title: System process audit
description: Checking running gateway and hermes/ollama services
resource: agentmemory://observation/obs_mtamawcg_a4be994a2fd8
tags: ["process management", "tui_gateway", "hermes_cli", "launchctl", "slash_worker", "commandrun"]
timestamp: 2026-08-26T21:40:19.645551+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 3
confidence: 1
---
# Summary

The user executed a command to audit active gateway processes and background services. This reveals a complex environment with multiple tui_gateway workers, a hermes agent gateway, and various model-specific slash workers running in parallel.

## Facts
- Multiple instances of tui_gateway.entry are running via miniconda python3.13
- hermes_cli.main gateway is running under PID 81951 with --external-supervisor
- tui_gateway.slash_worker processes are active for various models (kilo-auto/free, qwen3-14b-tq4, z-ai/glm-5.2:free)
- launchctl shows ai.hermes.gateway and com.turboquant.serve as active services
- Ollama is present in launchctl list

## Concepts
- process management
- tui_gateway
- hermes_cli
- launchctl
- slash_worker

## Files
- `/Users/davec/.hermes/logs/gateway.error.log`

_Importance: 3 · Confidence: 1_
