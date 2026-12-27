---
type: CommandRun
title: AppleScript query for matched Music tracks failed
description: Attempted to export names of library tracks with cloud status "matched"
resource: agentmemory://observation/obs_my43kgd0_76c47b61e70c
tags: ["AppleScript", "Music app automation", "cloud status matched", "commandrun"]
timestamp: 2026-12-26T07:27:47.412350+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

An AppleScript was run to count and collect names of Music library tracks whose cloud status is "matched", but the property-access syntax failed before producing any data. The error indicates the attempted assignment of a plural property result was not allowed, so the export remains empty.

## Facts
- The osascript command completed in 0.1s with return code 1.
- The script failed with AppleScript error -10003: "Can’t set «constant eSrAkSrS» to name of (every track of lib whose cloud status is matched). Access not allowed."
- No output was written to /tmp/hermes-music/matched_names.txt; its size was 0 bytes.
- Error details were written to /tmp/hermes-music/bulk.err.

## Concepts
- AppleScript
- Music app automation
- cloud status matched

## Files
- `/tmp/hermes-music/bulk.applescript`
- `/tmp/hermes-music/matched_names.txt`
- `/tmp/hermes-music/bulk.err`

_Importance: 4 · Confidence: 1_
