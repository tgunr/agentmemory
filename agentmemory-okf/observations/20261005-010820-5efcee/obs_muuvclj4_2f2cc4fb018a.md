---
type: CommandRun
title: Verify mac-arm64 Hermes.app release bundle contents
description: Post-tool terminal inspection of desktop release artifacts
resource: agentmemory://observation/obs_muuvclj4_2f2cc4fb018a
tags: ["macOS app bundle", "Info.plist", "CFBundleShortVersionString", "desktop app release verification", "commandrun"]
timestamp: 2026-10-05T06:28:41.342669+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 5
confidence: 1
---
# Summary

Verified the structure and metadata of the mac-arm64 Hermes.app release bundle. The bundle is minimal (96 bytes) with version 0.0.0, suggesting a placeholder or stub build rather than a production artifact. No desktop-build-stamp.json exists to provide build provenance.

## Facts
- Release directory apps/desktop/release/mac-arm64/ contains Hermes.app bundle directory and a version file
- Hermes.app bundle mtime: 2026-10-05 01:26:32, size 96 bytes
- Bundle Contents directory: _CodeSignature, Frameworks, Info.plist, MacOS, PkgInfo, Resources
- CFBundleShortVersionString from Info.plist: 0.0.0
- desktop-build-stamp.json not found via cat or maxdepth-4 find

## Concepts
- macOS app bundle
- Info.plist
- CFBundleShortVersionString
- desktop app release verification

## Files
- `apps/desktop/release/mac-arm64/Hermes.app`
- `apps/desktop/release/mac-arm64/version`
- `apps/desktop/desktop-build-stamp.json`

_Importance: 5 · Confidence: 1_
