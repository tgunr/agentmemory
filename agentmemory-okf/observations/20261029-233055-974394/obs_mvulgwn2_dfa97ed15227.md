---
type: CommandRun
title: Located "Move to profile" string in Hermes desktop JS assets
description: SSH inspection of Hermes.app release bundle on pro.local
resource: agentmemory://observation/obs_mvulgwn2_dfa97ed15227
tags: ["Electron app bundle inspection", "asar archive vs unpacked assets", "string grep in minified JS", "macOS arm64 app distribution", "commandrun"]
timestamp: 2026-10-30T06:31:48.533696+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 5
confidence: 1
---
# Summary

An SSH command searched the Hermes macOS arm64 release bundle to locate a "Move to profile" UI string. The string exists only in the unpacked assets bundle, not inline in app.asar, which matters for patching or locating the relevant Electron frontend code. The timestamps show the app bundle was last modified Oct 30 01:31.

## Facts
- grep found "Move to profile" in app.asar.unpacked/dist/assets/actions-BqW5qcS3.js on pro.local
- grep -c "Move to profile" app.asar returned 0, indicating the string is not inline in the asar archive but only in the unpacked assets
- app.asar is 8,797,180 bytes with mtime Oct 30 01:31, owned by davec
- app.asar.unpacked/dist/assets/main-Dz-UeppY.js is 3,252,461 bytes with the same mtime and owner
- Command ran over ssh pro.local and completed with exit code 0

## Concepts
- Electron app bundle inspection
- asar archive vs unpacked assets
- string grep in minified JS
- macOS arm64 app distribution

## Files
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/actions-BqW5qcS3.js`
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/main-Dz-UeppY.js`

_Importance: 5 · Confidence: 1_
