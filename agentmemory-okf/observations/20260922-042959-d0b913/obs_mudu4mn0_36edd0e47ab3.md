---
type: CommandRun
title: Verified OpenWarp app bundle identity and external rebrand scripts
description: Terminal inspection of ~/bin, app plist, and MacOS executable
resource: agentmemory://observation/obs_mudu4mn0_36edd0e47ab3
tags: ["macOS app bundle", "PlistBuddy", "OpenWarp rebrand", "CFBundleIdentifier", "commandrun"]
timestamp: 2026-09-23T08:22:24.920146+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to determine whether the OpenWarp rebrand is scripted outside the repository and to inspect the installed macOS app bundle. The plist shows identifier dev.openwarp.OpenWarp with executable warp-oss, and no OpenWarp matches exist in user bin directories.

## Facts
- CFBundleIdentifier is dev.openwarp.OpenWarp
- CFBundleExecutable is warp-oss
- /Applications/OpenWarp.app/Contents/MacOS/ contains warp-oss
- No OpenWarp references found in ~/bin or ~/.local/bin
- ~/bin contains various user scripts (256colors2.pl, abuse-mail, addheader, etc.)

## Concepts
- macOS app bundle
- PlistBuddy
- OpenWarp rebrand
- CFBundleIdentifier

## Files
- `/Applications/OpenWarp.app/Contents/Info.plist`
- `/Applications/OpenWarp.app/Contents/MacOS/`

_Importance: 4 · Confidence: 1_
