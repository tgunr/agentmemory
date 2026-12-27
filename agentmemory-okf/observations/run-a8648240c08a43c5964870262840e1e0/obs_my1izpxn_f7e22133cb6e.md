---
type: CommandRun
title: Compared M4A file checksums between local and external volume via SSH
description: Ran ls, shasum -a 256, ffprobe check, and afinfo on mini.local for Tori Amos track
resource: agentmemory://observation/obs_my1izpxn_f7e22133cb6e
tags: ["SSH remote command execution", "SHA-256 file checksum comparison", "afinfo audio metadata", "ffprobe", "commandrun"]
timestamp: 2026-12-24T12:16:15.371263+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 5
confidence: 1
---
# Summary

A diagnostic SSH command compared a music file between the local Music library and an external volume, revealing differing SHA-256 checksums so the copies are not identical. The command also confirmed ffprobe availability and extracted AAC audio metadata via afinfo, showing the file is a 232.88-second stereo AAC track at roughly 279 kbps.

## Facts
- SSH command executed on mini.local targeting /Users/davec/Music/Music/Media.localized/Music/Amos, Tori/to venus and back - venus orbiting/05 Lust.m4a
- Local file size: 8721454 bytes; SHA-256: ed418abb913d412a72997d4c5bb27047fdf4f7b0cd71294ed9bb8151270f4214
- External copy at /Volumes/alpha/media/music/Tori Amos/to venus and back - venus orbiting/05 Lust.m4a has different SHA-256: c5e106ee28b5598d75f4953b74fed671b77be615215f5e15360afea42cc458a1
- ffprobe is available at /opt/homebrew/bin/ffprobe; afinfo reports AAC stereo, 44100 Hz, ~232.88s duration, ~278907 bps bit rate
- Exit code 0; command completed without error

## Concepts
- SSH remote command execution
- SHA-256 file checksum comparison
- afinfo audio metadata
- ffprobe

## Files
- `/Users/davec/Music/Music/Media.localized/Music/Amos, Tori/to venus and back - venus orbiting/05 Lust.m4a`
- `/Volumes/alpha/media/music/Tori Amos/to venus and back - venus orbiting/05 Lust.m4a`

_Importance: 5 · Confidence: 1_
