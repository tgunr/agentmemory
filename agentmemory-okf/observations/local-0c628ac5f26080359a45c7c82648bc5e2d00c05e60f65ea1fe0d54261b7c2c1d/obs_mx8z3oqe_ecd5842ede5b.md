---
type: CommandRun
title: Blocked terminal command sending USR1 signal to gateway process
description: Attempted to signal PID 25990 and verify process status
resource: agentmemory://observation/obs_mx8z3oqe_ecd5842ede5b
tags: ["gateway process", "signal handling", "process management", "commandrun"]
timestamp: 2026-12-04T12:41:55.190875+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 4
confidence: 1
---
# Summary

The terminal command attempted to send a USR1 signal to PID 25990 (likely a gateway process) and then check its status, but the system blocked it. The safety guard prevents operating on the gateway process from within itself because SIGTERM would propagate to child processes and kill the command before completion. The recommended approach is to run `hermes gateway restart` from an external shell.

## Facts
- Command was: kill -USR1 25990 && ps -p 25990 -o pid,command | cat
- Blocked by safety guard preventing restart/stop/uninstall of gateway from inside gateway process
- SIGTERM propagates to child processes, so command would be killed before completing
- Recommended alternative: run `hermes gateway restart` from a separate shell outside the running gateway

## Concepts
- gateway process
- signal handling
- process management

_Importance: 4 · Confidence: 1_
