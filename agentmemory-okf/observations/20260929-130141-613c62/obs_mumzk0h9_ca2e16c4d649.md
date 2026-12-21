---
type: CommandRun
title: APFS inode check for openwarp/OpenWarp case variants
description: Terminal diagnostic on macOS Desktop comparing case-variant project directories
resource: agentmemory://observation/obs_mumzk0h9_ca2e16c4d649
tags: ["APFS", "case-insensitive filesystem", "inode comparison", "Git HEAD", "macOS terminal diagnostics", "commandrun"]
timestamp: 2026-09-29T18:04:16.362940+00:00
source: agentmemory
session_id: 20260929_130141_613c62
importance: 5
confidence: 1
---
# Summary

The command checked macOS APFS case sensitivity and whether openwarp and OpenWarp are aliases by comparing inodes. Identical directory and .git/HEAD inodes indicate the case variants resolve to the same underlying entries, while the empty case-probe grep leaves that specific probe inconclusive.

## Facts
- diskutil info / reported File System Personality: APFS; no Case-Sensitive line appeared in the grep output.
- stat -f '%i %N' returned inode 634779576 for both openwarp and OpenWarp.
- stat -f '%i %N' returned inode 635710021 for both openwarp/.git/HEAD and OpenWarp/.git/HEAD.
- ls -lO ~/Desktop listed openwarp but not OpenWarp; it also listed directories such as DXF, Mons, Ruler, Standoffs, and toe.
- The case probe created ~/Desktop/CaseProbe_TEMP and ran ls ~/Desktop | grep -i casaprobe, which produced no output; the probe file was then removed.
- The terminal command exited with code 0.

## Concepts
- APFS
- case-insensitive filesystem
- inode comparison
- Git HEAD
- macOS terminal diagnostics

## Files
- `~/Desktop/openwarp`
- `~/Desktop/OpenWarp`
- `~/Desktop/openwarp/.git/HEAD`
- `~/Desktop/OpenWarp/.git/HEAD`
- `~/Desktop/CaseProbe_TEMP`

_Importance: 5 · Confidence: 1_
