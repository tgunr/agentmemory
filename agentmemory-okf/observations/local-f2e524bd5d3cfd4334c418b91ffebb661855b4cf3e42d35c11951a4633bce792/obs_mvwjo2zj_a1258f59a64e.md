---
type: CommandRun
title: Hermes gateway logs show graceful restart and recent activity
description: tailed ~/.hermes/logs/gateway.log and errors.log via terminal
resource: agentmemory://observation/obs_mvwjo2zj_a1258f59a64e
tags: ["Hermes gateway", "graceful restart", "SIGUSR1", "launchd ExitTimeOut", "MCP shutdown", "log tailing", "commandrun"]
timestamp: 2026-10-31T15:16:56.474096+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 5
confidence: 1
---
# Summary

The agent ran a terminal command to tail the Hermes gateway and error logs. The logs reveal an email reconnection, an inbound local message about cross-platform /projects effectiveness, a lengthy AI response generation, and a graceful SIGUSR1-triggered restart that drained and stopped all adapters in 1.62s. Warnings indicate MCP shutdown exceeded 5s and the restart drain timeout is clamped by launchd's 60s ExitTimeOut to 50s. The gateway subsequently restarted and is listening on its control socket.

## Facts
- Email reconnected successfully at 2026-10-31 09:11:34
- Inbound local message at 09:32:20 requesting /projects effective everywhere (cli, tui, desktop)
- Response ready at 09:40:05: 2591 chars, 35 API calls, 464.7s duration for session agent:main:local:dm:local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
- SIGUSR1 received at 09:48:57 triggered graceful gateway restart; teardown completed in 1.62s
- Warning: MCP shutdown did not finish within 5.0s; background thread reaped at process exit
- Warning: restart_drain_timeout=180s exceeds launchd ExitTimeOut of 60s; drain clamped to 50s to avoid SIGKILL
- Gateway control socket listening at /Users/davec/.hermes/gateway.sock
- Session storage at /Users/davec/.hermes/sessions; agent max_iterations=100
- Output was truncated; errors.log content not shown in visible output

## Concepts
- Hermes gateway
- graceful restart
- SIGUSR1
- launchd ExitTimeOut
- MCP shutdown
- log tailing

## Files
- `~/.hermes/logs/gateway.log`
- `~/.hermes/logs/errors.log`

_Importance: 5 · Confidence: 1_
