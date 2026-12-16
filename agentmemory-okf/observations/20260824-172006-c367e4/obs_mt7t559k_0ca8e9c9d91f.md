---
type: discovery
title: Skill Discovery: hermes-gateway-control
description: Documentation for restarting the Hermes gateway despite lifecycle guard restrictions
resource: agentmemory://observation/obs_mt7t559k_0ca8e9c9d91f
tags: ["lifecycle guard", "launchd KeepAlive", "PID-based kill", "launchd domain environment leak", "SIGTERM propagation", "discovery"]
timestamp: 2026-08-24T22:28:30.053446+00:00
source: agentmemory
session_id: 20260824_172006_c367e4
importance: 7
confidence: 1
---
# Summary

The user retrieved the documentation for the `hermes-gateway-control` skill. This skill provides a workaround for restarting the Hermes gateway when the lifecycle guard prevents standard restart commands from being executed within the gateway process.

## Facts
- The Hermes gateway lifecycle guard blocks commands like `hermes gateway restart` or `launchctl kickstart` to prevent the gateway from SIGTERMing its own child processes.
- The recommended restart method is killing the gateway by numeric PID (e.g., `kill $GW`), which triggers a `launchd` respawn if `KeepAlive` is enabled.
- Killing the PID will cause the current terminal command to return exit code 255 due to the gateway terminating its children.
- A known issue exists where `TERMINAL_CWD` can leak into the launchd domain, causing the terminal to land in incorrect directories.
- To fix the CWD leak, `launchctl unsetenv TERMINAL_CWD` should be used.

## Concepts
- lifecycle guard
- launchd KeepAlive
- PID-based kill
- launchd domain environment leak
- SIGTERM propagation

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`

_Importance: 7 · Confidence: 1_
