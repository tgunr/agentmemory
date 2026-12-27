---
type: FileRead
title: macOS bundle script read for app distribution
description: First 80 lines of /Users/davec/Work/openwarp/script/macos/bundle (1102 lines total)
resource: agentmemory://observation/obs_mudv38sc_d6beb33ba023
tags: ["macOS code signing", "Apple notarization", "cargo-bundle", "DMG creation via hdiutil", "GCP Secret Manager", "fileread"]
timestamp: 2026-09-23T08:49:19.929953+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

Read the first 80 lines of a macOS bundle script used to package the Warp application for distribution. The script outlines build, codesigning, DMG creation, notarization polling, and stapling steps, with secrets sourced from GCP Secret Manager. It is truncated, so the remaining 1022 lines were not observed.

## Facts
- File path: /Users/davec/Work/openwarp/script/macos/bundle
- Total lines: 1102, file size: 43618 bytes, truncated at line 80
- Script bundles desktop app or CLI using cargo, keychain, codesign, hdiutil DMG creation, and Apple notarization
- Three passwords from GCP Secret Manager: WARP_NOTARIZATION_PASSWORD, WARP_DEVELOPER_ID_CERT_PASSWORD, WARP_CODESIGN_KEYCHAIN_PASSWORD
- MACOSX_DEPLOYMENT_TARGET exported as 10.14
- Defines INTEL_ARCH, INTEL_TARGET, ARM_ARCH, ARM_TARGET, DEFAULT_ARCH constants
- Referenced docs: cargo-bundle, Lazarus code signing/notarization wiki, Apple Developer ID

## Concepts
- macOS code signing
- Apple notarization
- cargo-bundle
- DMG creation via hdiutil
- GCP Secret Manager

## Files
- `/Users/davec/Work/openwarp/script/macos/bundle`

_Importance: 5 · Confidence: 1_
