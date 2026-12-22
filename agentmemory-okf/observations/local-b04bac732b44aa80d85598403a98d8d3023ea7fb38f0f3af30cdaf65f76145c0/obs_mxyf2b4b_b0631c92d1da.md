---
type: FileRead
title: Read gateway lifecycle guard function in terminal_tool_guards.py
description: Lines 560-624 of /home/davec/.hermes/hermes-agent/tools/terminal_tool_guards.py
resource: agentmemory://observation/obs_mxyf2b4b_b0631c92d1da
tags: ["gateway lifecycle guard", "supervised gateway process probe", "terminal tool command scanning", "hermes gateway restart prevention", "fileread"]
timestamp: 2026-12-22T08:02:59.147004+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 6
confidence: 1
---
# Summary

Read the gateway_lifecycle_block function which implements a fail-closed guard preventing supervised gateway processes from issuing lifecycle commands that could kill themselves. The guard distinguishes supervised gateway processes from ordinary gateway imports so normal tooling retains restart capability, and specifically blocks launchctl submit/bootstrap to avoid indirect restart loops.

## Facts
- File path: /home/davec/.hermes/hermes-agent/tools/terminal_tool_guards.py
- Function gateway_lifecycle_block(command, env, env_type, cwd, workdir, session_key) -> Optional[str] refuses gateway lifecycle commands from inside the supervised gateway
- Blocks systemctl, launchctl, and hermes gateway restart|stop|uninstall targeting hermes-gateway to prevent SIGTERMing the gateway and its own subprocess
- Guard is gated on _is_supervised_gateway_process() probe, not the raw _HERMES_GATEWAY marker, so hermes serve/CLI/web server can still restart the gateway
- launchctl submit/bootstrap is restricted inside a supervised gateway regardless of job label, to prevent indirect restart loops
- Returns a JSON error string when blocked, else None; force=True cannot bypass it
- Uses scan_gateway_lifecycle from cron.lifecycle_guard with a command working directory resolved via _resolve_command_cwd

## Concepts
- gateway lifecycle guard
- supervised gateway process probe
- terminal tool command scanning
- hermes gateway restart prevention

## Files
- `/home/davec/.hermes/hermes-agent/tools/terminal_tool_guards.py`

_Importance: 6 · Confidence: 1_
