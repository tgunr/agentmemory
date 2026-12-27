---
type: CommandRun
title: SSH xattr/stat command on mini.local failed due to bad stat format
description: Post-tool-call hook output showing error exit code 1
resource: agentmemory://observation/obs_my1hd6pe_15fdf44f6a14
tags: ["extended attributes (xattr)", "macOS quarantine attribute", "BSD stat command", "SSH remote execution", "commandrun"]
timestamp: 2026-12-24T11:30:44.402355+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

A terminal command ran over SSH on mini.local to inspect extended attributes and timestamps on the Music library. The xattr portion succeeded, revealing a com.apple.quarantine attribute on the Music directory, but the stat command failed because %SU is not a valid format specifier on macOS, causing the overall command to exit with code 1.

## Facts
- Command executed via SSH on host mini.local as user davec
- Target path: /Users/davec/Music/Music/Media.localized/Music
- Music directory has com.apple.quarantine xattr: 0086;00000000;com.apple.Music;
- Subdirectories Amos, Tori and to venus and back - venus orbiting showed no extended attributes
- stat -f "%SU" is invalid on macOS/BSD stat, producing "stat: %SU: bad format"
- Command exit code was 1, is_error: true

## Concepts
- extended attributes (xattr)
- macOS quarantine attribute
- BSD stat command
- SSH remote execution

## Files
- `/Users/davec/Music/Music/Media.localized/Music`
- `/Users/davec/Music/Music/Media.localized/Music/Amos, Tori`
- `/Users/davec/Music/Music/Media.localized/Music/Amos, Tori/to venus and back - venus orbiting`
- `/Users/davec/Music/Music/Media.localized/Music/Amos, Tori/to venus and back - venus orbiting/05 Lust.m4a`

_Importance: 5 · Confidence: 1_
