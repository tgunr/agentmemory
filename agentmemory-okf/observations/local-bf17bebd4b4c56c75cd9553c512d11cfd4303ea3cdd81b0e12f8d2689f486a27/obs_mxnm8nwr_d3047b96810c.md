---
type: CommandRun
title: Inspect Apple Notes SQLite database
description: Attempting to search for specific strings in NoteStore.sqlite
resource: agentmemory://observation/obs_mxnm8nwr_d3047b96810c
tags: ["SQLite", "macOS Notes database", "ziccloudsyncingobject", "data forensics", "commandrun"]
timestamp: 2026-12-14T18:38:25.035969+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 5
confidence: 1
---
# Summary

The user ran a complex shell command to inspect the Apple Notes SQLite database for specific sensitive keywords. While the file was located and permissions are correct, the grep command did not return any matches for the requested patterns in the first 200 characters of zdata.

## Facts
- Database path: ~/Library/Group Containers/group.com.apple.notes/NoteStore.sqlite
- File size: ~27 MB (27004928 bytes)
- Command attempted to grep for 'app password', 'gmail', or 'polymicro' within the zdata column of ziccloudsyncingobject
- The sqlite3 query produced no output via strings/grep, but the file exists and is readable

## Concepts
- SQLite
- macOS Notes database
- ziccloudsyncingobject
- data forensics

## Files
- `~/Library/Group Containers/group.com.apple.notes/NoteStore.sqlite`

_Importance: 5 · Confidence: 1_
