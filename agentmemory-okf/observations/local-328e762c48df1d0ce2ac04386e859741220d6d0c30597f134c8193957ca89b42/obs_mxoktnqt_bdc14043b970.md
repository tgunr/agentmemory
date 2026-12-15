---
type: discovery
title: Skill Discovery: hermes-gateway-control
description: Documentation for managing Hermes gateway lifecycle and restarts
resource: agentmemory://observation/obs_mxoktnqt_bdc14043b970
tags: ["lifecycle guard", "SIGUSR1", "in-gateway restart", "process lifecycle management", "hermes gateway", "discovery"]
timestamp: 2026-12-15T10:46:31.541761+00:00
source: agentmemory
session_id: local-328e762c48df1d0ce2ac04386e859741220d6d0c30597f134c8193957ca89b42
importance: 7
confidence: 1
---
# Summary

The agent discovered the `hermes-gateway-control` skill, which provides critical details on how to triage and restart the Hermes gateway. It explains why standard terminal commands for restarting the gateway are blocked by the internal lifecycle guard and identifies `execute_code` with `SIGUSR1` as the valid workaround.

## Facts
- The `hermes gateway restart` command fails when run from within the gateway because the lifecycle guard blocks it to prevent SIGTERM propagation.
- The lifecycle guard (in `tools/terminal_tool.py` and `cron/lifecycle_guard.py`) uses regex and PID-aware checks to block restart/stop commands.
- The recommended "escape hatch" for restarting the gateway from within itself is sending `SIGUSR1` via `os.kill()` within an `execute_code` call, as the guard only scans terminal command text, not Python's signal delivery.
- The gateway is compatible with macOS (launchd) and Linux (systemctl).

## Concepts
- lifecycle guard
- SIGUSR1
- in-gateway restart
- process lifecycle management
- hermes gateway

## Files
- `tools/terminal_tool.py`
- `cron/lifecycle_guard.py`

_Importance: 7 · Confidence: 1_
