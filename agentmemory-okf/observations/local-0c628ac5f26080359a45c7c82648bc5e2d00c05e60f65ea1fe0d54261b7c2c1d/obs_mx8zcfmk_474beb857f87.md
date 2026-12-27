---
type: FileRead
title: Read gateway lifecycle guard in terminal_tool_guards.py
description: post_tool_call hook output showing read_file of /Users/davec/.hermes/hermes-agent/tools/terminal_tool_guards.py at offset 561
resource: agentmemory://observation/obs_mx8zcfmk_474beb857f87
tags: ["gateway lifecycle guard", "supervised gateway process", "terminal tool guards", "hermes gateway restart prevention", "launchctl submit restriction", "fileread"]
timestamp: 2026-12-04T12:48:43.292903+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 6
confidence: 1
---
# Summary

Observed a read_file call returning the gateway_lifecycle_block function from terminal_tool_guards.py. This guard prevents supervised gateway processes from issuing lifecycle commands (systemctl, launchctl, hermes gateway restart/stop/uninstall) that could SIGTERM the gateway and its own subprocess, causing the service to never recover. It uses a SUPERVISED-gateway probe rather than the _HERMES_GATEWAY marker so that unsupervised imports of gateway.run can still restart the gateway.

## Facts
- Tool: read_file, path: /Users/davec/.hermes/hermes-agent/tools/terminal_tool_guards.py, offset: 561, limit: 95
- Function gateway_lifecycle_block refuses gateway lifecycle commands issued from inside the supervised gateway
- Blocks systemctl/launchctl/hermes gateway restart|stop|uninstall targeting hermes-gateway; force=True cannot bypass
- Gated on SUPERVISED-gateway probe (_is_supervised_gateway_process), not raw _HERMES_GATEWAY marker
- Returns JSON error string when blocked, else None
- launchctl submit/bootstrap restricted inside supervised gateway regardless of job label, to prevent indirect restart loops
- Calls scan_gateway_lifecycle(command, cwd=guard_cwd) with resolved command working directory

## Concepts
- gateway lifecycle guard
- supervised gateway process
- terminal tool guards
- hermes gateway restart prevention
- launchctl submit restriction

## Files
- `/Users/davec/.hermes/hermes-agent/tools/terminal_tool_guards.py`

_Importance: 6 · Confidence: 1_
