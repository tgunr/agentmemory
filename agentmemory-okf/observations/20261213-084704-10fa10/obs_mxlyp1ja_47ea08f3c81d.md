---
type: discovery
title: Verified Hermes mac-arm64 desktop build artifacts
description: Inspected app.asar contents and desktop-build-stamp.json
resource: agentmemory://observation/obs_mxlyp1ja_47ea08f3c81d
tags: ["Electron app.asar archive", "macOS arm64 application bundle", "desktop-build-stamp.json", "Hermes desktop build artifact verification", "discovery"]
timestamp: 2026-12-13T14:51:32.230154+00:00
source: agentmemory
session_id: 20261213_084704_10fa10
importance: 4
confidence: 1
---
# Summary

Verified the Hermes desktop application build output for mac-arm64 by listing the Resources directory and reading the build stamp. The app.asar archive and unpacked dist directory are present, and the build stamp confirms the artifact was built on 2026-09-24 with a specific content hash.

## Facts
- Command executed in ~/.hermes/hermes-agent/apps/desktop targeting release/mac-arm64/Hermes.app/Contents/Resources/
- app.asar exists (188,672 bytes) alongside app.asar.unpacked/dist directory
- desktop-build-stamp.json contentHash: 7c274cbea43a81c8f0701ccd79dcef24e2af5508a1c9aacacf380aa9e9bf0398
- Build metadata: sourceMode false, builtAt 2026-09-24T14:43:17.528874+00:00
- Command completed successfully with exit code 0

## Concepts
- Electron app.asar archive
- macOS arm64 application bundle
- desktop-build-stamp.json
- Hermes desktop build artifact verification

## Files
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked`
- `~/.hermes/desktop-build-stamp.json`

_Importance: 4 · Confidence: 1_
