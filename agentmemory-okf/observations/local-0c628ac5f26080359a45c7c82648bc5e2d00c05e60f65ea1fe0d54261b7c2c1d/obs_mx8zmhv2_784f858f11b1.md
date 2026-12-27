---
type: Search
title: Hermes Gateway Control skill documentation viewed
description: skill_view returned hermes-gateway-control v1.1.0 restart triage guide
resource: agentmemory://observation/obs_mx8zmhv2_784f858f11b1
tags: ["Hermes gateway lifecycle guard", "launchd KeepAlive respawn", "kill-by-PID restart", "TERMINAL_CWD launchd variable", "JSON-RPC wire-skew", "search"]
timestamp: 2026-12-04T12:56:32.750748+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

The agent viewed the hermes-gateway-control skill documentation, which explains how to restart a Hermes gateway from inside the gateway process. The lifecycle guard blocks restart/stop commands, so the supported method is killing the gateway PID numerically and letting launchd respawn it via KeepAlive. The document also covers clearing a TERMINAL_CWD cwd leak and references lifecycle-guard-details.md.

## Facts
- Skill name: hermes-gateway-control, version 1.1.0, author: Hermes Agent
- Description: Triage a Hermes gateway: restart, adapters, RPC wire
- Platforms: macos, linux
- hermes gateway restart is blocked from inside the gateway by lifecycle guard (tools/terminal_tool.py → cron/lifecycle_guard.py)
- Restart method: kill gateway PID numerically; launchd KeepAlive respawns within ThrottleInterval (30s)
- Plist: ~/Library/LaunchAgents/ai.hermes.gateway.plist with unconditional KeepAlive
- TERMINAL_CWD launchd-domain variable leak can misplace terminal cwd; cleared with launchctl unsetenv TERMINAL_CWD
- Blocked shapes include hermes gateway restart/stop, launchctl kickstart on hermes gateway, pkill by name; numeric PID kill is allowed

## Concepts
- Hermes gateway lifecycle guard
- launchd KeepAlive respawn
- kill-by-PID restart
- TERMINAL_CWD launchd variable
- JSON-RPC wire-skew

## Files
- `tools/terminal_tool.py`
- `cron/lifecycle_guard.py`
- `references/lifecycle-guard-details.md`
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 5 · Confidence: 1_
