---
type: CommandRun
title: Inspect Applications and Decompile AppleScript
description: Listing ~/Applications and examining categorize-panel.scpt
resource: agentmemory://observation/obs_mxorlwiw_326449b010f7
tags: ["AppleScript", "macOS automation", "osadecompile", "Finder automation", "commandrun"]
timestamp: 2026-12-15T13:56:26.984197+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 5
confidence: 1
---
# Summary

The user executed a command to list the contents of the ~/Applications directory and decompile an AppleScript file. This reveals the logic for a categorization tool that moves Finder selections into specific category folders based on fuzzy matching.

## Facts
- Directory ~/Applications contains 'categorize-panel.scpt', 'categorize-panel.sh', and 'categorize-panel-voice'
- The AppleScript 'categorize-panel.scpt' is triggered by F1
- The script interacts with Finder selection and manages files in '/Volumes/design/Laser/Panels/Categories'
- The script uses 'System Events' to fetch subfolder names as categories

## Concepts
- AppleScript
- macOS automation
- osadecompile
- Finder automation

## Files
- `~/Applications/categorize-panel.scpt`
- `~/Applications/categorize-panel.sh`
- `~/Applications/categorize-panel-voice`

_Importance: 5 · Confidence: 1_
