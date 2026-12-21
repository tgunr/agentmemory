---
type: Search
title: Found agents:roster references in desktop app source
description: Searched ~/.hermes/hermes-agent/apps/desktop for "agents:roster" across TS/CJS/MJS files
resource: agentmemory://observation/obs_mvuh7lkj_afa14ab98303
tags: ["agents:roster", "fleet-roster", "Electron main/preload", "search"]
timestamp: 2026-10-30T04:32:35.824038+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 5
confidence: 1
---
# Summary

The agent ran a recursive grep for "agents:roster" in the desktop app, excluding node_modules, and identified four locations: the fleet-roster store, Electron main and preload scripts, plus compiled/release artifacts. This establishes where roster-related agent logic lives in the codebase.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- Search pattern: agents:roster
- Matching source files: ./src/store/fleet-roster.ts, ./electron/main.ts, ./electron/preload.ts
- Build artifacts also matched: ./dist/electron-main.mjs and the mac-arm64 release app.asar unpacked copy

## Concepts
- agents:roster
- fleet-roster
- Electron main/preload

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/fleet-roster.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/preload.ts`

_Importance: 5 · Confidence: 1_
