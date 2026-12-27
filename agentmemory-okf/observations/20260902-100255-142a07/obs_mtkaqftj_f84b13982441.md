---
type: file_write
title: AppleScript notes search tool written to temp file
description: Wrote /tmp/search_notes.applescript (700 bytes)
resource: agentmemory://observation/obs_mtkaqftj_f84b13982441
tags: ["AppleScript", "macOS Notes automation", "文本搜索自动化", "file_write"]
timestamp: 2026-09-02T16:14:11.089824+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 3
confidence: 1
---
# Summary

An AppleScript was written to /tmp/search_notes.applescript that searches the macOS Notes app default account for notes containing Eufy-related keywords in their names or bodies. The script iterates through all notes, flags matches against a set of terms, and returns matching note names with their containing folder paths, or "(no matches)" if none are found. This is a utility script for local note discovery and filtering.

## Facts
- Path: /tmp/search_notes.applescript, resolved to /private/tmp/search_notes.applescript
- Bytes written: 700; file verified after write
- Script automates macOS Notes app via AppleScript tell block
- Search keywords: eufy, E1, UV, eufyMake, eufymake, print head
- Checks both note name and body for matches; outputs name and container folder
- Returns "(no matches)" if no notes match the criteria

## Concepts
- AppleScript
- macOS Notes automation
- 文本搜索自动化

## Files
- `/tmp/search_notes.applescript`

_Importance: 3 · Confidence: 1_
