---
type: CommandRun
title: Probed Hermes gateway RPC methods for session and project behavior
description: Ran /tmp/hermes-rpc-probe2.py with Hermes venv Python; project methods succeeded, session.cwd.set was unknown.
resource: agentmemory://observation/obs_mvwjnqa9_d36532109b2a
tags: ["Hermes gateway RPC", "RPC method probing", "project workspace", "session.cwd.set", "commandrun"]
timestamp: 2026-10-31T15:16:40.014150+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 4
confidence: 1
---
# Summary

A diagnostic script exercised Hermes gateway RPC for session and project behavior. It confirmed that projects.set_active works for p_770c6748 and projects.for_cwd resolves the home project, while session.cwd.set is not a known method. This helps map available gateway operations for future integration.

## Facts
- Created and executed /tmp/hermes-rpc-probe2.py using /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/a4244baecfb147fd985df7525acc4d79/venv/bin/python.
- session.cwd.set with cwd /Users/davec and session_id bogus returned GatewayRPCError: unknown_method in 0.00s.
- projects.set_active with id p_770c6748 succeeded and returned active_id p_770c6748.
- projects.for_cwd with cwd /Users/davec succeeded in 0.04s and returned project id p_b4b1cb2e, slug home, name Home, description Home workspace (/Users/davec), and primary_path /Users/davec; output was truncated after primary_path.
- The probe used Hermes gateway client connect_gateway and asyncio.rpc calls with an 8-second timeout.

## Concepts
- Hermes gateway RPC
- RPC method probing
- project workspace
- session.cwd.set

## Files
- `/tmp/hermes-rpc-probe2.py`

_Importance: 4 · Confidence: 1_
