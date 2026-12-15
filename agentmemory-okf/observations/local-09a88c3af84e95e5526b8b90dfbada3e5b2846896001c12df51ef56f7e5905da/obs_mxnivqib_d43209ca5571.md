---
type: CommandRun
title: Inspect Desktop App Versioning
description: Checking version consistency across build artifacts and config files
resource: agentmemory://observation/obs_mxnivqib_d43209ca5571
tags: ["versioning", "macOS build artifacts", "electron-builder", "package.json", "commandrun"]
timestamp: 2026-12-14T17:04:23.027062+00:00
source: agentmemory
session_id: local-09a88c3af84e95e5526b8b90dfbada3e5b2846896001c12df51ef56f7e5905da
importance: 3
confidence: 1
---
# Summary

The user executed a composite command to verify the versioning of the Hermes desktop application. The results show that the built macOS arm64 artifact, the Info.plist, and the package.json are all currently reporting version 0.0.0.

## Facts
- The app.asar file exists in release/mac-arm64/Hermes.app/Contents/Resources/
- CFBundleShortVersionString in Info.plist is 0.0.0
- package.json defines version as 0.0.0

## Concepts
- versioning
- macOS build artifacts
- electron-builder
- package.json

## Files
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Info.plist`
- `~/.hermes/hermes-agent/apps/desktop/package.json`
- `~/.hermes/hermes-agent/apps/desktop/electron-builder.yml`

_Importance: 3 · Confidence: 1_
