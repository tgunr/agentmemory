---
type: CommandRun
title: Compare MD5 of Tori Amos track between remote and local music libraries
description: SSH to mini.local and run md5 on "05 Lust.m4a" in two library paths
resource: agentmemory://observation/obs_my1iwmhr_9c221ca662d1
tags: ["MD5 checksum comparison", "SSH remote command execution", "music library file integrity verification", "Tori Amos album "to venus and back - venus orbiting"", "commandrun"]
timestamp: 2026-12-24T12:13:50.943058+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

A terminal command was run over SSH to mini.local to compare the MD5 checksum of the track "05 Lust.m4a" from Tori Amos's album "to venus and back - venus orbiting" between an external/alpha library and the local Music library. The checksums do not match, indicating the copies differ and may need reconciliation.

## Facts
- SSH command to mini.local completed with exit code 0.
- MD5 of /Volumes/alpha/media/music/Tori Amos/to venus and back - venus orbiting/05 Lust.m4a = 5f64cf728ef1b4e30b03a139b1554695
- MD5 of /Users/davec/Music/Music/Media.localized/Music/Amos, Tori/to venus and back - venus orbiting/05 Lust.m4a = ef9d283bc19cd3d6fe7210e8f96533be
- The two MD5 hashes differ, so the files are not byte-identical.
- Local file is 8721454 bytes, modified Dec 24 03:29.

## Concepts
- MD5 checksum comparison
- SSH remote command execution
- music library file integrity verification
- Tori Amos album "to venus and back - venus orbiting"

## Files
- `/Volumes/alpha/media/music/Tori Amos/to venus and back - venus orbiting/05 Lust.m4a`
- `/Users/davec/Music/Music/Media.localized/Music/Amos, Tori/to venus and back - venus orbiting/05 Lust.m4a`

_Importance: 3 · Confidence: 1_
