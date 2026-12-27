---
type: discovery
title: Hermes processes and services status check
description: Terminal command inspected running Hermes processes, heartbeat state, and launchctl services
resource: agentmemory://observation/obs_mu72znna_edd3b2c60226
tags: ["process monitoring", "heartbeat", "launchctl", "Hermes agent", "llama-server", "discovery"]
timestamp: 2026-09-18T14:56:06.257484+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command was run to enumerate Hermes-related processes, check the gateway heartbeat file, and list launchctl services matching "hermes". The output confirms the Hermes agent, gateway, CLI, webui, and llama inference server are all active, with the gateway heartbeat recently updated.

## Facts
- Hermes gateway running as PID 2878 via `hermes_cli.main gateway run`
- Heartbeat file at ~/.hermes/state/gateway.heartbeat shows PID 2878, updated 2026-09-18T14:55:52.793139+00:00
- Hermes CLI running as PID 4223 via `hermes_cli.main --profile default`
- Hermes serve running as PID 2685 via pyenv Python 3.13.2
- llama-server running as PID 3418 on host 127.0.0.1 port 18434
- Hermes webui running as PID 37413 via /Users/davec/hermes-webui/server.py
- launchctl services include ai.hermes.gateway (PID 2877), ai.hermes.webui (PID 37413), ai.hermes.basic-memory-obsidian-backfill (PID 37420)
- Two ssh -M -N -f processes visible (PIDs 33644, 33626)

## Concepts
- process monitoring
- heartbeat
- launchctl
- Hermes agent
- llama-server

## Files
- `/Users/davec/.hermes/state/gateway.heartbeat`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/.pyenv/versions/3.13.2/bin/python3.13`
- `/Users/davec/hermes-webui/server.py`

_Importance: 4 · Confidence: 1_
