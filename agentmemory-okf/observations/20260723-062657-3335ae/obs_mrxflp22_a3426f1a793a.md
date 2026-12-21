---
type: CommandRun
title: Locate Hermes Electron app.asar bundle
description: Search /Applications and home dir for Hermes app.asar
resource: agentmemory://observation/obs_mrxflp22_a3426f1a793a
tags: ["Electron packaging", "app.asar archive", "macOS application bundle", "file discovery via find", "commandrun"]
timestamp: 2026-07-23T11:32:03.479678+00:00
source: agentmemory
session_id: 20260723_062657_3335ae
importance: 3
confidence: 1
---
# Summary

Ran a find over /Applications and /Users/davec (maxdepth 3) to locate the Hermes Electron application's app.asar archive, then confirmed its presence with ls. The bundle exists only at the Applications path, so any inspection or unpacking of Hermes app code should target /Applications/Hermes.app/Contents/Resources/app.asar.

## Facts
- app.asar found at /Applications/Hermes.app/Contents/Resources/app.asar
- File size: 9410592 bytes (~9.0 MB), owned by davec:staff, mode -rw-r--r--@, mtime Jul 21 12:00
- No Hermes app.asar matched under /Users/davec within maxdepth 3
- exit_code 0, no errors; the "@" in permissions indicates extended attributes (likely com.apple.quarantine)

## Concepts
- Electron packaging
- app.asar archive
- macOS application bundle
- file discovery via find

## Files
- `/Applications/Hermes.app/Contents/Resources/app.asar`

_Importance: 3 · Confidence: 1_
