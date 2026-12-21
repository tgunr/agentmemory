---
type: CommandRun
title: Remote Hermes agent repo and app version check on pro.local
description: SSH BatchMode inspection of hermes-agent repo state, desktop package version, running app, and bundle identity
resource: agentmemory://observation/obs_mtd4s78u_a40dfa6c7749
tags: ["SSH remote inspection", "git behind origin", "version drift", "macOS app bundle Info.plist", "codesign _CodeSignature", "commandrun"]
timestamp: 2026-08-28T15:53:12.363542+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

An SSH command inspected the remote hermes-agent repository and Hermes desktop installation on pro.local. The local repo HEAD (1bbb6e5bc) is 801 commits behind origin/main, package.json reports version 0.17.0, while the installed /Applications/Hermes.app bundle reports 0.0.1 and appears to be a codesigned downloaded release with no running instance.

## Facts
- Connected via SSH to pro.local as davec with BatchMode=yes and 8s connect timeout
- Repo at $HOME/.hermes/hermes-agent HEAD is 1bbb6e5bc, committed 2026-08-25 04:21:45 -0700
- Repo is behind origin/main by 801 commits after successful git fetch
- apps/desktop/package.json version is 0.17.0
- No running Hermes.app/Contents/MacOS/Hermes process found
- /Applications/Hermes.app Info.plist CFBundleShortVersionString is 0.0.1
- /Applications/Hermes.app contains Contents/_CodeSignature, indicating codesigned (likely downloaded DMG) build
- No Hermes pkgutil receipt found

## Concepts
- SSH remote inspection
- git behind origin
- version drift
- macOS app bundle Info.plist
- codesign _CodeSignature

## Files
- `$HOME/.hermes/hermes-agent`
- `$HOME/.hermes/hermes-agent/apps/desktop/package.json`
- `/Applications/Hermes.app/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
