---
type: CommandRun
title: Queried Apple Music library tracks for missing locations
description: AppleScript missing-value comparisons failed; track 1000 properties retrieved successfully
resource: agentmemory://observation/obs_my42oolf_b4550157a40c
tags: ["AppleScript", "Apple Music", "library playlist", "missing value", "shared track", "commandrun"]
timestamp: 2026-12-26T07:03:05.091727+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

The command attempted to count Apple Music library tracks with missing and non-missing locations, but both AppleScript filters were rejected with error -1728. It then successfully retrieved properties for track 1000, confirming direct track access works while the attempted location filters do not.

## Facts
- Command ran in /tmp/hermes-music and exited 0 after about 32.7 seconds.
- `count (every track of library playlist 1 whose location is missing value)` failed with error -1728.
- `count (every track of library playlist 1 whose location is not missing value)` failed with error -1728.
- `properties of track 1000 of library playlist 1` returned a shared track named "Mother" by "Amos, Tori" from "Little Earthquakes".
- The returned track 1000 properties did not include a location field in the observed output.

## Concepts
- AppleScript
- Apple Music
- library playlist
- missing value
- shared track

_Importance: 5 · Confidence: 1_
