---
type: CommandRun
title: Verify Hermes gateway restart and live model config
description: Live config points at a local turboquant Qwen3-14B model; launchd gateway restart attempted.
resource: agentmemory://observation/obs_mta7bj7q_dba78c372e18
tags: ["launchctl kickstart", "macOS launchd service restart", "Hermes gateway", "model configuration", "local LLM inference", "commandrun"]
timestamp: 2026-08-26T14:40:55.043614+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

Checked the live Hermes profile config and macOS launchd services, then attempted a forced restart of ai.hermes.gateway. The kickstart command exited 0, but the follow-up process check for PID 81635 printed nothing, so gateway liveness and PID stability remain unconfirmed.

## Facts
- Live model config at /Users/davec/.hermes/profiles/default/config.yaml sets model.default to /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4.
- The same config uses provider turboquant, base_url http://127.0.0.1:8000/v1, and context_length 131072.
- launchctl list showed ai.hermes.webui-watchdog, ai.hermes.webui with PID 1292, and ai.hermes.gateway with PID 81635 and status 143.
- launchctl kickstart -k user/$(id -u)/ai.hermes.gateway exited 0.
- The follow-up ps check for PID 81635 produced no process/args output, so gateway liveness and PID stability were not confirmed.

## Concepts
- launchctl kickstart
- macOS launchd service restart
- Hermes gateway
- model configuration
- local LLM inference

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
