---
type: CommandRun
title: Remote diagnostic inspection via SSH
description: Inspecting Hermes desktop state, plugins, and logs on remote host 192.168.88.128
resource: agentmemory://observation/obs_mwi1m2w3_0aa304706e0c
tags: ["remote diagnostics", "SSH troubleshooting", "Electron app logs", "UI preference management", "commandrun"]
timestamp: 2026-11-15T16:22:25.805214+00:00
source: agentmemory
session_id: local-e1e6499998c2ef29d74e9457a59fa7878a3c72c854a9497ca9e7d3769fa21a57
importance: 4
confidence: 1
---
# Summary

The command performed a comprehensive diagnostic sweep of the Hermes desktop environment on a remote machine. It gathered information on installed plugins, build metadata, UI configuration for the status bar, and recent error logs to assess system health.

## Facts
- Desktop plugins: only 'kilo-usage' is present in ~/.hermes/desktop-plugins/
- Build stamp contentHash: 9e77a9e57772db7734e9e8d20337882951be5694f996f5b632a8f8a4875ea52a
- UI Preferences: statusbarVisible is true; several items are set to be hidden in statusbarHidden.v2 (e.g., cache-hit-rate, context-usage, tokens-per-second)
- Logs show a backend dispatch probe timeout (10000ms) and SSH bootstrap cancellations due to Desktop quitting
- Remote Hermes Agent version: v0.22.5+2996.g088f657 (2026.9.24)

## Concepts
- remote diagnostics
- SSH troubleshooting
- Electron app logs
- UI preference management

## Files
- `~/.hermes/desktop-plugins/kilo-usage`
- `~/.hermes/desktop-build-stamp.json`
- `~/.hermes/ui-preferences.json`
- `~/.hermes/logs/desktop.log`

_Importance: 4 · Confidence: 1_
