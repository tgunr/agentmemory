---
type: CommandRun
title: Inspect WarpLocal.app bundle structure and signature
description: Verifying macOS app bundle integrity and identifiers
resource: agentmemory://observation/obs_mun0gog4_5051b32c7bab
tags: ["macOS app bundle", "codesign", "CFBundleIdentifier", "Mach-O", "adhoc signing", "commandrun"]
timestamp: 2026-09-29T18:29:40.417270+00:00
source: agentmemory
session_id: 20260929_130141_613c62
importance: 5
confidence: 1
---
# Summary

The user inspected the generated macOS application bundle to verify its file structure, binary presence, and code signing status. The application is identified as dev.warp.Warp-Local and currently uses an adhoc signature.

## Facts
- App path: target/debug/bundle/osx/WarpLocal.app
- Binary location: target/debug/bundle/osx/WarpLocal.app/Contents/MacOS/warp
- CFBundleIdentifier: dev.warp.Warp-Local
- Architecture: arm64 (Mach-O thin)
- Code signature: adhoc (linker-signed)

## Concepts
- macOS app bundle
- codesign
- CFBundleIdentifier
- Mach-O
- adhoc signing

## Files
- `target/debug/bundle/osx/WarpLocal.app/Contents/MacOS/warp`
- `target/debug/bundle/osx/WarpLocal.app/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
