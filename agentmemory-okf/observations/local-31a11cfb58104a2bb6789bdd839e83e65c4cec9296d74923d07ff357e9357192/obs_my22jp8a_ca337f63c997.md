---
type: CommandRun
title: Music.app AppleScript query timed out after 180s
description: Terminal command using osascript to inspect Apple Music tracks and sdef hung on AppleEvent
resource: agentmemory://observation/obs_my22jp8a_ca337f63c997
tags: ["AppleScript", "osascript", "Apple Music automation", "AppleEvent timeout", "terminal command timeout", "commandrun"]
timestamp: 2026-12-24T21:23:40.282782+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 3
confidence: 1
---
# Summary

A terminal command scripted Apple Music via osascript to locate a track named "Orange Air" and inspect the app's scripting definition, but Music.app did not respond to AppleEvents within the 180-second timeout, causing exit code 124. The command also intended to count tracks, retrieve a POSIX path, and search the sdef for download-related terms, but none completed due to the hang.

## Facts
- Command used osascript to tell Music.app to get location of track containing "Orange Air", count file tracks, get POSIX path, and grep Music.app sdef for "download"
- Music.app returned AppleEvent timed out error (-1712); command exited with code 124 after 180087 ms
- Exit 124 indicates the command hit its timeout; hint suggests raising timeout (foreground max 600s) or using background=true with notify_on_complete=true
- Tool status: error, is_error: true, tool_name: terminal

## Concepts
- AppleScript
- osascript
- Apple Music automation
- AppleEvent timeout
- terminal command timeout

## Files
- `/System/Applications/Music.app`

_Importance: 3 · Confidence: 1_
