---
type: FileRead
title: Read macOS bundle script (script/macos/bundle)
description: Inspect distribution bundling workflow for the Warp app
resource: agentmemory://observation/obs_mumz0ne9_0eaf6427d3a0
tags: ["macOS app bundling", "code signing", "notarization", "DMG creation", "multi-arch build", "fileread"]
timestamp: 2026-09-29T17:49:12.936556+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 4
confidence: 1
---
# Summary

The user read the macOS bundle script used to package the Warp application for distribution. The script orchestrates the full release pipeline including cargo builds, keychain-based codesigning, DMG creation, Apple notarization, and stapling, with support for both Intel and Apple Silicon targets.

## Facts
- Script located at /Users/davec/Desktop/openwarp/script/macos/bundle
- Bundles macOS desktop app or CLI for distribution via cargo, codesigning, dmg creation, notarization, and stapling
- Sets MACOSX_DEPLOYMENT_TARGET to 10.14 to support older macOS versions
- Supports Intel (x86_64-apple-darwin) and ARM (aarch64-apple-darwin) architectures
- Reads three passwords (WARP_NOTARIZATION_PASSWORD, WARP_DEVELOPER_ID_CERT_PASSWORD, WARP_CODESIGN_KEYCHAIN_PASSWORD) from GCP Secret Manager or env
- Includes cleanup functions for temporary DMG files and the codesign keychain, invoked via EXIT trap
- Output was truncated before showing full parameter parsing and implementation details

## Concepts
- macOS app bundling
- code signing
- notarization
- DMG creation
- multi-arch build

## Files
- `/Users/davec/Desktop/openwarp/script/macos/bundle`

_Importance: 4 · Confidence: 1_
