---
type: CommandRun
title: Checked listening sockets and Hermes gateway launchd config
description: Diagnostic inspection of local network sockets and gateway service environment
resource: agentmemory://observation/obs_mtlodrmh_1f377698ba57
tags: ["socket inspection", "launchd service", "Hermes gateway", "process diagnostics", "commandrun"]
timestamp: 2026-09-03T15:24:00.662652+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

Inspected all listening TCP and Unix sockets plus the Hermes gateway launchd plist environment variables. The gateway process (PID 65659) is active with its socket at ~/.hermes/gateway.sock. Notably, one process (PID 17618) binds port 8787 on all interfaces rather than localhost, which may warrant review. The launchd plist was only partially displayed.

## Facts
- Hermes gateway running as PID 65659 (python3.1) with unix socket at /Users/davec/.hermes/gateway.sock
- Gateway loop-tick socket exists at /Users/davec/.hermes/state/gateway.loop-tick.65659.sock
- Multiple python3.1 processes listening on localhost: 54328, 54329, 54424, 5001, 8787, 49447, 54530
- PID 17618 listens on *:8787 (all interfaces), unlike others bound to 127.0.0.1
- Launchd plist exists at ~/Library/LaunchAgents/ai.hermes.gateway.plist with EnvironmentVariables including PATH
- SSH unix sockets present under /var/folders/.../hermes-ssh/ and /Users/davec/.hermes/desktop-ssh/

## Concepts
- socket inspection
- launchd service
- Hermes gateway
- process diagnostics

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 5 · Confidence: 1_
