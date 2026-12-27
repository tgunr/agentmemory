---
type: CommandRun
title: Locate MakerLook.app and inspect LaunchServices registration
description: Searched /Applications for MakerLook apps and dumped lsregister for com.atomicgeese.makerlook
resource: agentmemory://observation/obs_mw6mlmaa_790e327a8640
tags: ["macOS LaunchServices", "lsregister", "bundle identifier", "URL scheme", "app sandbox", "commandrun"]
timestamp: 2026-11-07T16:36:42.125058+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

A terminal command searched /Applications for MakerLook-related apps and queried the macOS LaunchServices database via lsregister for the bundle com.atomicgeese.makerlook. The output confirmed MakerLook.app is installed at /Applications/MakerLook.app, registered as an Editor for the makerlook: URL scheme, running under app sandbox with team ID 2NF7226F45. Two version entries (1.1.3 and 1.1.4) appear in the database.

## Facts
- /Applications/MakerLook.app exists and matches the glob pattern
- Bundle identifier: com.atomicgeese.makerlook; CFBundleName: MakerLook
- Two database entries found: version 1.1.4 (CFBundleNumericVersion 671121408) and 1.1.3 (CFBundleNumericVersion 637566976)
- Registered with url-type flag, role Editor, bindings: makerlook: URL scheme
- Entitlements include com.apple.security.app-sandbox = 1 and com.apple.security.files.user-selected.read-only = 1
- Team identifier: 2NF7226F45; application-identifier: 2NF7226F45.com.atomicgeese.makerlook
- Other glob matches: /Applications/Assets Maker.app, /Applications/Snapmaker Luban.app

## Concepts
- macOS LaunchServices
- lsregister
- bundle identifier
- URL scheme
- app sandbox

## Files
- `/Applications/MakerLook.app`

_Importance: 4 · Confidence: 1_
