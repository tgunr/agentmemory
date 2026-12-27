---
type: CommandRun
title: Inspect Electron asar archive contents for Hermes desktop release
description: node @electron/asar statFile on release/mac-arm64/Hermes.app/Contents/Resources/app.asar
resource: agentmemory://observation/obs_mv2qfots_2572edba6bef
tags: ["Electron asar archive", "desktop app packaging", "integrity verification", "commandrun"]
timestamp: 2026-10-10T18:33:16.907784+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

A terminal command stat four paths inside the Hermes desktop Electron asar archive to verify packaged release assets. Two assets (index.html and one JS chunk) were found with SHA256 integrity metadata, while a second JS chunk and its sourcemap were absent from the archive, suggesting either incomplete packaging or different build output naming.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- Archive path: release/mac-arm64/Hermes.app/Contents/Resources/app.asar
- dist/index.html found: size 14326, unpacked=true, SHA256 af1a486ac40566434c96f0079a48688ead4e2b36a19a5d103a34d8fcc9daa66a
- dist/assets/index-C4VYjzSi.js found: size 3103877, unpacked=true, SHA256 0bbe88501035b9ad5b84ec9d9cc3778d88a6630638643b3d79acdcba82bcd582
- dist/assets/index-D8LKecIp.js not found in archive
- dist/assets/index-C4VYjzSi.js.map not found in archive
- Exit code 0, no error

## Concepts
- Electron asar archive
- desktop app packaging
- integrity verification

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 4 · Confidence: 1_
