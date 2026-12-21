---
type: discovery
title: Lifecycle guard details for hermes-gateway-control
description: Skill view output from references/lifecycle-guard-details.md
resource: agentmemory://observation/obs_mx8zmhv3_2a395945f6c2
tags: ["lifecycle guard regex", "launchd plist KeepAlive", "launchctl unsetenv TERMINAL_CWD", "lsof device mount detection", "hermes-gateway-control", "discovery"]
timestamp: 2026-12-04T12:56:32.751188+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the lifecycle guard documentation for hermes-gateway-control, including the exact regex pattern used by cron/lifecycle_guard.py, launchd plist anatomy, device-number cheat sheet for detecting Samba mount leaks, and a verified command batch for clearing the TERMINAL_CWD leak and restarting the gateway. This matters because it documents how to safely stop/restart the hermes gateway without triggering guard blocks or leaving environment leaks.

## Facts
- Guard regex _GATEWAY_LIFECYCLE_PATTERN blocks hermes gateway restart|stop, launchctl kickstart/unload/load/stop/restart/submit/bootstrap with hermes-gateway label, systemctl restart|stop|start with hermes-gateway, and pkill with hermes/gateway in any order
- hermes gateway start is NOT blocked; launchctl submit/bootstrap are blocked label-independently as persistent KeepAlive jobs
- launchd plist at ~/Library/LaunchAgents/ai.hermes.gateway.plist has Label ai.hermes.gateway, ProgramArguments runs python -m hermes_cli.main gateway run --replace, KeepAlive is true (unconditional respawn)
- Plist EnvironmentVariables lacks TERMINAL_CWD; the TERMINAL_CWD leak comes from the session launchd domain, not the plist
- lsof device check: local APFS is 1,16; Samba mount is high major like 55,47; if gateway/terminal cwd device is not 1,x, the leak is active
- Proven batch: backup plist, launchctl unsetenv TERMINAL_CWD, pgrep for ai.hermes.gateway PID, kill with SIGTERM (expected exit 255/truncated), then verify in a new command

## Concepts
- lifecycle guard regex
- launchd plist KeepAlive
- launchctl unsetenv TERMINAL_CWD
- lsof device mount detection
- hermes-gateway-control

## Files
- `references/lifecycle-guard-details.md`

_Importance: 5 · Confidence: 1_
