---
type: FileRead
title: Hermes gateway-control skill viewed
description: Restart Hermes gateway when blocked by lifecycle guard
resource: agentmemory://observation/obs_mu77oefu_d42f295389cb
tags: ["lifecycle guard", "launchd KeepAlive respawn", "MCP reload", "TERMINAL_CWD leak", "hermes gateway restart", "fileread"]
timestamp: 2026-09-18T17:07:19.190933+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 7
confidence: 1
---
# Summary

Loaded the hermes-gateway-control skill, which documents how to restart the Hermes gateway from within the gateway process despite the lifecycle guard blocking conventional restart commands. The only permitted restart-shaped action is a numeric-PID kill followed by launchd KeepAlive respawn, with optional clearing of a TERMINAL_CWD launchd-domain leak first.

## Facts
- Skill hermes-gateway-control loaded successfully; version 1.0.0, platforms macos/linux
- Lifecycle guard (tools/terminal_tool.py → cron/lifecycle_guard.py) blocks restart/stop commands run from inside the gateway process because the gateway SIGTERMs child processes
- Blocked shapes (case-insensitive): `hermes gateway restart|stop`, launchctl kickstart/unload/load/stop/restart/submit/bootstrap targeting hermes gateway, systemctl on hermes gateway, name-based pkill/kill
- Allowed shapes: numeric-PID kill, launchctl unsetenv/getenv/list, `hermes gateway list`, pgrep, ps, lsof
- Restart method: kill gateway by numeric PID then rely on launchd KeepAlive respawn; plist at ~/Library/LaunchAgents/ai.hermes.gateway.plist has unconditional <true/> KeepAlive
- ThrottleInterval is 30s on this host; wait sleep 38 before verifying
- Killing the gateway SIGTERMs the command shell, so the kill command returns exit 255/truncated output; do not retry the same batch
- TERMINAL_CWD=/Volumes/davec leak lives in launchd domain at login/session start; cleared via `launchctl unsetenv TERMINAL_CWD` before kill
- Full regex and allowed/denied shapes in references/lifecycle-guard-details.md

## Concepts
- lifecycle guard
- launchd KeepAlive respawn
- MCP reload
- TERMINAL_CWD leak
- hermes gateway restart

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`
- `tools/terminal_tool.py`
- `cron/lifecycle_guard.py`
- `references/lifecycle-guard-details.md`

_Importance: 7 · Confidence: 1_
