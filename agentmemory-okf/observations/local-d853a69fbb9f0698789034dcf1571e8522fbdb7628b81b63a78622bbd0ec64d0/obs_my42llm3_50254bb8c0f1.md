---
type: CommandRun
title: AppleScript Music library query timed out after 600s
description: osascript iterating over all cloud-matched tracks in Music library
resource: agentmemory://observation/obs_my42llm3_50254bb8c0f1
tags: ["AppleScript", "osascript", "Apple Music library", "cloud status matched", "command timeout", "commandrun"]
timestamp: 2026-12-26T07:00:41.259258+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

An osascript command was run to enumerate all tracks in the Apple Music library with cloud status "matched", collecting their file location, name, and artist. The query iterated over every track in the library and timed out after the maximum 600-second foreground limit, returning no data. The likely cause is a very large library causing the AppleScript iteration to exceed the timeout.

## Facts
- Command used osascript to control the "Music" application
- Queried library playlist 1 for tracks whose cloud status is "matched"
- For each matching track, attempted to collect location, name, and artist
- Command timed out after 600 seconds (exit code 124)
- Output was empty due to timeout; no data collected

## Concepts
- AppleScript
- osascript
- Apple Music library
- cloud status matched
- command timeout

_Importance: 4 · Confidence: 1_
