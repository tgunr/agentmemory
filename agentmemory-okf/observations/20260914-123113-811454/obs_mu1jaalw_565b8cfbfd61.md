---
type: discovery
title: hermes-gateway-control skill viewed
description: Skill for restarting Hermes gateway when blocked by lifecycle guard
resource: agentmemory://observation/obs_mu1jaalw_565b8cfbfd61
tags: ["lifecycle guard", "launchd KeepAlive respawn", "hermes gateway restart", "TERMINAL_CWD launchd-domain leak", "discovery"]
timestamp: 2026-09-14T17:45:39.360394+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 4
confidence: 1
---
# Summary

The agent viewed the hermes-gateway-control skill documentation, which explains how to restart the Hermes gateway when the lifecycle guard blocks in-process restart commands. Because the terminal tool runs as a gateway child, only launchd KeepAlive respawn via numeric-PID kill is permitted from inside the gateway. The skill also documents the TERMINAL_CWD launchd-domain leak and its fix.

## Facts
- Skill name: hermes-gateway-control, version 1.0.0, author Hermes Agent, platforms macos/linux
- Tags: hermes, gateway, restart, lifecycle-guard, terminal-cwd, launchd, mcp-reload
- Gateway launched by launchd with unconditional KeepAlive at ~/Library/LaunchAgents/ai.hermes.gateway.plist; ThrottleInterval 30s
- Lifecycle guard blocks hermes gateway restart/stop, launchctl kickstart/unload/load/stop/restart/submit/bootstrap, systemctl, name-based pkill; permits numeric-PID kill, launchctl unsetenv/getenv/list, pgrep, ps, lsof
- Restart method: confirm KeepAlive, backup plist, capture GW=$(pgrep -f "ai.hermes.gateway"), launchctl unsetenv TERMINAL_CWD, kill "$GW", sleep 38, verify in fresh command
- Killing gateway SIGTERMs the calling shell — expect exit 255/truncated output; do not retry same batch
- TERMINAL_CWD=/Volumes/davec leaks into launchd domain at login/session start; fixed with launchctl unsetenv TERMINAL_CWD

## Concepts
- lifecycle guard
- launchd KeepAlive respawn
- hermes gateway restart
- TERMINAL_CWD launchd-domain leak

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`
- `references/lifecycle-guard-details.md`

_Importance: 4 · Confidence: 1_
