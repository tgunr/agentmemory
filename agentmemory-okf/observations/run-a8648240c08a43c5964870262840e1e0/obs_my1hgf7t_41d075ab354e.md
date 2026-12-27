---
type: CommandRun
title: Verified music file attributes and cleanup status via SSH to mini.local
description: Inspected Amos, Tori and Everlast tracks' metadata plus a leftover .hermes_write_test marker in A-Ha library
resource: agentmemory://observation/obs_my1hgf7t_41d075ab354e
tags: ["macOS xattr quarantine", "com.apple.quarantine", "music library organization", "SSH remote terminal", "file cleanup markers", "commandrun"]
timestamp: 2026-12-24T11:33:15.401298+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

A remote shell check was run over SSH to mini.local to verify music file metadata and a leftover write-test marker. The Amos, Tori album folder holds only "05 Lust.m4a" without quarantine attributes, while the Everlast single is quarantined and the A-Ha test file remains on disk. This matters for media library organization and cleanup follow-up.

## Facts
- Directory ~/Music/Music/Media.localized/Music/Amos, Tori/to venus and back - venus orbiting/ contains a single file: 05 Lust.m4a, 8,721,454 bytes, owned by davec, modified Dec 24 03:29
- xattr -l on 05 Lust.m4a returned no output, meaning it has no extended attributes such as com.apple.quarantine
- Everlast "Saving Grace (Theme) - Single/01 Saving Grace (Theme).m4a" carries com.apple.quarantine xattr with value 0082;69d80ebd;com.apple.Music
- /Volumes/alpha/media/music/A-Ha/Hunting High And Low/.hermes_write_test still exists: executable (-rwx------), 0 bytes, dated Dec 24 05:22, indicating a cleanup/test marker was not removed

## Concepts
- macOS xattr quarantine
- com.apple.quarantine
- music library organization
- SSH remote terminal
- file cleanup markers

## Files
- `~/Music/Music/Media.localized/Music/Amos, Tori/to venus and back - venus orbiting/05 Lust.m4a`
- `~/Music/Music/Media.localized/Music/Everlast/Saving Grace (Theme) - Single/01 Saving Grace (Theme).m4a`
- `/Volumes/alpha/media/music/A-Ha/Hunting High And Low/.hermes_write_test`

_Importance: 3 · Confidence: 1_
