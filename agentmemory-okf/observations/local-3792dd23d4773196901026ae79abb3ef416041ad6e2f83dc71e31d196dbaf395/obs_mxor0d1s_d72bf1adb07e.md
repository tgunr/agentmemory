---
type: CommandRun
title: Verify macOS build artifacts and codesign status
description: Inspecting WarpOss.app bundle, binary, and Metal shaders
resource: agentmemory://observation/obs_mxor0d1s_d72bf1adb07e
tags: ["macOS app bundle", "codesign", "Metal toolchain", "Mach-O arm64", "adhoc signature", "commandrun"]
timestamp: 2026-12-15T13:39:41.968639+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 5
confidence: 1
---
# Summary

The command verifies the successful creation of a macOS application bundle. It confirms the architecture is arm64, the Metal shader compilation worked, and the bundle identity is correctly set, despite having only an adhoc signature.

## Facts
- Artifacts exist: WarpOss.app and WarpOss.dmg
- Binary: target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss (Mach-O 64-bit arm64)
- Bundle ID: dev.warp.WarpOss
- Codesign: adhoc signature (TeamIdentifier not set)
- Metal shaders: shaders.metallib is present in target/debug/build
- Disk space: 19.4 GB free

## Concepts
- macOS app bundle
- codesign
- Metal toolchain
- Mach-O arm64
- adhoc signature

## Files
- `target/debug/bundle/osx/WarpOss.app`
- `target/debug/bundle/dmg/WarpOss.dmg`
- `target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss`
- `target/debug/build/warpui/9f3d6602fc0404b5/out/shaders.metallib`

_Importance: 5 · Confidence: 1_
