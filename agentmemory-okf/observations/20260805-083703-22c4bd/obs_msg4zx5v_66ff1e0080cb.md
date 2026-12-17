---
type: CommandRun
title: Inspect Electron app.asar and version
description: Analyzing Hermes desktop app contents and versioning
resource: agentmemory://observation/obs_msg4zx5v_66ff1e0080cb
tags: ["Electron ASAR extraction", "macOS app bundle structure", "Info.plist", "commandrun"]
timestamp: 2026-08-05T13:42:48.710652+00:00
source: agentmemory
session_id: 20260805_083703_22c4bd
importance: 5
confidence: 1
---
# Summary

The agent investigated the internal structure of the Hermes desktop application by extracting its ASAR archive. This was done to check for embedded components like a webui or server.py and to verify the application version via Info.plist.

## Facts
- ASAR file located at ~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar
- ASAR extraction to /tmp/hermes-asar-extract was successful
- CFBundleShortVersionString is 0.17.0
- CFBundleVersion is 0.17.0

## Concepts
- Electron ASAR extraction
- macOS app bundle structure
- Info.plist

## Files
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
