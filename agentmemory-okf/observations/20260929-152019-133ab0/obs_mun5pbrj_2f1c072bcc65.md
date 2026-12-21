---
type: discovery
title: Viewed hermes-gateway-control skill details
description: Skill for restarting Hermes gateway when blocked by lifecycle guard
resource: agentmemory://observation/obs_mun5pbrj_2f1c072bcc65
tags: ["lifecycle guard", "Hermes gateway restart", "launchd KeepAlive", "TERMINAL_CWD leak", "skill_view", "discovery"]
timestamp: 2026-09-29T20:56:21.965752+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-gateway-control skill, which documents how to restart the Hermes gateway from inside the gateway process when the lifecycle guard blocks normal restart commands. The skill explains that kill-by-PID is the only permitted restart-shaped action, relying on launchd KeepAlive to respawn the gateway with updated config within ~30 seconds. It also covers the TERMINAL_CWD launchd-domain leak pitfall and the guard's string-shape matching rules.

## Facts
- Skill name: hermes-gateway-control, version 1.0.0, author Hermes Agent, license MIT
- Tags: hermes, gateway, restart, lifecycle-guard, terminal-cwd, launchd, mcp-reload
- Platforms: macos, linux
- Restart method: kill-by-PID + launchd KeepAlive respawn; numeric-PID kill is the only restart-shaped action permitted from inside the gateway
- Lifecycle guard blocks: hermes gateway restart|stop, launchctl kickstart/unload/load/stop/restart/submit/bootstrap for hermes gateway, systemctl for hermes gateway, p?kill by name
- Guard does NOT block: numeric-PID kill, launchctl unsetenv/getenv/list, hermes gateway list, pgrep, ps, lsof
- TERMINAL_CWD=/Volumes/davec launchd-domain leak persists after kill-respawn and must be cleared with launchctl unsetenv TERMINAL_CWD
- Reference doc: references/lifecycle-guard-details.md contains full regex and allowed/denied shapes

## Concepts
- lifecycle guard
- Hermes gateway restart
- launchd KeepAlive
- TERMINAL_CWD leak
- skill_view

## Files
- `references/lifecycle-guard-details.md`
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`
- `tools/terminal_tool.py`
- `cron/lifecycle_guard.py`

_Importance: 5 · Confidence: 1_
