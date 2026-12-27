---
type: CommandRun
title: Grep cloud-awake and not-found context in Hermes electron main chunk
description: Terminal search in electron-chunk-main-ZA7ON2GV.mjs
resource: agentmemory://observation/obs_mxmasy7f_c0eeb9d279f9
tags: ["electron main process", "cloud machine passive read guard", "filesystem error mapping ENOENT ENOTDIR", "Hermes desktop app code investigation", "commandrun"]
timestamp: 2026-12-13T20:30:29.931181+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal command searched the Hermes desktop app's unpacked electron main bundle for cloud-awake throw context and not-found error handling. The grep revealed function pU guarding passive reads of unconfirmed cloud machines, and filesystem error mapping that translates ENOENT/ENOTDIR into "not-found" errors. This indicates investigation into how the app handles cloud machine state and missing file errors in its main process.

## Facts
- Command executed in /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist
- Found function pU throwing "Passive read: Cloud machine \"${t}\" is not confirmed awake" when e?.passive is true and machine connection is not confirmed awake via xn.machines.shouldDeferRoster(c)
- Found not-found error handling mapping ENOENT/ENOTDIR to "not-found" ("No such file or folder.") and EEXIST to "exists" ("A file with that name already exists.")
- Searched for "Passive read: Cloud machine" and "\"not-found\"" strings using grep with context windows
- Command completed successfully: exit_code 0, is_error false, duration 2954ms

## Concepts
- electron main process
- cloud machine passive read guard
- filesystem error mapping ENOENT ENOTDIR
- Hermes desktop app code investigation

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-chunk-main-ZA7ON2GV.mjs`

_Importance: 5 · Confidence: 1_
