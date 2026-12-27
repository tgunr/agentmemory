---
type: CommandRun
title: Search for passiveCold occurrences across Electron source and build artifacts
description: Ran grep on source TS files, built mjs chunk, app.asar, and checked build log in desktop app directory
resource: agentmemory://observation/obs_mxmarh5w_cf412736b629
tags: ["grep", "Electron", "passiveCold", "app.asar", "built chunk", "commandrun"]
timestamp: 2026-12-13T20:29:21.188977+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

A terminal search was run to locate occurrences of "passiveCold" across Electron TypeScript source files, the built main chunk, and the packaged app.asar. The string was found only in electron/host-backend-singleton.ts with 2 matches; all other locations returned zero matches. The command exited with code 1, likely due to grep's non-zero exit when searched files contain no matches.

## Facts
- electron/host-backend-singleton.ts contains 2 occurrences of "passiveCold"
- electron/cloud-auth-errors.ts contains 0 occurrences
- electron/main.ts contains 0 occurrences
- dist/electron-chunk-main-ZA7ON2GV.mjs (798080 bytes) contains 0 occurrences
- release/mac-arm64/Hermes.app/Contents/Resources/app.asar contains 0 occurrences
- /tmp/hermes-maintenance.log was checked
- Command exit code was 1, consistent with grep returning non-zero when some files have no matches
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- Command duration: 307ms

## Concepts
- grep
- Electron
- passiveCold
- app.asar
- built chunk

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/host-backend-singleton.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/cloud-auth-errors.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-chunk-main-ZA7ON2GV.mjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `/tmp/hermes-maintenance.log`

_Importance: 3 · Confidence: 1_
