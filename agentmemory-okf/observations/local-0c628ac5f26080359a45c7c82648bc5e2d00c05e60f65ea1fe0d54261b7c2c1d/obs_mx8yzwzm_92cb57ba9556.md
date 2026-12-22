---
type: Search
title: Viewed hermes-gateway-control skill document
description: skill_view returned skill metadata and operational content for Hermes gateway triage
resource: agentmemory://observation/obs_mx8yzwzm_92cb57ba9556
tags: ["Hermes gateway lifecycle guard", "launchd KeepAlive respawn", "kill-by-PID restart", "TERMINAL_CWD leak", "MCP server reload", "search"]
timestamp: 2026-12-04T12:38:59.266337+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-gateway-control skill document via skill_view. It documents how to triage and restart a Hermes gateway from inside the gateway process, explaining that the lifecycle guard blocks restart/stop commands because the gateway would SIGTERM its own children. The only permitted restart-shaped action is killing the gateway by numeric PID so launchd respawns it via unconditional KeepAlive, with a 30s throttle interval.

## Facts
- Skill name: hermes-gateway-control, version 1.1.0, author Hermes Agent, license MIT
- Description: Triage a Hermes gateway: restart, adapters, RPC wire; platforms macos, linux
- Tags: hermes, gateway, restart, lifecycle-guard, terminal-cwd, launchd, mcp-reload, platform-health, email, imap, sigusr1, rpc, json-rpc, unknown-method, wire-skew
- Lifecycle guard blocks restart/stop commands from inside the gateway because SIGTERM propagates to child processes including the invoking command
- Blocked command shapes: hermes gateway restart|stop, launchctl kickstart/unload/load/stop/restart/submit/bootstrap ... hermes gateway, systemctl ... hermes gateway, p?kill ... hermes ... gateway
- Allowed operations: numeric-PID kill, launchctl unsetenv/getenv/list, hermes gateway list, pgrep, ps, lsof
- Restart method: kill gateway numeric PID; launchd KeepAlive unconditional respawns within ThrottleInterval (30s) via ~/Library/LaunchAgents/ai.hermes.gateway.plist
- Clear leaked cwd: launchctl unsetenv TERMINAL_CWD; full guard regex in references/lifecycle-guard-details.md

## Concepts
- Hermes gateway lifecycle guard
- launchd KeepAlive respawn
- kill-by-PID restart
- TERMINAL_CWD leak
- MCP server reload

## Files
- `references/lifecycle-guard-details.md`
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`
- `tools/terminal_tool.py`
- `cron/lifecycle_guard.py`

_Importance: 5 · Confidence: 1_
