---
type: CommandRun
title: Attempted plutil parse of Apple Music library preferences database
description: Remote command on mini.local failed because the file is not a property list
resource: agentmemory://observation/obs_my1h2r0l_32c822caf10c
tags: ["Apple Music library", "plist parsing", "SQLite database", "commandrun"]
timestamp: 2026-12-24T11:22:37.509272+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

The command tried to inspect an Apple Music library preferences file with plutil, but the file is not a plist or JSON document. This suggests Library Preferences.musicdb may be a binary database format rather than a property list.

## Facts
- Command ran over SSH on host mini.local
- Target file: /Users/davec/Music/Music/Music Library.musiclibrary/Library Preferences.musicdb
- plutil reported a Property List error: unexpected character h at line 1
- plutil also reported a JSON error: JSON text did not start with array or object
- The command exited with status 0 despite the parse error

## Concepts
- Apple Music library
- plist parsing
- SQLite database

## Files
- `/Users/davec/Music/Music/Music Library.musiclibrary/Library Preferences.musicdb`

_Importance: 4 · Confidence: 1_
