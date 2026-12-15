---
type: CommandRun
title: Create AppleScript and Shell Wrapper for File Categorization
description: Automating file movement via Finder selection and folder categories
resource: agentmemory://observation/obs_mwzau72o_8ca266d2e6b6
tags: ["AppleScript", "macOS Automation", "Finder selection", "osascript", "shell wrapper", "commandrun"]
timestamp: 2026-11-27T18:12:46.032304+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

The user implemented a robust file categorization tool using AppleScript and a shell wrapper. This approach replaces a broken .app with a scriptable solution that can be easily integrated into Automator or keyboard shortcuts.

## Facts
- Created an AppleScript at $HOME/Applications/categorize-panel.scpt
- AppleScript targets folder: /Volumes/design/Laser/Panels/Categories
- Script allows selecting files in Finder, choosing an existing category, or creating a new one (with underscore replacement for spaces)
- Created a shell wrapper at $HOME/Applications/categorize-panel.sh to execute the script via osascript
- Removed the previous broken application at $HOME/Applications/Categorize Panel.app

## Concepts
- AppleScript
- macOS Automation
- Finder selection
- osascript
- shell wrapper

## Files
- `$HOME/Applications/categorize-panel.scpt`
- `$HOME/Applications/categorize-panel.sh`

_Importance: 5 · Confidence: 1_
