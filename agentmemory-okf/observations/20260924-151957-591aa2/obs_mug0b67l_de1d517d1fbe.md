---
type: CommandRun
title: Listed OpenWarp.app directory contents
description: Terminal ls of /Applications/OpenWarp.app/
resource: agentmemory://observation/obs_mug0b67l_de1d517d1fbe
tags: ["macOS app bundle", "OpenWarp", "directory listing", "commandrun"]
timestamp: 2026-09-24T20:51:00.270117+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 2
confidence: 1
---
# Summary

Inspected the OpenWarp.app bundle at /Applications/OpenWarp.app. The bundle root exists and contains only a `Contents` directory, which is consistent with a macOS app bundle structure; no other top-level entries were listed. This confirms the bundle root is present and identifies its immediate contents.

## Facts
- Command `ls -la /Applications/OpenWarp.app/` exited with code 0.
- /Applications/OpenWarp.app contains only one top-level entry: the `Contents` directory.
- The `Contents` directory is owned by `davec`, group `admin`, with permissions `drwxr-xr-x@`, dated May 18 13:59.
- The app bundle root is owned by `davec`, group `admin`, with permissions `drwxr-xr-x@`, dated May 18 13:57.

## Concepts
- macOS app bundle
- OpenWarp
- directory listing

## Files
- `/Applications/OpenWarp.app/`
- `/Applications/OpenWarp.app/Contents`

_Importance: 2 · Confidence: 1_
