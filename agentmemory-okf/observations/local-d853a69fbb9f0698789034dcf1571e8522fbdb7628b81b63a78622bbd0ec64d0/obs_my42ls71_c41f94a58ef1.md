---
type: CommandRun
title: AppleScript queries against macOS Music library
description: Count tracks by location presence and cloud status
resource: agentmemory://observation/obs_my42ls71_c41f94a58ef1
tags: ["AppleScript osascript", "macOS Music app library playlist", "iCloud Music Library cloud status", "commandrun"]
timestamp: 2026-12-26T07:00:49.789431+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

Ran two AppleScript queries to inspect the macOS Music library. The location-based filter is not supported in this `whose` clause form and errored with -1728, while the cloud-status filter worked and found 8 tracks with cloud status "unknown". This suggests a subset of the library has an unknown cloud status, likely worth investigating for iCloud Music Library / cloud matching issues.

## Facts
- First query `every track of library playlist 1 whose location is not missing value` failed with AppleScript error -1728: "Can’t get every track of library playlist 1 whose location ≠ missing value"
- Second query `every track of library playlist 1 whose cloud status is unknown` succeeded and returned 8 tracks
- Working directory was /tmp/hermes-music; command used osascript against the "Music" application

## Concepts
- AppleScript osascript
- macOS Music app library playlist
- iCloud Music Library cloud status

## Files
- `/tmp/hermes-music`

_Importance: 4 · Confidence: 1_
