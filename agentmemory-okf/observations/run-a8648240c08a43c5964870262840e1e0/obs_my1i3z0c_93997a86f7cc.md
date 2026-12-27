---
type: CommandRun
title: Inspect macOS xattrs on Music library folders via SSH
description: Read-only diagnostic on remote host mini.local (user davec)
resource: agentmemory://observation/obs_my1i3z0c_93997a86f7cc
tags: ["macOS extended attributes (xattr)", "com.apple.quarantine", "com.apple.FinderInfo", "Music library Media.localized", "SSH remote command execution", "ls -la@ directory listing with extended attributes", "commandrun"]
timestamp: 2026-12-24T11:51:34.140486+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

A read-only diagnostic inspected macOS extended attributes on the remote Music library under Media.localized/Music, focusing on the "Amos, Tori" artist folder and its "to venus and back - venus orbiting" song folder. The results show quarantine and FinderInfo attributes present, which may be relevant to a file-handling or import issue being investigated.

## Facts
- Ran on mini.local over SSH as user davec, checking extended attributes with xattr and ls -la@.
- $HOME/Music/Music/Media.localized/Music has a com.apple.quarantine xattr.
- The "Amos, Tori" folder listing shows com.apple.quarantine (30 bytes) and a .DS_Store file (6148 bytes) carrying com.apple.FinderInfo (32 bytes).
- Subfolder "to venus and back - venus orbiting" exists and carries com.apple.quarantine; explicit xattr -l output for the parent/song folders was empty in the captured output.
- Command exited with code 0 and no errors reported.

## Concepts
- macOS extended attributes (xattr)
- com.apple.quarantine
- com.apple.FinderInfo
- Music library Media.localized
- SSH remote command execution
- ls -la@ directory listing with extended attributes

## Files
- `$HOME/Music/Music/Media.localized/Music`
- `$HOME/Music/Music/Media.localized/Music/Amos, Tori`
- `$HOME/Music/Music/Media.localized/Music/Amos, Tori/to venus and back - venus orbiting`

_Importance: 3 · Confidence: 1_
