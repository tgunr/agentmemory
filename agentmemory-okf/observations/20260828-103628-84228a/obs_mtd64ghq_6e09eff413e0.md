---
type: CommandRun
title: Kill Hermes, swap app.asar, re-sign (no-op swap)
description: Terminal: process kill + asar replacement attempt + ad-hoc resign
resource: agentmemory://observation/obs_mtd64ghq_6e09eff413e0
tags: ["Electron app.asar swap", "macOS ad-hoc codesign", "process management", "commandrun"]
timestamp: 2026-08-28T16:30:43.835961+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 4
confidence: 1
---
# Summary

Killed the running main Hermes process (PID 45192), backed up the existing app.asar, and attempted to replace it with the newly built asar. The copy reported source and destination identical, meaning the swap was effectively a no-op and no new content was installed. The app was then ad-hoc re-signed and quarantine cleared, so it should launch normally with unchanged asar content.

## Facts
- Main Hermes process PID 45192 killed successfully; no leftover main processes after 2s wait
- Backup created at /Applications/Hermes.app/Contents/Resources/app.asar.bak-1787934642
- cp of new asar failed: source and destination are identical, so no actual swap occurred
- App re-signed ad-hoc successfully; quarantine attribute cleared
- NEW path: ~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar
- OLD path: /Applications/Hermes.app/Contents/Resources/app.asar

## Concepts
- Electron app.asar swap
- macOS ad-hoc codesign
- process management

## Files
- `/Applications/Hermes.app/Contents/Resources/app.asar`
- `/Applications/Hermes.app/Contents/Resources/app.asar.bak-1787934642`

_Importance: 4 · Confidence: 1_
