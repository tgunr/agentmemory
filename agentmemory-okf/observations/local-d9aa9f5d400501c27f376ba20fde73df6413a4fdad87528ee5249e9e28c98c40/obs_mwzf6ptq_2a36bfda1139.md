---
type: file_edit
title: Replace NSAppleScript with osascript subprocess for Finder selection
description: CategorizePanel.swift patch avoids macOS TCC Automation permission issues
resource: agentmemory://observation/obs_mwzf6ptq_2a36bfda1139
tags: ["TCC Automation", "osascript", "NSAppleScript", "Process (Swift)", "AppleScript", "file_edit"]
timestamp: 2026-11-27T20:14:28.670670+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 6
confidence: 1
---
# Summary

The patch rewrote the Finder selection retrieval to use an osascript subprocess instead of NSAppleScript, eliminating the need for Apple Event/TCC Automation permissions. The function retains the same input/output contract, returning an array of POSIX file path strings separated by a custom delimiter.

## Facts
- Modified getFinderSelection() in /tmp/categorize-panel/CategorizePanel.swift
- Replaced NSAppleScript.executeAndReturnError with Process running /usr/bin/osascript
- Change avoids TCC Automation issues when accessing Finder
- Output still parsed with separator "|||" and filtered for empty strings
- Patch applied successfully; lint status skipped

## Concepts
- TCC Automation
- osascript
- NSAppleScript
- Process (Swift)
- AppleScript

## Files
- `/tmp/categorize-panel/CategorizePanel.swift`

_Importance: 6 · Confidence: 1_
