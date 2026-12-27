---
type: CommandRun
title: yt-dlp help grep for error/archive/simulate options
description: Searched yt-dlp CLI flags related to error handling, archives, and simulation
resource: agentmemory://observation/obs_mxz1o7kb_56c78d467c10
tags: ["yt-dlp CLI options", "download archive", "match filters", "simulate mode", "commandrun"]
timestamp: 2026-12-22T18:35:52.523557+00:00
source: agentmemory
session_id: local-4a358a17cb00c7a5735fe6a2b6e9378f3d50cad98d7cde9bb0ba0589e089f7d5
importance: 3
confidence: 1
---
# Summary

Ran yt-dlp help piped through grep to discover CLI flags for error handling, download archives, simulation, and match filters. The command succeeded and returned approximately 60 matching lines, providing a reference for controlling download behavior, error resilience, and output printing in yt-dlp.

## Facts
- Command: /home/davec/.local/bin/yt-dlp --help | grep -n -iE 'error|archive|abort|print|simulate|match-filter' | head -60
- Status: ok, duration_ms: 1022, no error
- Matched options include --ignore-errors, --abort-on-error, --no-abort-on-error, --match-filters, --break-match-filters, --download-archive, --max-downloads, --skip-playlist-after-errors, --simulate, --no-simulate, --print, --print-to-file
- Output truncated after line ~496 of the grep results

## Concepts
- yt-dlp CLI options
- download archive
- match filters
- simulate mode

## Files
- `/home/davec/.local/bin/yt-dlp`

_Importance: 3 · Confidence: 1_
