---
type: CommandRun
title: AppleScript Music library track count failed with syntax error
description: osascript execution of /tmp/hermes-music/counts.applescript exited with code 1
resource: agentmemory://observation/obs_my4271us_5fe5d8404f3c
tags: ["AppleScript", "Music library cloud status", "osascript", "AppleScript syntax error -2741", "commandrun"]
timestamp: 2026-12-26T06:49:22.468220+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

A terminal command created and ran an AppleScript designed to tally iCloud Music library tracks by their cloud status. The script failed at compile time because AppleScript does not accept "error" as a comparison value in a whose clause, producing error -2741 and exit code 1 after 18 seconds. The command had been pre-approved by the user since osascript was invoked from a script file.

## Facts
- Command wrote an AppleScript to /tmp/hermes-music/counts.applescript via heredoc and executed it via osascript with a 300 second timeout
- AppleScript attempted to count Music library tracks grouped by cloud status: matched, uploaded, purchased, subscription, unknown, duplicate, no longer available, removed, error, ineligible, not uploaded, prerelease
- Execution failed with AppleScript error -2741: the keyword "error" is not valid in a comparison expression context
- Tool output shows exit_code 1, status error, duration 18153 ms; osascript required user approval because it came from a script file rather than inline code

## Concepts
- AppleScript
- Music library cloud status
- osascript
- AppleScript syntax error -2741

## Files
- `/tmp/hermes-music/counts.applescript`

_Importance: 5 · Confidence: 1_
