---
type: CommandRun
title: Verify Hermes Electron app.asar extraction and contents
description: mac-arm64 build, checked dist assets and statusbar marker
resource: agentmemory://observation/obs_mv2qeqve_a78ab0833f38
tags: ["Electron asar", "app bundle verification", "mac-arm64 build", "commandrun"]
timestamp: 2026-10-10T18:32:32.903549+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

Extracted the Hermes Electron app.asar archive to verify its packaged contents. Confirmed the dist/index.html shell loads, the index-C4VYjzSi.js asset exists, and the workspace-cwd statusbar marker is present in the bundle. Inode comparison shows the unpacked file is a distinct inode on the same device.

## Facts
- Extracted app.asar from release/mac-arm64/Hermes.app/Contents/Resources/app.asar to /tmp/hermes-verify-app-extract using @electron/asar
- dist/index.html contains Hermes HTML shell with theme-color #0a0a0a
- dist/assets/index-C4VYjzSi.js exists (assets: True)
- 'workspace-cwd' statusbar marker is present in the JS bundle
- app.asar (inode 875866882) and unpacked dist/index.html (inode 875867958) share device 16777234
- Command exit code 0

## Concepts
- Electron asar
- app bundle verification
- mac-arm64 build

## Files
- `release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `/tmp/hermes-verify-app-extract/dist/index.html`

_Importance: 4 · Confidence: 1_
