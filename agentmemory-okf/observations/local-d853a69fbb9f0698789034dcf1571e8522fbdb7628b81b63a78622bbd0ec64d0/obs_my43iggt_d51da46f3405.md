---
type: CommandRun
title: Apple Music library total size query via osascript
description: Summed file sizes of all tracks in library playlist 1
resource: agentmemory://observation/obs_my43iggt_d51da46f3405
tags: ["Apple Music automation", "osascript", "AppleScript library query", "commandrun"]
timestamp: 2026-12-26T07:26:14.237755+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 2
confidence: 1
---
# Summary

Queried the local Apple Music library total file size by iterating all file tracks in the main library playlist via AppleScript. The library totals approximately 253 MB (253,242,619 bytes) and the command completed successfully in under 2 seconds.

## Facts
- Command ran in /tmp/hermes-music using osascript to control Music app
- Iterated every file track of library playlist 1, summing track size
- Total library size returned: 253242619 (bytes)
- Completed in 1.762s real time, exit code 0, no error

## Concepts
- Apple Music automation
- osascript
- AppleScript library query

## Files
- `/tmp/hermes-music`

_Importance: 2 · Confidence: 1_
