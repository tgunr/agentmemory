---
type: CommandRun
title: Search lib/ for "Failed" and "500" references
description: Routine grep across PHP source
resource: agentmemory://observation/obs_mx8z2bzh_015ada2a870b
tags: ["grep", "PHP", "Nextcloud Music", "error handling", "Subsonic API", "commandrun"]
timestamp: 2026-12-04T12:40:52.013936+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 2
confidence: 1
---
# Summary

The search enumerated failure-related log and error messages throughout the music app and confirmed that the only "500" references are Subsonic API size limits rather than HTTP 500 handling. No files were modified.

## Facts
- grep -rn "Failed\b" --include=*.php lib/ returned multiple matches across utility, controllers, commands, and services
- Matched messages include semaphore acquisition, HLS segment loading, cover fetching, live stream resolution, command failures, scrobbling, cover processing, and radio metadata reads
- Targeted search for "500" found only lib/Controller/SubsonicController.php lines 347 and 1544
- SubsonicController uses min($size, 500) to enforce the API maximum amount of 500
- Command completed successfully with exit code 0 and no error

## Concepts
- grep
- PHP
- Nextcloud Music
- error handling
- Subsonic API

## Files
- `lib/Controller/SubsonicController.php`

_Importance: 2 · Confidence: 1_
