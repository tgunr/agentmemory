---
type: discovery
title: Inspected OpenWarp.app bundle identifiers and contents
description: macOS app bundle reconnaissance via PlistBuddy and directory listing
resource: agentmemory://observation/obs_mudukju9_1f87b49da0f9
tags: ["macOS app bundle", "Info.plist", "CFBundleIdentifier", "PlistBuddy", "OpenWarp", "discovery"]
timestamp: 2026-09-23T08:34:47.788489+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

Ran PlistBuddy and ls commands against /Applications/OpenWarp.app to read its Info.plist bundle identifier and executable name, plus list MacOS and Resources directory contents. Confirmed the app identifier is dev.openwarp.OpenWarp and the main binary is warp-oss, with supporting assets like an ICNS icon and settings schema present.

## Facts
- CFBundleIdentifier: dev.openwarp.OpenWarp
- CFBundleExecutable: warp-oss
- MacOS directory contains: warp-oss, bin, bundled
- Resources directory contains: OpenWarp.icns, settings_schema.json, THIRD_PARTY_LICENSES.txt
- Command exit code: 0

## Concepts
- macOS app bundle
- Info.plist
- CFBundleIdentifier
- PlistBuddy
- OpenWarp

## Files
- `/Applications/OpenWarp.app/Contents/Info.plist`

_Importance: 3 · Confidence: 1_
