---
type: CommandRun
title: Checked Hermes gateway listening ports and process
description: No matching listening socket found; gateway process identified as PID 65621
resource: agentmemory://observation/obs_mtlodhw1_5abd7f219189
tags: ["Hermes gateway", "port discovery", "process inspection", "commandrun"]
timestamp: 2026-09-03T15:23:48.046131+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

The command inspected the Hermes gateway's listening TCP sockets, relevant configuration entries, and active process. No listening socket matched the Hermes/gateway filter, while the gateway itself is running as PID 65621 under an external supervisor.

## Facts
- Command: lsof -nP -iTCP -sTCP:LISTEN | grep -E "hermes|gateway|ai.hermes" returned no rows
- ~/.hermes/config.yaml contains api=http://localhost:8001/v1, AGENTMEMORY_URL=http://localhost:3111, and OLLAMA_HOST=http://localhost:11434
- ~/.hermes/config.yaml did not show a direct gateway host/port binding in the grep output
- Gateway process PID 65621 is running python -m hermes_cli.main gateway run --replace --external-supervisor

## Concepts
- Hermes gateway
- port discovery
- process inspection

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
