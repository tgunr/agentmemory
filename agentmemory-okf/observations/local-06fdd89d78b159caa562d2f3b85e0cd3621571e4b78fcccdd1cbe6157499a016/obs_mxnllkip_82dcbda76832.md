---
type: CommandRun
title: Check system GUI and Hermes desktop help
description: Verifying environment readiness and inspecting Hermes CLI
resource: agentmemory://observation/obs_mxnllkip_82dcbda76832
tags: ["Electron desktop app", "gateway restart", "code signing identity", "mixed sys.modules", "commandrun"]
timestamp: 2026-12-14T18:20:27.553511+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 3
confidence: 1
---
# Summary

The user ran a diagnostic command to check for a valid GUI domain and inspect the `hermes desktop` help menu. The output revealed a potential stale state due to an incomplete update process requiring a gateway restart.

## Facts
- GUI domain is available (GUI_DOMAIN_OK).
- A warning indicates a previous `hermes update` occurred without restarting gateways, potentially causing mixed module versions.
- The command `hermes gateway restart` or `hermes update` is recommended to resolve the warning.
- `hermes desktop` is an Electron-based application for launching the Hermes desktop app with various build and identity flags.

## Concepts
- Electron desktop app
- gateway restart
- code signing identity
- mixed sys.modules

## Files
- `/dev/console`

_Importance: 3 · Confidence: 1_
