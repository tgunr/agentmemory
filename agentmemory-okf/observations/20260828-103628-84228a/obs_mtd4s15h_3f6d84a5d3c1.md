---
type: discovery
title: Verified Hermes desktop app version 0.17.0; /Applications is a hardlink to repo release build
description: On mini.local: version match, 1 commit behind origin/main, same inode for both app binaries
resource: agentmemory://observation/obs_mtd4s15h_3f6d84a5d3c1
tags: ["Hermes desktop app versioning", "Info.plist CFBundleShortVersionString", "hardlink inode comparison", "git behind origin/main count", "Electron release build mac-arm64", "discovery"]
timestamp: 2026-08-28T15:53:04.465037+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

Checks were run on mini.local to compare the desktop package version, the installed app's Info.plist version, and git status. Both report 0.17.0 and the repo is only 1 commit behind origin/main. The identical inode for the /Applications binary and the repo release build shows the installed app is hardlinked to apps/desktop/release/mac-arm64, so a rebuild of the release output directly mutates the installed application.

## Facts
- apps/desktop/package.json version is 0.17.0 (read from ~/.hermes/hermes-agent/apps/desktop/package.json)
- Running /Applications/Hermes.app CFBundleShortVersionString is 0.17.0, matching package.json
- Local repo is behind origin/main by 1 commit (after git fetch origin)
- /Applications/Hermes.app/Contents/MacOS/Hermes and ~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes share inode 695874429, same size 35152, same mtime Aug 28 10:28
- Shared inode means the installed app and the repo release build are the same file (hardlink/symlink-equivalent), so rebuilding the release directory also updates /Applications
- Command cwd: /Users/davec/.hermes/hermes-agent; exit code 0

## Concepts
- Hermes desktop app versioning
- Info.plist CFBundleShortVersionString
- hardlink inode comparison
- git behind origin/main count
- Electron release build mac-arm64

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/package.json`
- `/Applications/Hermes.app/Contents/Info.plist`
- `/Applications/Hermes.app/Contents/MacOS/Hermes`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`

_Importance: 5 · Confidence: 1_
