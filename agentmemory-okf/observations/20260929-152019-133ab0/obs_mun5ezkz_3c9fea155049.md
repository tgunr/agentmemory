---
type: discovery
title: Hermes Gateway Control skill details retrieved
description: skill_view returned full restart procedure for hermes-gateway-control
resource: agentmemory://observation/obs_mun5ezkz_3c9fea155049
tags: ["lifecycle guard", "launchd KeepAlive respawn", "TERMINAL_CWD launchd-domain leak", "Hermes gateway restart", "控制生命周期守护", "discovery"]
timestamp: 2026-09-29T20:48:19.614365+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the complete content of the hermes-gateway-control skill, documenting how to restart the Hermes gateway when the lifecycle guard blocks restart commands from inside the gateway process. It explains that kill-by-PID plus launchd KeepAlive respawn is the only permitted restart-shaped action, describes the TERMINAL_CWD launchd-domain leak, and lists allowed versus blocked command shapes.

## Facts
- Skill name: hermes-gateway-control, description: Restart Hermes gateway when blocked by the lifecycle guard
- Tags: hermes, gateway, restart, lifecycle-guard, terminal-cwd, launchd, mcp-reload
- Platforms: macOS, linux; version 1.0.0; author: Hermes Agent
- Restart method: kill-by-PID + launchd KeepAlive respawn (ThrottleInterval=30s); kickstart/unload/stop shapes are blocked by lifecycle guard
- TERMINAL_CWD=/Volumes/davec leak lives in launchd domain and persists across kill-respawn; fix via launchctl unsetenv TERMINAL_CWD
- Guard blocks case-insensitive shapes: hermes gateway restart|stop, launchctl kickstart/unload/load/stop/restart/submit/bootstrap ... hermes[.-]?gateway, systemctl ... hermes[.-]?gateway, p?kill ... hermes ... gateway
- Allowed: numeric-PID kill, launchctl unsetenv/getenv/list, hermes gateway list, pgrep, ps, lsof
- Full regex details live in references/lifecycle-guard-details.md

## Concepts
- lifecycle guard
- launchd KeepAlive respawn
- TERMINAL_CWD launchd-domain leak
- Hermes gateway restart
- 控制生命周期守护

## Files
- `references/lifecycle-guard-details.md`
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`
- `tools/terminal_tool.py`
- `cron/lifecycle_guard.py`

_Importance: 5 · Confidence: 1_
