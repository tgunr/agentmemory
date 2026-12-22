---
type: CommandRun
title: Restart Hermes gateway service via launchctl
description: terminal command with 60s timeout
resource: agentmemory://observation/obs_mta7g94c_224e601ce27c
tags: ["launchd service management", "Hermes gateway", "MLX model serving", "turboquant provider", "commandrun"]
timestamp: 2026-08-26T14:44:35.236802+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

Restarted the ai.hermes.gateway launchd service using launchctl kickstart, which completed successfully with exit code 0. After a 4-second wait, the service was confirmed running under PID 63576, and hermes status verified it is serving the Qwen3-14b-tq4 MLX model through the turboquant provider.

## Facts
- Executed: launchctl kickstart -k "user/$(id -u)/ai.hermes.gateway"
- kickstart exit code: 0 (success)
- New gateway PID: 63576 (from launchctl list | grep ai.hermes.gateway)
- Service name: ai.hermes.gateway
- Model in use: /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- Provider: turboquant

## Concepts
- launchd service management
- Hermes gateway
- MLX model serving
- turboquant provider

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 5 · Confidence: 1_
