---
type: CommandRun
title: SSH command inspected Apple Music library and preferences on mini.local
description: Ran ls -laR on Music library folder and defaults read com.apple.Music
resource: agentmemory://observation/obs_my1h1lg9_becac570ac45
tags: ["SSH remote command execution", "Apple Music library folder structure", "macOS defaults plist preferences", "commandrun"]
timestamp: 2026-12-24T11:21:43.641718+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

A terminal command was run over SSH to mini.local to inspect the local Apple Music library folder structure and application preferences. The output confirmed music files present under the Media.localized/Music directory and dumped the com.apple.Music defaults plist, useful for understanding library layout and app state.

## Facts
- Executed over SSH to mini.local as user davec; command duration 911ms, status ok, no error.
- Listed ~/Music/Music/Media.localized/Music containing artist folders Amos, Tori and Everlast.
- Amos, Tori album "to venus and back - venus orbiting" contains file 05 Lust.m4a (8,721,454 bytes).
- Everlast single "Saving Grace (Theme) - Single" contains file 01 Saving Grace (Theme).m4a (6,936,941 bytes).
- Read com.apple.Music defaults plist including IRTokenAudio, LastPlaybackSessionIdentifier IT-535757, NSWindow frames for MiniPlayer and MusicMainWindow, and AAC Encoder playlist data.

## Concepts
- SSH remote command execution
- Apple Music library folder structure
- macOS defaults plist preferences

## Files
- `/Users/davec/Music/Music/Media.localized/Music`

_Importance: 3 · Confidence: 1_
