---
type: FileRead
title: Apple Music Localizable.strings media-folder strings
description: Extracted English localization strings from Music.app relevant to media folder/consolidate/organize
resource: agentmemory://observation/obs_my455qlv_60fa578b0c5f
tags: ["Apple Music", "localization strings", "media folder consolidation", "fileread"]
timestamp: 2026-12-26T08:12:20.083383+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 3
confidence: 1
---
# Summary

Searched Apple Music's English localization strings for media-folder-related UI text. Results reveal the app's consolidate/organize flows copy media into a Media folder, cannot be undone, leave originals in place, and surface permission and delete-vs-keep prompts. Output was truncated.

## Facts
- Source file: /System/Applications/Music.app/Contents/Resources/en.lproj/Localizable.strings
- Parsed with plutil -p and grepped for media folder/move/old/new location/organize/Consolidate
- Found consolidation strings: "Consolidating your library will copy all of your music into the Media folder. This cannot be undone."
- Found: "Consolidating will copy all of the selected tracks into the Media folder. This cannot be undone."
- Found: "Puts copies of all media files in the Media folder, and leaves the original files in their current locations."
- Found: "Your Media files are already organized into subfolders."
- Found permission error: "Copying files failed, because you don’t have permission to change your Media folder or a folder within it."
- Found delete-vs-keep prompts: "Do you want to delete the selected item/movie/TV show, or keep it in the Media folder?" and "Do you want to move the selected item to the Trash, or keep it in the Media folder?"
- Output was truncated after ~40 matching lines

## Concepts
- Apple Music
- localization strings
- media folder consolidation

## Files
- `/System/Applications/Music.app/Contents/Resources/en.lproj/Localizable.strings`

_Importance: 3 · Confidence: 1_
