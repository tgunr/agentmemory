---
type: CommandRun
title: Check OpenWarp install and repo status
description: Verified symlink, binary presence, and clean git state
resource: agentmemory://observation/obs_mumz0fid_9e5582be7fda
tags: ["OpenWarp", "macOS application bundle", "git status", "symlink", "warp-oss", "commandrun"]
timestamp: 2026-09-29T17:49:02.723426+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 3
confidence: 1
---
# Summary

The command inspected the installed OpenWarp application bundle and the local git repository. It confirmed the symlink resolves to the warp-oss binary and that the repository at ~/Desktop/openwarp has a clean working tree with the latest commit being a merge of upstream/master.

## Facts
- /Applications/openwarp is a symlink to /Applications/OpenWarp.app/Contents/MacOS/warp-oss
- warp-oss binary is 338,150,688 bytes, owned by davec:admin
- git status --short returned no changes (clean working tree)
- Last commit 424480b05 dated 2026-09-24 04:30:15 -0500: merge of upstream/master into local

## Concepts
- OpenWarp
- macOS application bundle
- git status
- symlink
- warp-oss

## Files
- `/Applications/openwarp`
- `/Applications/OpenWarp.app/Contents/MacOS/warp-oss`
- `/Users/davec/Desktop/openwarp`

_Importance: 3 · Confidence: 1_
