---
type: CommandRun
title: Inspect OpenWarp customization and bundle IDs
description: Checking for BYOP markers and macOS bundle identifier configurations
resource: agentmemory://observation/obs_mxoofyh9_40baf604431d
tags: ["bundle identifier", "git grep", "BYOP", "macOS bundle configuration", "commandrun"]
timestamp: 2026-12-15T12:27:50.733762+00:00
source: agentmemory
session_id: local-ace358094bb9d15b629589b369ccdc8f914f6d692b44d114089f490b1c6891ff
importance: 3
confidence: 1
---
# Summary

The command was executed to determine if this checkout contains specific OpenWarp customization markers or "BYOP" (Bring Your Own Project) files. The results confirm a standard Warp configuration with several environment-specific bundle IDs but no OpenWarp-specific overrides.

## Facts
- No files matching "byop" were found in the current git checkout.
- No instances of "is disabled in OpenWarp" were found in .rs files.
- Bundle IDs found: dev.warp.Warp-Local, dev.warp.Warp-Dev, dev.warp.Warp-Preview, dev.warp.Warp-Stable, and WarpOss.
- WarpOss is associated with WARP_APP_NAME.

## Concepts
- bundle identifier
- git grep
- BYOP
- macOS bundle configuration

## Files
- `~/Work/OpenWarp`

_Importance: 3 · Confidence: 1_
