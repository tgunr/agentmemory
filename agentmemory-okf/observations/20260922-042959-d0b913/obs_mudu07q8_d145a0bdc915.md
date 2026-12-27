---
type: FileRead
title: Warp macOS bundle ID and binary name configuration
description: Read /tmp/hermes-bundle-probe.txt containing grep results for openwarp bundling config
resource: agentmemory://observation/obs_mudu07q8_d145a0bdc915
tags: ["macOS app bundling", "bundle identifier", "Info.plist", "Cargo.toml binary targets", "Warp release channels", "fileread"]
timestamp: 2026-09-23T08:18:58.972658+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

The file reveals macOS bundling configuration for the Warp terminal app, showing how release channels map to bundle identifiers and binary names across script/macos/bundle and app/Cargo.toml. This information matters for understanding how different Warp channel builds are signed, identified, and packaged on macOS.

## Facts
- BUNDLE_ID values found: dev.warp.Warp-Local, dev.warp.Warp-Dev, dev.warp.Warp-Preview, dev.warp.Warp-Stable, dev.warp.WarpOss
- WARP_BIN is set to "warp-oss" in script/macos/bundle
- app/Cargo.toml defines binaries: warp, warp-oss, integration, stable, dev, preview
- Cargo.toml package identifiers include dev.warp.WarpOss, dev.warp.Warp-Stable, dev.warp.Warp-Preview
- plutil commands insert SMAuthorizedClients, MainAppBundleIdentifier, and CFBundleIdentifier into Info.plist files for the app and Dock Tile plugin

## Concepts
- macOS app bundling
- bundle identifier
- Info.plist
- Cargo.toml binary targets
- Warp release channels

## Files
- `/tmp/hermes-bundle-probe.txt`

_Importance: 5 · Confidence: 1_
