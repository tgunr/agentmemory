---
type: discovery
title: hermes-gateway-control skill: restart gateway via PID kill + KeepAlive respawn
description: Skill viewed for restarting Hermes gateway blocked by lifecycle guard
resource: agentmemory://observation/obs_mt7h82fm_aff95420d9e8
tags: ["lifecycle guard", "gateway restart via PID kill", "launchd KeepAlive respawn", "TERMINAL_CWD leak", "MCP config reload", "discovery"]
timestamp: 2026-08-24T16:54:50.959065+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 7
confidence: 1
---
# Summary

Viewed the hermes-gateway-control skill, which documents how to restart the Hermes gateway from within the gateway process despite the lifecycle guard blocking restart/stop commands. The only permitted restart method is killing the gateway by numeric PID so launchd's unconditional KeepAlive respawns it. The skill also covers clearing a TERMINAL_CWD launchd-domain leak that causes the terminal cwd to land in a non-home path.

## Facts
- Skill name: hermes-gateway-control, version 1.0.0, platforms macOS/Linux
- Purpose: restart Hermes gateway when blocked by lifecycle guard from inside the gateway process
- Lifecycle guard (tools/terminal_tool.py → cron/lifecycle_guard.py) is a string-shape matcher scanning commands and referenced scripts
- Blocked (case-insensitive): hermes gateway restart|stop; launchctl kickstart|unload|load|stop|restart|submit|bootstrap ... hermes[.-]?gateway; systemctl ... hermes[.-]?gateway; p?kill ... hermes ... gateway (name-based)
- Not blocked: numeric-PID kill, launchctl unsetenv/getenv/list, hermes gateway list, pgrep, ps, lsof
- Gateway launched by launchd with KeepAlive unconditional (~/Library/LaunchAgents/ai.hermes.gateway.plist); killing PID triggers respawn within ThrottleInterval (30s)
- Restart steps: read plist to confirm KeepAlive unconditional, backup plist, capture PID via pgrep -f "ai.hermes.gateway", optionally launchctl unsetenv TERMINAL_CWD, kill by numeric PID, sleep 38, verify in fresh command
- Killing gateway SIGTERMs the terminal command shell itself; expect exit 255/truncated output; do not retry same batch
- TERMINAL_CWD=/Volumes/davec leak lives in launchd domain at login/session start; launchctl unsetenv does not persist across reboots

## Concepts
- lifecycle guard
- gateway restart via PID kill
- launchd KeepAlive respawn
- TERMINAL_CWD leak
- MCP config reload

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 7 · Confidence: 1_
