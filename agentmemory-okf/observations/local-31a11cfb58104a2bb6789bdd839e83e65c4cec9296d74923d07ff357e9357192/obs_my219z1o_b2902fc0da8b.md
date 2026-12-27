---
type: CommandRun
title: SSH diagnostic of immutable and xattr flags on iTunes music directories
description: Ran via terminal tool over SSH to pve.local as root
resource: agentmemory://observation/obs_my219z1o_b2902fc0da8b
tags: ["extended attributes (xattr)", "immutable file attribute (chattr/lsattr)", "getfattr", "Apple Music library", "Plex media server permissions", "commandrun"]
timestamp: 2026-12-24T20:48:06.828721+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

An SSH command was run to investigate why certain iTunes Music directories appear protected or immutable. It revealed that the 5th Dimension, Susan Boyle, and The Ultimate 5th Dimension directories all carry user.protected="true", a macOS quarantine xattr, the Linux immutable 'i' attribute, and plex ownership. The investigation also confirmed the destination compilation album directory exists with .m4p files, suggesting this was part of troubleshooting a file move or copy operation blocked by these attributes.

## Facts
- Command executed via SSH on pve.local with duration 2343ms, status ok, no error
- Directories /alpha/media/itunes/Music/Media.localized/Music/5th Dimension, Susan Boyle, and The Ultimate 5th Dimension all have user.protected="true" and user.DosStream.com.apple.quarantine xattrs
- All three directories have the immutable attribute 'i' set via lsattr (----i-----------------)
- All three directories are owned by uid=997(plex) gid=997(plex) with mode 2775
- Target path /alpha/media/itunes/Music/Media.localized/Apple Music/Compilations/The Essential_ 5th Dimension/ exists and contains .m4p audio files owned by plex:plex
- Command attempted a find/lsattr/getfattr pattern scan across all directories under Media.localized to correlate immutable flags with user.protected xattr

## Concepts
- extended attributes (xattr)
- immutable file attribute (chattr/lsattr)
- getfattr
- Apple Music library
- Plex media server permissions

## Files
- `/alpha/media/itunes/Music/Media.localized/Music/5th Dimension`
- `/alpha/media/itunes/Music/Media.localized/Music/Susan Boyle`
- `/alpha/media/itunes/Music/Media.localized/Music/5th Dimension/The Ultimate 5th Dimension`
- `/alpha/media/itunes/Music/Media.localized/Apple Music/Compilations/The Essential_ 5th Dimension`

_Importance: 5 · Confidence: 1_
