---
type: CommandRun
title: Electron macOS arm64 package build succeeded
description: Ran npm run pack in apps/desktop and verified release output
resource: agentmemory://observation/obs_mxm5kfef_9f376c943620
tags: ["electron-builder", "macOS arm64 packaging", "Electron 44", "asar packaging", "notarization", "commandrun"]
timestamp: 2026-12-13T18:03:54.231678+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 5
confidence: 1
---
# Summary

The desktop app was packaged successfully for macOS arm64. The build completed with exit 0 and confirmed the backend readiness parser inside the packaged app.asar; code signing and notarization were not performed due to missing Apple credentials.

## Facts
- Command exited 0 after running CSC_IDENTITY_AUTO_DISCOVERY=false npm run pack in /Users/davec/.hermes/hermes-agent/apps/desktop, logging to /tmp/hermes-pack-1.0.3.log.
- electron-builder 27.0.0-alpha.6 built Darwin arm64 with Electron 44.10.2, using a custom unpacked Electron distribution at build/packager/darwin-arm64/electron and appOutDir release/mac-arm64.
- Packaging removed the stale unpacked directory release/mac-arm64 before staging, copied Electron.app, and an after-pack hook verified the backend readiness parser in release/mac-arm64/Hermes.app/Contents/Resources/app.asar.
- Notarization was skipped because APPLE_API_KEY, APPLE_API_KEY_ID, and APPLE_API_ISSUER were not fully configured.
- Tool duration was 13195 ms.

## Concepts
- electron-builder
- macOS arm64 packaging
- Electron 44
- asar packaging
- notarization

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron-builder.config.cjs`
- `/tmp/hermes-pack-1.0.3.log`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 5 · Confidence: 1_
