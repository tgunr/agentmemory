---
type: CommandRun
title: AppleScript Music library count command failed with error -10006
description: Terminal ran osascript on /tmp/hermes-music/counts.applescript to query Music cloud status counts
resource: agentmemory://observation/obs_my427gfs_29f8425ab15c
tags: ["AppleScript", "osascript", "macOS Music app automation", "commandrun"]
timestamp: 2026-12-26T06:49:41.368181+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

A terminal command created an AppleScript at /tmp/hermes-music/counts.applescript to count tracks in the Apple Music library by cloud status and executed it via osascript. The script failed with error -10006 ("Can't set application "Music" to some object") when addressing the Music application, returning exit code 1 after 12041 ms. The command was user-approved before execution.

## Facts
- Tool: terminal, command wrote AppleScript to /tmp/hermes-music/counts.applescript then ran osascript on it
- AppleScript counts Music library tracks grouped by cloud status: matched, uploaded, purchased, subscription, unknown, duplicate, removed, ineligible, prerelease
- Execution error: Music got an error: Can't set application "Music" to some object. (-10006)
- Exit code 1, is_error true, duration 12041 ms
- Command required user approval because osascript came from a script file; approval was granted

## Concepts
- AppleScript
- osascript
- macOS Music app automation

## Files
- `/tmp/hermes-music/counts.applescript`

_Importance: 4 · Confidence: 1_
