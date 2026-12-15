---
type: discovery
title: Hermes Gateway Control Skill Documentation
description: Details on gateway triage, restart limitations, and lifecycle guard
resource: agentmemory://observation/obs_mxnsf86j_2a2c6d4fa10c
tags: ["lifecycle guard", "SIGUSR1", "drain-aware restart", "launchd domain", "hermes-gateway-control", "discovery"]
timestamp: 2026-12-14T21:31:28.939321+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 7
confidence: 1
---
# Summary

Discovered the documentation for the `hermes-gateway-control` skill. It explains why standard restart commands are blocked by the lifecycle guard and provides the specific escape hatch (using `os.kill` in Python) to perform an in-gateway restart.

## Facts
- The `hermes gateway restart` command fails when run from within the gateway process because the terminal tool is a child of the gateway.
- The `lifecycle_guard.py` blocks terminal commands that attempt to restart or stop the gateway via regex or PID-matching.
- To restart the gateway from within itself, one must use `os.kill(pid, signal.SIGUSR1)` via `execute_code` to bypass the terminal text scanner.
- The gateway uses `SIGUSR1` for a drain-aware restart which is then respawned by `launchd`.
- The `TERMINAL_CWD` variable can leak from `launchd` domains, causing unexpected working directories.

## Concepts
- lifecycle guard
- SIGUSR1
- drain-aware restart
- launchd domain
- hermes-gateway-control

## Files
- `tools/terminal_tool.py`
- `cron/lifecycle_guard.py`

_Importance: 7 · Confidence: 1_
