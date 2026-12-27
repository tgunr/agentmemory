---
type: Search
title: Found moveToProfile references in Hermes desktop JS assets
description: SSH grep on pro.local release build and local Hermes.app assets
resource: agentmemory://observation/obs_mvulgqgu_5e4240554672
tags: ["grep search", "MoveToProfileItems", "Hermes desktop app", "app.asar.unpacked assets", "search"]
timestamp: 2026-10-30T06:31:40.534476+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

Searched for MoveToProfileItems/moveToProfile references across the release directory and the unpacked Hermes desktop app ASAR assets. Found 984 occurrences in release/ and identified two specific JavaScript bundles containing the moveToProfile symbol, indicating where profile-move logic lives in the built desktop application.

## Facts
- grep -c "MoveToProfileItems" release/ returned 984 matches
- Two JS asset files contain "moveToProfile": actions-BqW5qcS3.js and main-Dz-UeppY.js
- Asset path: ~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/

## Concepts
- grep search
- MoveToProfileItems
- Hermes desktop app
- app.asar.unpacked assets

## Files
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/actions-BqW5qcS3.js`
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets/main-Dz-UeppY.js`

_Importance: 4 · Confidence: 1_
