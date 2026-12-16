---
type: CommandRun
title: Inspect macOS Entitlements and Codesign Script
description: Analyzing debug entitlements and bundle signing logic
resource: agentmemory://observation/obs_mxoqatzg_4edb78821a9e
tags: ["macOS entitlements", "codesigning", "Apple notarization", "GCP Secret Manager", "plist", "commandrun"]
timestamp: 2026-12-15T13:19:50.860468+00:00
source: agentmemory
session_id: local-3792dd23d4773196901026ae79abb3ef416041ad6e2f83dc71e31d196dbaf395
importance: 6
confidence: 1
---
# Summary

The user inspected the debug entitlements plist and the macOS bundle signing script. This reveals the security configuration for debug builds and the mechanism for managing signing credentials and retries during the build process.

## Facts
- Debug entitlements include disable-library-validation, get-task-allow, and various privacy permissions (camera, audio, location, etc.)
- Codesigning script uses three specific passwords: WARP_NOTARIZATION_PASSWORD, WARP_DEVELOPER_ID_CERT_PASSWORD, and WARP_CODESIGN_KEYCHAIN_PASSWORD
- Passwords can be sourced from GCP Secret Manager or environment variables via --read-passwords-from-env
- The script supports --nosign to skip signing and --selfsign for local debug builds
- Includes a codesign_with_retry function to handle transient Apple timestamp service failures

## Concepts
- macOS entitlements
- codesigning
- Apple notarization
- GCP Secret Manager
- plist

## Files
- `script/Debug-Entitlements.plist`
- `script/macos/bundle`

_Importance: 6 · Confidence: 1_
