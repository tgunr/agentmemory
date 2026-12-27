---
type: CommandRun
title: Inspect music library and xattrs on mini.local
description: SSH terminal command listing the Music Media.localized folder and reading extended attributes for an album and track
resource: agentmemory://observation/obs_my1iwlba_68e694f02b1c
tags: ["SSH remote command execution", "macOS xattr extended attributes", "Music Media.localized library path", "shell quoting for paths with spaces and commas", "commandrun"]
timestamp: 2026-12-24T12:13:49.414217+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

A remote SSH command was used to inspect the local music library layout and extended attributes on an album directory and one track. The listing showed two music directories, while the xattr inspection produced no visible metadata in the captured output. This matters for understanding whether file metadata is stored as macOS extended attributes or elsewhere.

## Facts
- The command ran on remote host mini.local via SSH and the listing was owned by user davec.
- The directory ~/Music/Music/Media.localized/Music contains the directories "Amos, Tori" and "Everlast".
- The target album directory is ~/Music/Music/Media.localized/Music/Amos, Tori/to venus and back - venus orbiting.
- The inspected track file is ~/Music/Music/Media.localized/Music/Amos, Tori/to venus and back - venus orbiting/05 Lust.m4a.
- After the "---" separator, the observed output contained no xattr entries and the command exited with code 0.

## Concepts
- SSH remote command execution
- macOS xattr extended attributes
- Music Media.localized library path
- shell quoting for paths with spaces and commas

## Files
- `~/Music/Music/Media.localized/Music`
- `~/Music/Music/Media.localized/Music/Amos, Tori`
- `~/Music/Music/Media.localized/Music/Amos, Tori/to venus and back - venus orbiting`
- `~/Music/Music/Media.localized/Music/Amos, Tori/to venus and back - venus orbiting/05 Lust.m4a`

_Importance: 3 · Confidence: 1_
