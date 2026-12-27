---
type: CommandRun
title: Searched Hermes Electron code for passive cold error patterns
description: Ran python regex over electron-chunk-chunk-6SMEIHUD.mjs in Hermes.app bundle
resource: agentmemory://observation/obs_mxmaulvq_3d470455dfaa
tags: ["Electron IPC", "PassiveColdError", "cold backend", "Hermes app", "commandrun"]
timestamp: 2026-12-13T20:31:47.270573+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal command used Python regex to locate cold-backend error handling symbols in a minified Electron chunk of the Hermes desktop app. The search confirmed PassiveColdError, isPassiveColdError, and assertNotPassiveSpawn exist in the bundle, relevant to IPC warm/backend selection logic.

## Facts
- Command searched for patterns: PassiveColdError, passiveCold, ipcCold, Passive read:
- Target file: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-chunk-chunk-6SMEIHUD.mjs
- Found PassiveColdError class extending Error with passiveCold=!0 and name="PassiveColdError"
- Found isPassiveColdError function checking instanceof xe or passiveCold===true or message starting with "Passive read:"
- Found assertNotPassiveSpawn throwing `Passive read: no warm backend for "${t}"`
- Tool call succeeded with status ok, duration 141ms

## Concepts
- Electron IPC
- PassiveColdError
- cold backend
- Hermes app

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-chunk-chunk-6SMEIHUD.mjs`

_Importance: 5 · Confidence: 1_
