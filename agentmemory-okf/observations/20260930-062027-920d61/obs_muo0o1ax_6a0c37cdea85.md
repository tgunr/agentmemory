---
type: CommandRun
title: Inspect desktop app build/release artifacts and symlink
description: Check release tree, packaged asar, /Applications symlink, node_modules, dist
resource: agentmemory://observation/obs_muo0o1ax_6a0c37cdea85
tags: ["Electron packaging", "macOS app bundle", "asar archive", "commandrun"]
timestamp: 2026-09-30T11:23:09.846794+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 2
confidence: 1
---
# Summary

Inspected the desktop app's build outputs. A packaged macOS arm64 app exists in release/mac-arm64 and is symlinked into /Applications. node_modules and dist are present, indicating a built Electron app ready to run. No errors encountered.

## Facts
- Working dir: /Users/davec/.hermes/hermes-agent/apps/desktop
- release/mac-arm64/Hermes.app exists with app.asar (8,350,852 bytes)
- /Applications/Hermes.app is a symlink to release/mac-arm64/Hermes.app
- release/mac-arm64/version file present (7 bytes)
- node_modules directory exists
- dist/ directory exists with build artifacts including .hermes-product and apple-touch-icon.png

## Concepts
- Electron packaging
- macOS app bundle
- asar archive

## Files
- `release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `/Applications/Hermes.app`

_Importance: 2 · Confidence: 1_
