---
type: CommandRun
title: Diagnostic check for yt-dlp and related scripts/configs
description: Ran on macOS user davec to locate yt-dlp installation, download script, and config files
resource: agentmemory://observation/obs_mxz18lwi_4e48f33dc50c
tags: ["yt-dlp", "Homebrew on macOS", "PATH lookup with command -v", "media download tooling", "commandrun"]
timestamp: 2026-12-22T18:23:44.610040+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 2
confidence: 1
---
# Summary

The agent probed the system to find yt-dlp and associated download helper scripts or config files. The binary exists via Homebrew, but the expected custom script and config locations are absent, so subsequent commands should rely on the system yt-dlp and create or locate files as needed.

## Facts
- yt-dlp is installed at /opt/homebrew/bin/yt-dlp (found via command -v).
- No /Users/davec/.local/bin/download_playlist.sh exists.
- No /Users/davec/bin/yt-dlp exists.
- No yt-dlp files were found under /Users/davec/Library/Application Support or /Users/davec/.config.
- The command exited with code 1 because the ls checks for missing paths failed, not because yt-dlp is absent.

## Concepts
- yt-dlp
- Homebrew on macOS
- PATH lookup with command -v
- media download tooling

## Files
- `/opt/homebrew/bin/yt-dlp`

_Importance: 2 · Confidence: 1_
