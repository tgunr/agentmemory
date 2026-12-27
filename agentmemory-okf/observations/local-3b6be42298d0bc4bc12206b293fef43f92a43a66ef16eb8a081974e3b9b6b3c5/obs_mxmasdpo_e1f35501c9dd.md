---
type: CommandRun
title: IPC cold-start guard search in Hermes Electron app
description: Searched preload and main chunks for hermesIpc cold/not-found patterns and passive read guard
resource: agentmemory://observation/obs_mxmasdpo_e1f35501c9dd
tags: ["Electron IPC cold start guard", "preload script hermesIpc", "passive read detection", "commandrun"]
timestamp: 2026-12-13T20:30:03.372699+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal command searched the Hermes Electron app's unpacked distribution files for IPC cold-start handling patterns. It identified electron-chunk-chunk-6SMEIHUD.mjs as containing hermesIpc references and found a single "Passive read:" occurrence in the main process chunk, suggesting investigation into cold-start IPC guards and passive read detection.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist
- electron-chunk-chunk-6SMEIHUD.mjs contains hermesIpc references
- electron-chunk-main-ZA7ON2GV.mjs has 1 occurrence of "Passive read:"
- Command exit code was 0, duration 407ms, no errors

## Concepts
- Electron IPC cold start guard
- preload script hermesIpc
- passive read detection

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-chunk-chunk-6SMEIHUD.mjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-chunk-main-ZA7ON2GV.mjs`

_Importance: 5 · Confidence: 1_
