---
type: CommandRun
title: Located running Hermes.app and its open app.asar
description: Diagnostic shell script to identify which Hermes installation is active
resource: agentmemory://observation/obs_mtd69vfk_3125279cda08
tags: ["Electron app.asar", "Hermes desktop app", "macOS process investigation", "lsof file descriptors", "commandrun"]
timestamp: 2026-08-28T16:34:56.474738+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

Ran a diagnostic terminal script to check for multiple Hermes.app installs, identify the live non-ssh Hermes process, and determine which app.asar the running main process has open. Found /Applications/Hermes.app, main PID 56977, and confirmed the active app.asar path under ~/.hermes/hermes-agent. This matters for debugging which Electron bundle is actually executing.

## Facts
- /Applications/Hermes.app exists
- Live main Hermes process PID is 56977 (user davec)
- Process has app.asar open at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar
- Command exit code was 0 with no errors

## Concepts
- Electron app.asar
- Hermes desktop app
- macOS process investigation
- lsof file descriptors

## Files
- `/Applications/Hermes.app`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 4 · Confidence: 1_
