---
type: CommandRun
title: Investigate Google Keystone and Gateway Restarts
description: Checking launch agents, updater presence, and gateway SIGUSR1 logs
resource: agentmemory://observation/obs_mxolbpuf_df89f709c04c
tags: ["launchd", "launchctl", "SIGUSR1 signal", "graceful restart", "Google Keystone", "commandrun"]
timestamp: 2026-12-15T11:00:34.071581+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 4
confidence: 1
---
# Summary

The user ran a diagnostic command to check the status of Google's update mechanisms and investigate recent gateway restart events. The results show that while Keystone plists exist, they aren't loaded in launchctl, and the gateway has recently undergone several graceful restarts via SIGUSR1 signals.

## Facts
- Google Keystone launch agents exist at ~/Library/LaunchAgents/ but are not currently in launchctl list.
- GoogleSoftwareUpdate bundles and directories are present in /Library/Google/ and ~/Library/Google/.
- The gateway log shows three instances of SIGUSR1 being received for graceful restarts on 2026-12-13 and 2026-12-15.
- Temporary scripts /tmp/reload-launchagents.sh and /tmp/verify-gateway-restart.py are missing.

## Concepts
- launchd
- launchctl
- SIGUSR1 signal
- graceful restart
- Google Keystone

## Files
- `~/Library/LaunchAgents/com.google.keystone.agent.plist`
- `~/Library/LaunchAgents/com.google.keystone.xpcservice.plist`
- `~/.hermes/logs/gateway.log`
- `/Library/Google/GoogleSoftwareUpdate/GoogleSoftwareUpdate.bundle`

_Importance: 4 · Confidence: 1_
