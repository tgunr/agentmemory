---
type: CommandRun
title: Apple Music plist read succeeded but osascript queries failed
description: Terminal command inspecting Music app state on macOS user device
resource: agentmemory://observation/obs_my23s8mn_dd936e56987c
tags: ["Apple Music preferences", "plutil", "osascript", "AppleScript System Events", "macOS automation", "commandrun"]
timestamp: 2026-12-24T21:58:18.287598+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 4
confidence: 1
---
# Summary

A terminal command inspected Apple Music preferences and attempted to query the Music application via AppleScript/System Events. The plist read succeeded, revealing the media folder and library locations under /Users/davec/Music/Music/, but both osascript calls failed with error -600 because the Music app was not running, resulting in a non-zero exit code.

## Facts
- Command read com.apple.Music.plist via defaults and plutil, showing media-folder-url and library-url pointing to /Users/davec/Music/Music/
- Two osascript System Events calls failed with "Application isn't running. (-600)" because the Music app was not running
- Command exit code was 1 and the tool result was marked is_error: true
- Task ID: local-31a11cfb58104a2bb6789bdd83e65c4cec9296d74923d07ff357e9357192

## Concepts
- Apple Music preferences
- plutil
- osascript
- AppleScript System Events
- macOS automation

## Files
- `~/Library/Preferences/com.apple.Music.plist`

_Importance: 4 · Confidence: 1_
