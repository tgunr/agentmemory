---
type: CommandRun
title: Compared two Hermes app.asar files — same inode, no debug strings
description: post_tool_call hook, terminal
resource: agentmemory://observation/obs_mtd8snxj_487527bcff09
tags: ["hard links", "inode", "asar archive", "macOS app bundle", "bundle identifier", "commandrun"]
timestamp: 2026-08-28T17:45:32.451715+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to verify whether the two Hermes.app installations point to the same app.asar and to check for debug strings. The identical inode confirms both paths are hard links to a single file, meaning changes to one affect the other. No debug switch strings were found, and bundle identifier metadata is unavailable via mdls for either bundle.

## Facts
- Both /Applications/Hermes.app/Contents/Resources/app.asar and /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar share inode 697188007, size 8824431 bytes, and mtime Aug 28 12:43:24 2026 — they are hard links to the same file.
- grep for debug strings "GW-MOUNT-HERE|TEST-SWITCHER-BUTTON" in /Applications/Hermes.app/Contents/Resources/app.asar returned 0 matches.
- mdls kMDItemCFBundleIdentifier returned (null) for both /Applications/Hermes.app and the ~/.hermes Hermes.app copy.

## Concepts
- hard links
- inode
- asar archive
- macOS app bundle
- bundle identifier

## Files
- `/Applications/Hermes.app/Contents/Resources/app.asar`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`

_Importance: 5 · Confidence: 1_
