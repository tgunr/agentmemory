---
type: CommandRun
title: Extract dashboard session token from hermes_cli serve env and check local ports
description: Recovered token via ps -E; only Redis listening among checked ports
resource: agentmemory://observation/obs_mto6qgfg_ca6b8aea4473
tags: ["process environment inspection", "ps -E", "pgrep", "lsof port check", "Redis listener", "Hermes CLI serve", "session token extraction", "commandrun"]
timestamp: 2026-09-05T09:33:18.119832+00:00
source: agentmemory
session_id: 20260905_043242_300a05
importance: 3
confidence: 1
---
# Summary

The agent inspected the running Hermes CLI server process environment to obtain its dashboard session token, which was printed to output (secret, must not be stored). It then enumerated local listening TCP ports and found only Redis on 6379; the dashboard port, 9000, and Ollama's 11434 were not listening. This is a routine diagnostic/credential-retrieval step, not an architectural change.

## Facts
- Command located the hermes_cli.main serve --host 127.0.0.1 --port 0 process via pgrep and read its environment with `ps -E`
- HERMES_DASHBOARD_SESSION_TOKEN was successfully extracted from the process environment (value redacted — secret)
- lsof -nP -iTCP -sTCP:LISTEN filtered for 127.0.0.1 ports 32768, 9000, 6379, 11434
- redis-server PID 13023 (user davec) is listening on 127.0.0.1:6379
- No listeners found on 127.0.0.1:32768, 9000, or 11434
- Exit code 0, no errors

## Concepts
- process environment inspection
- ps -E
- pgrep
- lsof port check
- Redis listener
- Hermes CLI serve
- session token extraction

## Files
- `hermes_cli/main.py`

_Importance: 3 · Confidence: 1_
