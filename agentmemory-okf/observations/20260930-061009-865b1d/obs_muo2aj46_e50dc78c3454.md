---
type: CommandRun
title: Inspect HermesConnection interface and connection display/label code
description: Search for connection exports and label helpers in desktop app
resource: agentmemory://observation/obs_muo2aj46_e50dc78c3454
tags: ["HermesConnection type", "connection display sorting", "cloud-to-remote resolution", "commandrun"]
timestamp: 2026-09-30T12:08:38.979661+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 3
confidence: 1
---
# Summary

Inspected the desktop app's connection type definition and display helpers. HermesConnection carries remote identity/kind metadata and a resolved mode limited to local/remote. No $connections export was found via the searched pattern, and connection-display.ts sorts by label then id.

## Facts
- HermesConnection interface defined in src/global.d.ts around lines 918-936
- HermesConnection fields: baseUrl, customWindowControls?, darwinMajor?, isFullscreen, isMaximized?, mode ('local'|'remote'), authMode ('oauth'|'token'), remoteHost?, remoteIdentity?, remoteKind ('cloud'|'ssh'|'url'), remoteHermesVersion?, nativeOverlayWidth, source ('env'|'local'|'settings'), token, wsUrl
- mode never carries 'cloud'; cloud saved-config entries resolve to 'remote' (cloud-auto-discovery Q3/Q6)
- grep for "export const $connections" returned no matches in src/store/connections.ts
- src/lib/connection-display.ts uses Intl.Collator comparing left.label/right.label then left.id/right.id

## Concepts
- HermesConnection type
- connection display sorting
- cloud-to-remote resolution

## Files
- `src/global.d.ts`
- `src/store/connections.ts`
- `src/lib/connection-display.ts`

_Importance: 3 · Confidence: 1_
