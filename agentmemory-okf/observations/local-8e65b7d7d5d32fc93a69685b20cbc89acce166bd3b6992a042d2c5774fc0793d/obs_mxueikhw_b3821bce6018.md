---
type: CommandRun
title: SSH command lists PopClip extensions on pro.local
description: Remote inspection of macOS PopClip Extensions plist and directory
resource: agentmemory://observation/obs_mxueikhw_b3821bce6018
tags: ["PopClip extensions", "macOS property list (plist)", "SSH remote inspection", "commandrun"]
timestamp: 2026-12-19T12:36:33.476642+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 3
confidence: 1
---
# Summary

An SSH command to pro.local read the PopClip Extensions.plist and listed the Extensions folder, revealing the installed and enabled PopClip extensions on the remote macOS machine. This confirms Raycast, Iconify, and Ask Perplexity are active, with several additional extension bundles present on disk.

## Facts
- Command executed via SSH on pro.local: cat ~/Library/Application Support/PopClip/Extensions/Extensions.plist | head -40 and ls -la of the Extensions directory
- Extensions.plist shows 3 enabled extensions: Raycast (com.pilotmoon.popclip.extension.raycast), Iconify (com.pilotmoon.popclip.extension.iconify), Ask Perplexity (autoid.autoname.ask-perplexity.y5i3eorn.popclipext)
- Extensions directory contains additional .popclipext bundles: iconify, select-all, HoudahSpot, raycast, chatgpt-app, ask-perplexity
- Command exit code 0, status ok, duration 386ms, remote user davec

## Concepts
- PopClip extensions
- macOS property list (plist)
- SSH remote inspection

## Files
- `~/Library/Application Support/PopClip/Extensions/Extensions.plist`

_Importance: 3 · Confidence: 1_
