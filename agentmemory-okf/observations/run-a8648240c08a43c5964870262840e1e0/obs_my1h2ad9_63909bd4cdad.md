---
type: CommandRun
title: SSH inspection of Apple Music library on mini.local
description: Remote command to read Music app defaults and library database files
resource: agentmemory://observation/obs_my1h2ad9_63909bd4cdad
tags: ["SSH remote execution", "Apple Music library", "plutil property list", "Music Library.musicdb", "macOS defaults", "commandrun"]
timestamp: 2026-12-24T11:22:15.933833+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A terminal command was run over SSH to mini.local to discover Apple Music library paths and inspect Music Library database files. The command suffered quoting issues causing zsh errors, and plutil could not parse the preferences file as a property list, though Library.musicdb exists as binary data. This indicates the Music library database uses a proprietary binary format rather than a readable plist.

## Facts
- Command executed via ssh on mini.local targeting Apple Music configuration and library files
- Attempted defaults read com.apple.Music filtered for folder/path/media/library/location keys
- Attempted plutil -p on Library Preferences.musicdb inside Music Library.musiclibrary
- zsh:1: unmatched quote error due to nested double quotes in the SSH command string
- plutil reported Property List error: unexpected character h at line 1, not valid plist XML
- Library.musicdb identified as data (binary) by the file command
- Referenced path: /Users/davec/Music/Music/Music Library.musiclibrary/
- Duration 1340ms, exit_code 0, no top-level error despite subcommand failures

## Concepts
- SSH remote execution
- Apple Music library
- plutil property list
- Music Library.musicdb
- macOS defaults

## Files
- `/Users/davec/Music/Music/Music Library.musiclibrary/Library Preferences.musicdb`
- `/Users/davec/Music/Music/Music Library.musiclibrary/Library.musicdb`

_Importance: 4 · Confidence: 1_
