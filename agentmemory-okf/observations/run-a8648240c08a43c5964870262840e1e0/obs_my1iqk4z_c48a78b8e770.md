---
type: CommandRun
title: Inspect macOS temp dir and music caches on mini.local
description: SSH diagnostic on mini.local checking DARWIN_USER_TEMP_DIR permissions, caches, and Group Containers for music app data
resource: agentmemory://observation/obs_my1iqk4z_c48a78b8e770
tags: ["macOS temp directory permissions", "DARWIN_USER_TEMP_DIR", "app cache inspection (com.apple.Music, com.apple.itunescloudd)", "Group Containers lookup", "SQLite WAL/SHM files", "SSH remote diagnostics", "commandrun"]
timestamp: 2026-12-24T12:09:07.955025+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 3
confidence: 1
---
# Summary

An SSH diagnostic on mini.local enumerated the macOS per-user temp directory, app caches, and Group Containers to trace where music-related data or locks live. It found a private temp dir full of unrelated app artifacts plus Music/iTunes cache directories, but no music group container. This rules out a missing/misconfigured group container and narrows the investigation to temp/cache permissions and stale artifacts.

## Facts
- Ran via SSH to host mini.local; command exited 0 with no errors.
- DARWIN_USER_TEMP_DIR is /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/, owned by user davec with mode drwx------ (owner-only access).
- Temp dir contains many artifacts: .bun node/dylib binaries, multiple .com.makeblock.xtool-studio.* dirs, .LINKS, .ses, and SQLite -shm/-wal files (e.g. 0B0C7A25-6D02-43EB-962F-64F8A7AC5CF8-15107-0000061FB1B7CC35-shm).
- ~/Library/Caches has 313 entries with an ACL of group:everyone deny delete; com.apple.itunescloudd and com.apple.Music cache directories exist (last modified Dec 24 05:39 and Sep 6 08:50).
- No Group Containers entries matched the *music* or *Music* glob patterns (zsh "no matches found").

## Concepts
- macOS temp directory permissions
- DARWIN_USER_TEMP_DIR
- app cache inspection (com.apple.Music, com.apple.itunescloudd)
- Group Containers lookup
- SQLite WAL/SHM files
- SSH remote diagnostics

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/`
- `/Users/davec/Library/Caches/com.apple.Music`
- `/Users/davec/Library/Caches/com.apple.itunescloudd`
- `/Users/davec/Library/Caches`

_Importance: 3 · Confidence: 1_
