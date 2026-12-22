---
type: FileRead
title: Read project management CLI script (lines 430-519)
description: /Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py
resource: agentmemory://observation/obs_mtd9kq0l_b4af811caeb2
tags: ["Python CLI", "project registry", "case-insensitive path matching", "SMB mounts", "fileread"]
timestamp: 2026-08-28T18:07:21.522702+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 5
confidence: 1
---
# Summary

Read the middle section of a Python CLI tool that manages a project registry. The excerpt shows commands for adding/viewing notes, switching into project directories, auto-detecting the current project from cwd with case-insensitive path comparison (noting SMB mount casing issues), printing statistics, and exporting the registry as JSON.

## Facts
- File is 708 lines, 29936 bytes; read offset 430 limit 90 showed lines 430-519
- Functions visible: cmd_add_note (partial), cmd_notes, cmd_switch, cmd_detect, cmd_stats, cmd_export, cmd_link_session (partial)
- Notes are stored with UTC timestamps and an updated timestamp on the project record
- cmd_detect performs case-insensitive path matching to handle case-preserving mounts like SMB
- cmd_stats aggregates projects by status and category, printing counts
- cmd_switch prints the project path and notes if AGENTS.md exists in the project directory

## Concepts
- Python CLI
- project registry
- case-insensitive path matching
- SMB mounts

## Files
- `/Users/davec/.hermes/profiles/cc/skills/productivity/projects/scripts/projects.py`

_Importance: 5 · Confidence: 1_
