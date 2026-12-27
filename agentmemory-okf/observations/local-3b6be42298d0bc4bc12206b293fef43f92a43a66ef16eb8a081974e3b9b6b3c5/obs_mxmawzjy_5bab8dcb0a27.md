---
type: CommandRun
title: Inspect macOS app bundle for Hermes.app
description: Verified bundle identifier, code signature, and entitlements
resource: agentmemory://observation/obs_mxmawzjy_5bab8dcb0a27
tags: ["macOS app bundle", "code signing", "Electron app", "CFBundleIdentifier", "entitlements", "commandrun"]
timestamp: 2026-12-13T20:33:38.302501+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Hermes.app macOS bundle structure, confirming the bundle identifier as com.nousresearch.hermes. The app has standard Electron app bundle contents but no code signature directory or entitlements, and no packaging process was running. This indicates an unsigned, locally built Electron application.

## Facts
- Bundle path: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- CFBundleIdentifier: com.nousresearch.hermes
- Contents include: Frameworks, Info.plist, MacOS, Resources, PkgInfo
- No _CodeSignature directory present
- No code signing entitlements found
- No electron-builder or npm pack process running
- Command exit code: 0, duration: 445ms

## Concepts
- macOS app bundle
- code signing
- Electron app
- CFBundleIdentifier
- entitlements

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Info.plist`

_Importance: 4 · Confidence: 1_
