---
type: Error
title: AppleScript Music track-count command blocked (timed out)
description: osascript query to Apple Music timed out without user consent
resource: agentmemory://observation/obs_my433l34_df512f0eef19
tags: ["AppleScript", "Apple Music", "osascript", "command timeout", "error"]
timestamp: 2026-12-26T07:14:40.384947+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 4
confidence: 1
---
# Summary

An attempt to enumerate Apple Music library tracks by class (file/shared/URL/audio) via osascript hung for ~10 minutes and was blocked because the user did not consent. The command never executed, and the workflow must stop pending user response.

## Facts
- Command attempted to cd into /tmp/hermes-music and run a shell loop querying Apple Music via osascript
- Loop tested track classes: "file track", "shared track", "URL track", "audio file", "track"
- Each iteration ran osascript -e 'tell application "Music" to count (every track of library playlist 1 whose class is $c)'
- Command duration reported 600615 ms (~10 minutes) before being blocked
- Status: blocked; user did not consent; command did not run
- Error message instructs not to retry, rephrase, or attempt same outcome via different command

## Concepts
- AppleScript
- Apple Music
- osascript
- command timeout

## Files
- `/tmp/hermes-music`

_Importance: 4 · Confidence: 1_
