---
type: CommandRun
title: Gateway process and platform state inspection
description: Checked running hermes gateway processes and gateway_state.json
resource: agentmemory://observation/obs_muqjhkcn_d4d0c46f70fc
tags: ["hermes gateway", "platform connectivity", "gateway_state.json", "commandrun"]
timestamp: 2026-10-02T05:45:32.997417+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 3
confidence: 1
---
# Summary

Inspected the running hermes gateway process tree and its state file. The gateway is running under an external supervisor, with email connected but telegram and bluebubbles disconnected; bluebubbles is flagged as needing attention.

## Facts
- Supervisor chain: PID 75660 (osascript) -> 75669 (python) -> 75717 (python gateway)
- Gateway PID 75717 running hermes_cli/main.py gateway run --external-supervisor
- Gateway start_time 179076487961, gateway_state "running", restart_requested false, active_agents 0
- Telegram platform: disconnected, no error, needs_attention false
- Email platform: connected, writer_pid 75717
- Bluebubbles platform: disconnected, needs_attention true

## Concepts
- hermes gateway
- platform connectivity
- gateway_state.json

## Files
- `/Users/davec/.hermes/gateway_state.json`

_Importance: 3 · Confidence: 1_
