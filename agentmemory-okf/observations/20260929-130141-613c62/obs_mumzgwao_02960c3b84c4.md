---
type: CommandRun
title: Located openwarp directory on Desktop
description: Search of common home and volume paths for an openwarp project folder
resource: agentmemory://observation/obs_mumzgwao_02960c3b84c4
tags: ["filesystem discovery", "macOS case-insensitive filesystem", "project root location", "commandrun"]
timestamp: 2026-09-29T18:01:50.974063+00:00
source: agentmemory
session_id: 20260929_130141_613c62
importance: 4
confidence: 1
---
# Summary

The agent probed standard macOS locations to find the openwarp project directory. The only hit is on the user's Desktop at /Users/davec/Desktop/openwarp (also matched case-variant), which establishes the project root for subsequent operations.

## Facts
- Command searched ~/OpenWarp, ~/openwarp, ~/Documents/openwarp(OpenWarp), ~/Projects/openwarp(OpenWarp), ~/Desktop/openwarp(OpenWarp), plus /Volumes/*/openwarp
- Returned: /Users/davec/Desktop/openwarp and /Users/davec/Desktop/OpenWarp (likely the same directory on macOS case-insensitive filesystem)
- No openwarp directory found in Documents, Projects, or home root; no matches in /Volumes
- Exit code 1, caused only by the trailing /Volumes glob matching nothing

## Concepts
- filesystem discovery
- macOS case-insensitive filesystem
- project root location

## Files
- `/Users/davec/Desktop/openwarp`

_Importance: 4 · Confidence: 1_
