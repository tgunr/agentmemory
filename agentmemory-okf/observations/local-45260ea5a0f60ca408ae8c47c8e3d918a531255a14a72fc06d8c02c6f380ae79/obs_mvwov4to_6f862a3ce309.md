---
type: Search
title: hermes-gateway-control skill details retrieved
description: Viewed skill for internal gateway restart and adapter triage
resource: agentmemory://observation/obs_mvwov4to_6f862a3ce309
tags: ["Hermes gateway control", "lifecycle guard", "launchd KeepAlive respawn", "SIGUSR1 drain restart", "TERMINAL_CWD launchd-domain leak", "search"]
timestamp: 2026-10-31T17:42:23.525549+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-gateway-control skill, which documents how to restart the Hermes gateway from inside the gateway process when the normal restart command is blocked by the lifecycle guard. The only permitted internal restart path is killing the gateway's numeric PID so launchd respawns it via unconditional KeepAlive, optionally clearing the TERMINAL_CWD launchd-domain leak first.

## Facts
- Skill name: hermes-gateway-control, version 1.1.0, author Hermes Agent, license MIT
- Purpose: restart gateway from inside itself or triage down adapter using SIGUSR1 drain restart
- Lifecycle guard blocks hermes gateway restart/stop, launchctl kickstart/unload/load/stop/restart/submit/bootstrap, systemctl, and name-based pkill/kill for hermes gateway
- Guard permits numeric-PID kill, launchctl unsetenv/getenv/list, hermes gateway list, pgrep, ps, lsof
- Restart method: kill gateway PID so launchd KeepAlive respawns it within ThrottleInterval (30s on this host)
- Plist path: ~/Library/LaunchAgents/ai.hermes.gateway.plist; verify KeepAlive is unconditional <true/>
- TERMINAL_CWD launchd-domain leak can be cleared with launchctl unsetenv TERMINAL_CWD
- Full regex and allowed/denied shapes in references/lifecycle-guard-details.md

## Concepts
- Hermes gateway control
- lifecycle guard
- launchd KeepAlive respawn
- SIGUSR1 drain restart
- TERMINAL_CWD launchd-domain leak

## Files
- `references/lifecycle-guard-details.md`
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`
- `tools/terminal_tool.py`
- `cron/lifecycle_guard.py`
- `profiles/<name>/config.yaml`

_Importance: 5 · Confidence: 1_
