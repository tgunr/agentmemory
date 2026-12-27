---
type: CommandRun
title: Searched Hermes app bundle for hermesIpc and preload files
description: Terminal command in unpacked Electron app resources directory
resource: agentmemory://observation/obs_mxmau5qy_0734123a5d2d
tags: ["Electron preload scripts", "Electron IPC", "Electron asar archive", "commandrun"]
timestamp: 2026-12-13T20:31:26.362342+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

Investigated the Hermes desktop Electron app bundle to locate IPC usage and preload scripts. Found hermesIpc referenced in a chunked mjs file and identified two preload files, though the asar archive search yielded no preload/sandbox entries.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist
- electron-chunk-chunk-6SMEIHUD.mjs contains 'hermesIpc'
- Preload files present: electron-preload.js and preview-guest-preload.js
- asar list grep for preload/sandbox returned no matches
- Command duration 1951ms, exit code 0, no error

## Concepts
- Electron preload scripts
- Electron IPC
- Electron asar archive

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-chunk-chunk-6SMEIHUD.mjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-preload.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/preview-guest-preload.js`

_Importance: 5 · Confidence: 1_
