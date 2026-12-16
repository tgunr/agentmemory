---
type: CommandRun
title: Inspect WarpOss.app Bundle and Installation
description: Checking macOS bundle structure and Info.plist
resource: agentmemory://observation/obs_mxorvpo5_a2acd4e94a31
tags: ["macOS app bundle", "Info.plist", "CFBundleDocumentTypes", "macOS deployment", "commandrun"]
timestamp: 2026-12-15T14:04:04.661088+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 4
confidence: 1
---
# Summary

The user inspected the contents of the compiled macOS application bundle to verify its structure and metadata. This included reviewing the Info.plist for supported document types and checking for existing installations in the /Applications directory.

## Facts
- The application bundle is located at target/debug/bundle/osx/WarpOss.app
- The main executable is target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss
- CFBundleDisplayName is set to "WarpOss"
- The app handles various file types including folders, terminal shell scripts, unix executables, and markdown files
- An existing "OpenWarp.app" exists in /Applications/
- A symlink "openwarp" exists on the desktop pointing to a debug binary

## Concepts
- macOS app bundle
- Info.plist
- CFBundleDocumentTypes
- macOS deployment

## Files
- `target/debug/bundle/osx/WarpOss.app/Contents/Info.plist`
- `target/debug/bundle/osx/WarpOss.app/Contents/MacOS/warp-oss`

_Importance: 4 · Confidence: 1_
