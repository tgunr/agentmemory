---
type: CommandRun
title: Apple Music library paths extracted via defaults
description: Queried com.apple.Music preferences on user device
resource: agentmemory://observation/obs_my23dpfw_964e663e8a11
tags: ["macOS defaults", "Apple Music library", "plist preferences", "media folder path", "commandrun"]
timestamp: 2026-12-24T21:47:00.236979+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 4
confidence: 1
---
# Summary

A Python script queried Apple Music preferences using `defaults export com.apple.Music` to locate the music library and media folder paths. The output revealed the library is stored at `/Users/davec/Music/Music/Music Library.musiclibrary/` and media at `/Users/davec/Music/Music/Media.localized/`, with 116 total preference keys. The command was auto-approved under a saved user approval for heredoc script execution.

## Facts
- library-url => file:///Users/davec/Music/Music/Music%20Library.musiclibrary/
- media-folder-url => file:///Users/davec/Music/Music/Media.localized/
- total preference keys: 116
- command executed via python3 heredoc reading defaults export
- flagged for script execution via heredoc, auto-approved by user's saved 'always' approval
- duration: 774ms, exit code: 0, no error

## Concepts
- macOS defaults
- Apple Music library
- plist preferences
- media folder path

## Files
- `/Users/davec/Music/Music/Music%20Library.musiclibrary/`
- `/Users/davec/Music/Music/Media.localized/`

_Importance: 4 · Confidence: 1_
