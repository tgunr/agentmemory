---
type: CommandRun
title: Inspect running Hermes.app process and its app.asar
description: Verify which Hermes binary is running and whether its asar contains debug strings
resource: agentmemory://observation/obs_mtd8r9fb_db78f0416b9b
tags: ["Electron app.asar", "asar archive extraction", "Hermes desktop app bundle", "commandrun"]
timestamp: 2026-08-28T17:44:26.997212+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A diagnostic command checked whether the running Hermes Electron app (PID 27843) loads an app.asar containing debug markers. It confirmed the process runs from the release mac-arm64 bundle and has app.asar open, but the asar extraction step failed, leaving it unknown whether the running bundle includes the debug strings.

## Facts
- Hermes.app binary is running at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes with PID 27843
- The process has app.asar open at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar
- The process also has app.asar.unpacked/dist/node_modules/node-pty/prebuilds/darwin-arm64/pty.node open
- asar extract of the running app.asar failed (output "extract-failed"), so debug strings TEST-SWITCHER-BUTTON, GW-MOUNT-HERE, NESTED-PLACEHOLDER could not be verified in the running bundle

## Concepts
- Electron app.asar
- asar archive extraction
- Hermes desktop app bundle

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `/tmp/hb-running`

_Importance: 4 · Confidence: 1_
