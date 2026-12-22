---
type: CommandRun
title: Failed background server start with '&' in terminal command
description: Hermes agent CLI serve command attempted with shell backgrounding
resource: agentmemory://observation/obs_mt4ha3qh_f530ffabd48c
tags: ["background process management", "Hermes CLI server", "port scanning", "HTTP health check", "commandrun"]
timestamp: 2026-08-22T14:33:07.431343+00:00
source: agentmemory
session_id: 20260822_091420_0f58d0
importance: 3
confidence: 1
---
# Summary

A terminal command tried to launch the Hermes agent server in the background using shell & and then scan for its port and query /hermes/config. The tool blocked it because backgrounding is not allowed in foreground terminal calls; the command must be re-sent with background=true, and health checks should run in separate follow-up calls.

## Facts
- Command attempted to start hermes_cli.main serve on 127.0.0.1 with port 0 using & backgrounding inside a foreground terminal call
- Tool rejected the command: foreground commands cannot use '&'; must use terminal(background=true) instead
- Follow-up port scan (54321-65535) and /hermes/config HTTP check were part of the same inline python3 block and never ran
- Python virtual environment at /Users/davec/.hermes/hermes-agent/venv/bin/python was the target interpreter
- Exit code was -1 with status error; no output was produced

## Concepts
- background process management
- Hermes CLI server
- port scanning
- HTTP health check

## Files
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main.py`

_Importance: 3 · Confidence: 1_
