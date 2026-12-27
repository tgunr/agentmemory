---
type: CommandRun
title: Searched Hermes Electron chunks for cold/passive state references
description: Terminal grep on app.asar.unpacked/dist bundles
resource: agentmemory://observation/obs_mxmary7c_3d37f53bc01e
tags: ["Electron app bundles", "grep search", "cold/passive state", "PassiveColdError", "hermesIpc", "commandrun"]
timestamp: 2026-12-13T20:29:43.272823+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal command searched two Electron bundle chunks for cold/passive IPC state markers. The renderer chunk contains PassiveColdError (3x), passiveCold (2x), and hermesIpc:"cold" (1x), while the main chunk contains one "Passive read: Cloud machine" reference. This indicates cold-state error handling and passive cloud detection logic exist in the Hermes desktop app bundles.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist
- electron-chunk-chunk-6SMEIHUD.mjs: 1 hermesIpc:"cold", 2 passiveCold, 3 PassiveColdError
- electron-chunk-main-ZA7ON2GV.mjs: 0 matches for hermesIpc==="cold"/hermesIpc:"cold"/"cold", 1 match for "Passive read: Cloud machine"
- Command completed in 206ms with exit code 0 and no error

## Concepts
- Electron app bundles
- grep search
- cold/passive state
- PassiveColdError
- hermesIpc

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-chunk-chunk-6SMEIHUD.mjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-chunk-main-ZA7ON2GV.mjs`

_Importance: 4 · Confidence: 1_
