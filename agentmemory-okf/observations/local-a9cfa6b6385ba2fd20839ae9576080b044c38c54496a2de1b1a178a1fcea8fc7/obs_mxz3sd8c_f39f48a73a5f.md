---
type: CommandRun
title: Ran diagnostic script for Plex music library cleanup
description: Executed /tmp/diag17.sh to find and remove stray files, then inspected database rows
resource: agentmemory://observation/obs_mxz3sd8c_f39f48a73a5f
tags: ["stray file cleanup", "Plex music library", "database query", "terminal command", "commandrun"]
timestamp: 2026-12-22T19:35:05.724786+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

A diagnostic bash script was executed to check for stray files in a Plex music directory. It discovered and removed a literal zero-byte file named '*.mp3', then queried database rows showing duplicate 'Honky-Tonk Man' track entries across two Johnny Horton albums. This matters for cleaning up orphaned or duplicate media library entries.

## Facts
- Command: bash /tmp/diag17.sh with 120s timeout, exit code 0, no error
- Found stray literal file named '*.mp3' (0 bytes) alongside Honky-Tonk Man.m4a (5,327,607 bytes)
- Removed the stray '*.mp3' file from the directory
- Two database rows exist for 'Honky-Tonk Man' by Johnny Horton: track 43236 in album 43235 and track 2260404 in album 2260403
- Album 43235 'Johnny Horton'S Greatest Hits' has plex:// URI; album 2260403 'Classic Country Golden 50's Vol 1' has local:// URI

## Concepts
- stray file cleanup
- Plex music library
- database query
- terminal command

## Files
- `/tmp/diag17.sh`
- `/alpha/media/music/Johnny Horton/Johnny Horton'S Greatest Hits/Honky-Tonk Man.m4a`
- `/alpha/media/music/Johnny Horton/Classic Country Golden 50's Vol 1/Honky-Tonk Man.m4a`

_Importance: 5 · Confidence: 1_
