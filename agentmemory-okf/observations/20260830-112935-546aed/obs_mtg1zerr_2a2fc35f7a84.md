---
type: CommandRun
title: Located Basic Memory SQLite database files
description: macOS search found two Basic Memory memory.db files plus unrelated Thumbs.db results
resource: agentmemory://observation/obs_mtg1zerr_2a2fc35f7a84
tags: ["Basic Memory", "SQLite", "database location discovery", "macOS filesystem search", "commandrun"]
timestamp: 2026-08-30T16:58:08.384666+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 4
confidence: 1
---
# Summary

A terminal search was run to locate the Basic Memory SQLite database on macOS. Two valid memory.db files were identified in user configuration and home directories, while most other matches were unrelated Thumbs.db files in Google Drive folders. This helps determine where Basic Memory stores its local data.

## Facts
- Found /Users/davec/.config/basic-memory/memory.db
- Found /Users/davec/.basic-memory/memory.db
- Additional results included many Thumbs.db files under /Users/davec/Library/CloudStorage/GoogleDrive-davec@polymicro.net/, which are unrelated to Basic Memory
- The command also checked for /Users/davec/basic-memory/.basic-memory and searched the vault for *.db and *.sqlite files, but the observation output was truncated

## Concepts
- Basic Memory
- SQLite
- database location discovery
- macOS filesystem search

## Files
- `/Users/davec/.config/basic-memory/memory.db`
- `/Users/davec/.basic-memory/memory.db`

_Importance: 4 · Confidence: 1_
