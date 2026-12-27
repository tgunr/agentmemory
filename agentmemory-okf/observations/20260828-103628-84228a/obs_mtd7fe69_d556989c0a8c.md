---
type: CommandRun
title: Deploy and relaunch Hermes desktop app (asar swap + re-sign)
description: apps/desktop: kill old instance, swap asar, re-sign, relaunch
resource: agentmemory://observation/obs_mtd7fe69_d556989c0a8c
tags: ["Electron app deployment", "asar packaging", "ad-hoc code signing", "commandrun"]
timestamp: 2026-08-28T17:07:13.662536+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

Killed the running Hermes main process, attempted to swap the packaged asar into /Applications/Hermes.app, re-signed ad-hoc, and relaunched. The asar copy reported the two paths as identical, so no binary change was applied; the app still relaunched successfully under PID 71551.

## Facts
- Source dist (dist/assets/index-*.js) contains "ui-control-surface-background" class (gateway switcher bordered chip)
- Live main process PID 13685 killed successfully
- cp of release asar to /Applications/Hermes.app/... reported source and dest identical (not copied) — no actual swap occurred
- App re-signed ad-hoc and relaunched; new main PID 71551; LAUNCH OK

## Concepts
- Electron app deployment
- asar packaging
- ad-hoc code signing

## Files
- `apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `/Applications/Hermes.app/Contents/Resources/app.asar`

_Importance: 5 · Confidence: 1_
