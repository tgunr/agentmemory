---
type: file_write
title: Swift macOS file categorization script with speech recognition
description: Post-tool-call output showing a Swift script that moves Finder-selected files into category folders using voice commands
resource: agentmemory://observation/obs_mwzex8g0_4d67743f1cd7
tags: ["macOS automation", "AppleScript integration", "Speech framework", "fuzzy string matching", "FileManager file operations", "file_write"]
timestamp: 2026-11-27T20:07:06.240559+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 6
confidence: 1
---
# Summary

A Swift script was written for macOS that enables voice-driven file categorization. It reads Finder selection via AppleScript, matches spoken input to existing category folders using fuzzy matching, and moves selected files accordingly. The script includes notification support and error handling for file operations.

## Facts
- Script written in Swift using Foundation, Speech, and AppKit frameworks
- Categories base path is /Volumes/design/Laser/Panels/Categories
- Uses AppleScript via NSAppleScript to retrieve Finder selection paths
- Implements fuzzy matching for spoken text to category names (exact, contains, and word-level overlap)
- Includes moveFiles function that creates destination directory if needed and logs failures via NSLog
- Shows macOS notifications via AppleScript display notification command
- SpeechListener class definition was truncated in the output
- Tool call completed successfully in 2629ms with no errors

## Concepts
- macOS automation
- AppleScript integration
- Speech framework
- fuzzy string matching
- FileManager file operations

## Files
- `/Volumes/design/Laser/Panels/Categories`

_Importance: 6 · Confidence: 1_
