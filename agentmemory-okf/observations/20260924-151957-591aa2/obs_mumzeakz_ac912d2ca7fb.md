---
type: CommandRun
title: Change ownership of OpenWarp macOS app symlink
description: Terminal command to chown and inspect /Applications/openwarp
resource: agentmemory://observation/obs_mumzeakz_ac912d2ca7fb
tags: ["macOS symlink", "chown -h", "readlink", "commandrun"]
timestamp: 2026-09-29T17:59:49.522160+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 4
confidence: 1
---
# Summary

Changed ownership of the /Applications/openwarp symlink to davec:admin using chown -h to avoid following the link target, then verified the symlink target resolves to /Users/davec/Desktop/openwarp/target/debug/warp-oss. This points the macOS Applications shortcut to the locally built OpenWarp debug binary.

## Facts
- /Applications/openwarp is a symlink pointing to /Users/davec/Desktop/openwarp/target/debug/warp-oss
- Ownership changed to davec:admin using chown -h (does not follow symlink)
- Symlink permissions: lrwx------@, size 51 bytes, created Sep 29 12:58
- Command completed successfully with exit code 0

## Concepts
- macOS symlink
- chown -h
- readlink

## Files
- `/Applications/openwarp`
- `/Users/davec/Desktop/openwarp/target/debug/warp-oss`

_Importance: 4 · Confidence: 1_
