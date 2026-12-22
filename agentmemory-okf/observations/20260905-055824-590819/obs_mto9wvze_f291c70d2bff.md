---
type: discovery
title: Viewed hermes-gateway-control skill for lifecycle-guard restart bypass
description: skill_view input name: hermes-gateway-control
resource: agentmemory://observation/obs_mto9wvze_f291c70d2bff
tags: ["lifecycle guard", "launchd KeepAlive respawn", "TERMINAL_CWD leak", "hermes-gateway-control", "discovery"]
timestamp: 2026-09-05T11:02:17.062400+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 6
confidence: 1
---
# Summary

Viewed the hermes-gateway-control skill document, which explains that hermes gateway restart is blocked from inside the gateway by the lifecycle guard because the terminal tool runs as a gateway child and would be SIGTERMed. The permitted workaround is kill-by-numeric-PID plus launchd KeepAlive respawn, after clearing the TERMINAL_CWD launchd-domain leak with launchctl unsetenv. This matters as the supported in-gateway restart path when config changes are not reflected in the running gateway.

## Facts
- Skill name: hermes-gateway-control, version 1.0.0, author Hermes Agent, license MIT, platforms macos/linux
- Tags: hermes, gateway, restart, lifecycle-guard, terminal-cwd, launchd, mcp-reload
- The lifecycle guard (tools/terminal_tool.py → cron/lifecycle_guard.py) blocks restart/stop command shapes case-insensitively, including hermes gateway restart|stop, launchctl/systemctl/pkill name-based matches against hermes[.-]?gateway
- Allowed (not blocked): numeric-PID kill, launchctl unsetenv/getenv/list, hermes gateway list, pgrep, ps, lsof
- Restart method: capture GW via pgrep -f "ai.hermes.gateway", run launchctl unsetenv TERMINAL_CWD to clear the cwd leak, then kill "$GW"; launchd KeepAlive respawns the gateway within ThrottleInterval (~30s)
- Plist: ~/Library/LaunchAgents/ai.hermes.gateway.plist; KeepAlive must be unconditional (<true/>) for auto-respawn
- Kill returns exit 255/truncated output because the shell is a child of the gateway; verify in a fresh command after sleep 38
- Full guard regex details live in references/lifecycle-guard-details.md

## Concepts
- lifecycle guard
- launchd KeepAlive respawn
- TERMINAL_CWD leak
- hermes-gateway-control

## Files
- `tools/terminal_tool.py`
- `cron/lifecycle_guard.py`
- `references/lifecycle-guard-details.md`
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 6 · Confidence: 1_
