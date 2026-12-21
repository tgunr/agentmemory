---
type: discovery
title: Hermes macOS app structure and Electron main entry located
description: Explored /Applications/Hermes.app/Contents to find backend launch references
resource: agentmemory://observation/obs_mt5iqk6i_5faee2c902c0
tags: ["Electron app.asar.unpacked structure", "Hermes desktop backend binary discovery", "discovery"]
timestamp: 2026-08-23T08:01:41.023841+00:00
source: agentmemory
session_id: 20260823_020743_79cb6a
importance: 5
confidence: 1
---
# Summary

Explored the Hermes desktop app bundle on macOS to locate the Electron main process and backend launch logic. The app uses an unpacked asar archive with electron-main.mjs as the entry point, which contains references to the hermes binary candidate paths and reserved remote profile names. This establishes where the desktop frontend connects to and launches the hermes backend agent.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents
- Top-level Contents: _CodeSignature, Frameworks, Info.plist, MacOS, PkgInfo, Resources
- Electron main entry: ./Resources/app.asar.unpacked/dist/electron-main.mjs
- electron-main.mjs references hermes backend paths: ~/.local/bin/hermes, /usr/local/bin/hermes, ~/.hermes/hermes-agent/venv/bin/hermes
- RESERVED_REMOTE_PROFILES set includes "hermes", "test", "tmp", "root", "sudo" at line 2597

## Concepts
- Electron app.asar.unpacked structure
- Hermes desktop backend binary discovery

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/electron-main.mjs`

_Importance: 5 · Confidence: 1_
