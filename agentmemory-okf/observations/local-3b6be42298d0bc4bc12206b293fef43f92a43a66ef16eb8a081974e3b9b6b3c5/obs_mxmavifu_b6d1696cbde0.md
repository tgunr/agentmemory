---
type: CommandRun
title: Located hermes:api IPC handler in Electron main bundle
description: Searched electron-chunk-main-ZA7ON2GV.mjs in Hermes.app dist directory
resource: agentmemory://observation/obs_mxmavifu_b6d1696cbde0
tags: ["Electron IPC handlers", "app.asar.unpacked", "Hermes app main process", "commandrun"]
timestamp: 2026-12-13T20:32:29.466597+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

An investigation command searched the Hermes Electron app's unpacked main bundle for the hermes:api IPC handler. The handler was found at offset 773677 in electron-chunk-main-ZA7ON2GV.mjs, revealing the IPC registration pattern and handler implementation structure.

## Facts
- Command ran at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist
- Target file: electron-chunk-main-ZA7ON2GV.mjs
- Search term "hermes:api" found at byte offset 773677
- Handler registration uses F.handle("hermes:api", il(async(e,t)=>{...})) pattern
- Exit code 0, duration 138ms, no errors

## Concepts
- Electron IPC handlers
- app.asar.unpacked
- Hermes app main process

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-chunk-main-ZA7ON2GV.mjs`

_Importance: 4 · Confidence: 1_
