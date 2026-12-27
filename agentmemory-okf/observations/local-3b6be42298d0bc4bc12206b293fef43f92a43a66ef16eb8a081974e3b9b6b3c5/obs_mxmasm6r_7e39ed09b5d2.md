---
type: CommandRun
title: Searched Hermes app bundle for not-found and cold error handling
description: Terminal grep over .mjs chunks in Hermes.app dist directory
resource: agentmemory://observation/obs_mxmasm6r_7e39ed09b5d2
tags: ["Electron app bundle", "not-found error handling", "PassiveColdError", "cold error handling", "commandrun"]
timestamp: 2026-12-13T20:30:14.355306+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

A terminal command searched the Hermes Electron app's unpacked dist files for references to "not-found" and "cold" error handling patterns. It found three chunks mentioning "not-found" but found no unwrap logic via hermesIpc comparisons and no references to cold, isPassiveColdError, or PassiveColdError, suggesting this error-handling path is not implemented in the searched chunks.

## Facts
- Three .mjs files mention "not-found": electron-chunk-chunk-6SMEIHUD.mjs, electron-chunk-chunk-ZUXO7ZCR.mjs, electron-chunk-main-ZA7ON2GV.mjs
- No matches for pattern 'hermesIpc==="[a-z-]*"' (unwrap logic) in any of the files
- Zero occurrences of 'cold' in electron-chunk-main-ZA7ON2GV.mjs
- No matches for 'isPassiveColdError' or 'PassiveColdError'
- Command exit code was 0 with no error

## Concepts
- Electron app bundle
- not-found error handling
- PassiveColdError
- cold error handling

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-chunk-main-ZA7ON2GV.mjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-chunk-chunk-6SMEIHUD.mjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-chunk-chunk-ZUXO7ZCR.mjs`

_Importance: 3 · Confidence: 1_
