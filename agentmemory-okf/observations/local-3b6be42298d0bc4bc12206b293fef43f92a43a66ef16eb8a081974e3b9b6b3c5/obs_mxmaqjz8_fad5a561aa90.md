---
type: CommandRun
title: Inspected Hermes macOS release build artifacts
description: Listed release directory and Hermes.app bundle contents
resource: agentmemory://observation/obs_mxmaqjz8_fad5a561aa90
tags: ["macOS app bundle", "Electron app.asar", "release build artifacts", "デスクトップアプリ", "commandrun"]
timestamp: 2026-12-13T20:28:38.180834+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

Explored the Hermes desktop app release directory to inspect built macOS artifacts. Confirmed the presence of DMG and ZIP distribution files, the signed app bundle structure, the Hermes executable, app.asar archive, and unpacked renderer assets. This verifies the release build output structure for the mac-arm64 target.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop/release/
- Build artifacts present: Hermes-0.0.0-mac-arm64.dmg (~157MB), .zip (~151MB), and .blockmap files
- mac-arm64/Hermes.app bundle exists; executable at Contents/MacOS/Hermes is 33968 bytes
- Total app bundle size is 356M
- app.asar located at Contents/Resources/app.asar (188952 bytes)
- Unpacked assets exist under Contents/Resources/app.asar.unpacked/dist/assets with JS files
- Command completed successfully with exit code 0

## Concepts
- macOS app bundle
- Electron app.asar
- release build artifacts
- デスクトップアプリ

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 3 · Confidence: 1_
