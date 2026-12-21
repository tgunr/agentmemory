---
type: file_write
title: Created AppleScript to search Notes for "Hugg"/"HUGGING" titles
description: Script scans live notes and Recently Deleted for matching note names
resource: agentmemory://observation/obs_mt2y3wq6_4d4f84a83e52
tags: ["AppleScript", "Apple Notes automation", "osascript scripting", "Recently Deleted folder search", "note title matching", "file_write"]
timestamp: 2026-08-21T12:48:39.526438+00:00
source: agentmemory
session_id: 20260813_060234_69d0f6
importance: 4
confidence: 1
---
# Summary

An AppleScript was written to /tmp to audit Apple Notes for notes whose titles contain "Hugg" or "HUGGING", reporting both live notes with their containing folder and items in the Recently Deleted folder. This matters as an investigative/diagnostic step to locate possibly missing or archived notes, though the folder loop covers all notes and may be slow on large libraries.

## Facts
- Wrote 819 bytes to /tmp/check_hf.applescript (resolved to /private/tmp/check_hf.applescript)
- Script iterates every note in Apple Notes and matches note names containing "Hugg" or "HUGGING"
- For live matches it appends "LIVE: [noteName] in [folderName]" using container of note; folder name falls back to "(n/a)" on error
- Separate try block scans folder "Recently Deleted" and appends "TRASH: [noteName]"
- Returns "NONE FOUND" when report string is empty; otherwise returns report with linefeed-separated entries
- Lint skipped (no linter for .applescript files); write verified

## Concepts
- AppleScript
- Apple Notes automation
- osascript scripting
- Recently Deleted folder search
- note title matching

## Files
- `/tmp/check_hf.applescript`

_Importance: 4 · Confidence: 1_
