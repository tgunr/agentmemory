---
type: CommandRun
title: Searched Hermes app bundle for PassiveColdError references
description: Terminal grep in Hermes.app/Contents/Resources on macOS
resource: agentmemory://observation/obs_mxmarrvw_24ec4a53346b
tags: ["electron asar archive", "code search in app bundle", "PassiveColdError", "commandrun"]
timestamp: 2026-12-13T20:29:35.084744+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal command searched the Hermes desktop app bundle for occurrences of "PassiveColdError" and "passiveCold". The string was located in the unpacked asar chunk electron-chunk-chunk-6SMEIHUD.mjs, while the compressed app.asar binary itself contained no direct matches. This helps locate where cold-start error handling logic lives in the Hermes application code.

## Facts
- Found "PassiveColdError" in app.asar.unpacked/dist/electron-chunk-chunk-6SMEIHUD.mjs
- grep -c on app.asar binary returned 0 matches (content compressed in asar)
- npx @electron/asar list shows multiple electron-chunk-*.mjs chunks including electron-chunk-chunk-6SMEIHUD.mjs
- Command completed successfully with exit_code 0
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources

## Concepts
- electron asar archive
- code search in app bundle
- PassiveColdError

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-chunk-chunk-6SMEIHUD.mjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 5 · Confidence: 1_
