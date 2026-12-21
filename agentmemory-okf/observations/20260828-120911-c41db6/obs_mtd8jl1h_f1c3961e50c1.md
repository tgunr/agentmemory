---
type: CommandRun
title: Electron app log diagnostic shows GW-DIAG spam
description: grep of /tmp/hb-electron.log for Hermes desktop app
resource: agentmemory://observation/obs_mtd8jl1h_f1c3961e50c1
tags: ["Electron app console logging", "GW-DIAG diagnostic logging", "[object Object] stringification issue", "commandrun"]
timestamp: 2026-08-28T17:38:28.796262+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A diagnostic command inspected the Hermes Electron app log and found repeated [GW-DIAG] entries logging "[object Object]" from a bundled asset, with no actual errors present. This suggests a diagnostic logging path is spamming unserialized objects to the console, which may obscure real issues and warrant fixing the log statement.

## Facts
- Command ran: sleep 5; grep GW-DIAG /tmp/hb-electron.log | tail -10; grep errors; tail -5; exit code 0
- Log file: /tmp/hb-electron.log
- Application: Hermes desktop Electron app, mac-arm64, path /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- 10 GW-DIAG lines found, all logging "[object Object]" from index-CveiU3gz.js line 350
- No errors/exceptions matched (error|cannot read|undefined is not|is not a function|throw new|invariant) after filtering noise
- GW-DIAG lines repeat rapidly across timestamps 123818-123822, indicating excessive diagnostic logging

## Concepts
- Electron app console logging
- GW-DIAG diagnostic logging
- [object Object] stringification issue

## Files
- `/tmp/hb-electron.log`
- `file:///Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/index-CveiU3gz.js`

_Importance: 4 · Confidence: 1_
