---
type: CommandRun
title: Inspected Hermes gateway plists and logs
description: Terminal command listing LaunchAgents, .hermes state files, and recent gateway logs
resource: agentmemory://observation/obs_mtf2jiji_133fae08037c
tags: ["LaunchAgent plist", "Hermes gateway logs", "macOS launchd", "commandrun"]
timestamp: 2026-08-30T00:26:00.217276+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 3
confidence: 1
---
# Summary

Ran a discovery command to locate Hermes gateway configuration and logs on a macOS system. Found multiple LaunchAgent plists for the gateway and related services, plus gateway state files and large log files in ~/.hermes/logs. The gateway.log is ~396KB and gateway.error.log is ~37MB, both from Aug 29. The system log query returned no matching tui_gateway process entries in the last 5 minutes.

## Facts
- LaunchAgents found: ai.hermes.gateway.plist (1170 bytes), ai.hermes.gateway-ollama.plist (2793 bytes), ai.hermes.webui-watchdog.plist, ai.hermes.webui.plist, com.davec.hermes.gitautocommit.plist
- Gateway files in ~/.hermes: gateway.pid, gateway-starts.log, gateway.lock, gateway_state.json, tui-theme-boot.json, gateway.log (396797 bytes), gateway.error.log (37605806 bytes)
- State files include gateway.loop-tick socket, gateway.heartbeat, gateway.lifecycle.json
- mcp-stderr.log is 381715670 bytes, errors.log is 1087532 bytes, both dated Aug 29
- log show predicate for tui_gateway returned only a header row with no visible entries
- User account is davec on macOS

## Concepts
- LaunchAgent plist
- Hermes gateway logs
- macOS launchd

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`
- `~/Library/LaunchAgents/ai.hermes.gateway-ollama.plist`
- `~/.hermes/logs/gateway.log`
- `~/.hermes/logs/gateway.error.log`

_Importance: 3 · Confidence: 1_
