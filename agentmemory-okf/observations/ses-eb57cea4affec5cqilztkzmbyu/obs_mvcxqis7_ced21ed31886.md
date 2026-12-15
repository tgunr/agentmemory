---
type: CommandRun
title: Locate Apple Maps application and resources
description: Searching for Maps.app path and associated icon/asset files
resource: agentmemory://observation/obs_mvcxqis7_ced21ed31886
tags: ["macOS application structure", "resource discovery", "shell scripting", "commandrun"]
timestamp: 2026-10-17T21:55:21.364Z
source: agentmemory
session_id: ses_eb57cea4affec5cqILztKZmbYu
importance: 3
confidence: 0.9
---
# Summary

The command executes a shell script to identify the installation path of the Maps application and inspect its internal resource structure. This is likely part of an investigation into system assets or application file structures.

## Facts
- Attempts to locate Maps.app in /System/Applications/ or /Applications/
- Searches for .icns and Assets.car files within the application's Resources directory

## Concepts
- macOS application structure
- resource discovery
- shell scripting

## Files
- `/System/Applications/Maps.app`
- `/Applications/Maps.app`

_Importance: 3 · Confidence: 0.9_
