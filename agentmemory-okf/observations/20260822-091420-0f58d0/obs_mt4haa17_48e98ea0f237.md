---
type: CommandRun
title: Started Hermes CLI server in background
description: Terminal launched hermes_cli.main serve on port 0 with PID 30123
resource: agentmemory://observation/obs_mt4haa17_48e98ea0f237
tags: ["Hermes CLI server", "background process", "ephemeral port", "commandrun"]
timestamp: 2026-08-22T14:33:15.593701+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 5
confidence: 1
---
# Summary

A background terminal command launched the Hermes CLI server using the project's virtualenv Python. The server listens on localhost with an ephemeral port (port 0), and the process was successfully spawned with PID 30123 under session proc_6dd796fbb626.

## Facts
- Command: cd /Users/davec/.hermes/hermes-agent && /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main serve --host 127.0.0.1 --port 0
- Process started in background with session_id proc_6dd796fbb626 and PID 30123
- Exit code 0, no error; server binds to 127.0.0.1 on ephemeral port 0
- Working directory: /Users/davec/.hermes/hermes-agent; Python interpreter from venv

## Concepts
- Hermes CLI server
- background process
- ephemeral port

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`

_Importance: 5 · Confidence: 1_
