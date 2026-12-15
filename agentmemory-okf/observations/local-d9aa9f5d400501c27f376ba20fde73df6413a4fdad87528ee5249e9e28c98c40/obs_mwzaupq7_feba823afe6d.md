---
type: CommandRun
title: Create macOS Automator Quick Action
description: Manually constructing a .workflow bundle for a Finder service
resource: agentmemory://observation/obs_mwzaupq7_feba823afe6d
tags: ["macOS Automator", "Quick Action", "AppleScript", "plistlib", "Finder Services", "pbs -update", "commandrun"]
timestamp: 2026-11-27T18:13:10.207340+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 7
confidence: 1
---
# Summary

The agent manually constructed a macOS Automator Quick Action by writing the necessary Info.plist and document.wflow files using a Python script within a shell command. This bypasses the Automator GUI to programmatically register a Finder service that triggers an AppleScript.

## Facts
- Created a directory structure at $HOME/Library/Services/Categorize Panel.workflow/Contents
- Generated Info.plist with NSServices definition for 'com.apple.finder'
- Generated document.wflow containing a 'Run Shell Script' action
- The shell script executes: osascript "$HOME/Applications/categorize-panel.scpt"
- Used plutil to validate the generated plist files
- Ran /System/Library/CoreServices/pbs -update to refresh the Services menu

## Concepts
- macOS Automator
- Quick Action
- AppleScript
- plistlib
- Finder Services
- pbs -update

## Files
- `~/Library/Services/Categorize Panel.workflow/Contents/Info.plist`
- `~/Library/Services/Categorize Panel.workflow/Contents/document.wflow`
- `~/Applications/categorize-panel.scpt`

_Importance: 7 · Confidence: 1_
