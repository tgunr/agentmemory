---
type: CommandRun
title: Reset macOS Quick Look services and cache
description: qlmanage reset, process killall, post-cleanup process check
resource: agentmemory://observation/obs_mw6n12y6_6d2b8a3417dc
tags: ["macOS Quick Look", "qlmanage", "system daemon management", "pkd", "QuickLookThumbnailing", "commandrun"]
timestamp: 2026-11-07T16:48:43.559354+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

Ran a macOS Quick Look maintenance command to reset the quicklookd daemon and thumbnail cache, then force-kill related system processes. After a 4-second grace period, ThumbnailsAgent and two pkd processes were still active, indicating the killall did not terminate all targeted processes or they respawned.

## Facts
- Command ran qlmanage -r, qlmanage -r cache, killall on quicklookd/QuickLookUIService/ThumbnailsAgent/pkd, then slept 4 seconds
- qlmanage reported resetting quicklookd and calling reset on cache successfully
- killall reported "No matching processes belonging to you were found" for some targets
- After cleanup, com.apple.quicklook.ThumbnailsAgent (PID 631) and two pkd processes (PIDs 64988, 49835) remained running
- Exit code was 0 with no error output

## Concepts
- macOS Quick Look
- qlmanage
- system daemon management
- pkd
- QuickLookThumbnailing

_Importance: 5 · Confidence: 1_
