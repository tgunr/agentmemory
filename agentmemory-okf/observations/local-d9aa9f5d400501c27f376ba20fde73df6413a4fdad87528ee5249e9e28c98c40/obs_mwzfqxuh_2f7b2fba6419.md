---
type: FileRead
title: Read categorize-panel.scpt AppleScript
description: Finder script that moves selected files into category folders
resource: agentmemory://observation/obs_mwzfqxuh_2f7b2fba6419
tags: ["AppleScript", "Finder automation", "file categorization", "fileread"]
timestamp: 2026-11-27T20:30:12.185628+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 3
confidence: 1
---
# Summary

Read the full AppleScript that categorizes panel files by moving Finder-selected files into folders under the Categories directory. It supports selecting an existing category or creating a new one, sanitizes category names by replacing spaces with underscores, and reports results via notifications.

## Facts
- File path: /Users/davec/Applications/categorize-panel.scpt (81 lines, 2628 bytes)
- Operates on Finder's current selection; aborts if no files selected
- Categories are subfolders of /Volumes/design/Laser/Panels/Categories, sorted alphabetically
- Presents "➕ New Category..." option allowing creation of a new category folder
- Category names have spaces replaced with underscores for folder names
- Uses do shell script with mv to move files; reports moved count via notification
- Contains sortList and replaceText helper handlers

## Concepts
- AppleScript
- Finder automation
- file categorization

## Files
- `/Users/davec/Applications/categorize-panel.scpt`

_Importance: 3 · Confidence: 1_
