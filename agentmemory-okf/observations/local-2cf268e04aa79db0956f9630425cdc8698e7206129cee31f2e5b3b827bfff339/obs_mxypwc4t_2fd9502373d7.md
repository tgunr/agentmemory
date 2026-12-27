---
type: CommandRun
title: Executed Python code to query yt-dlp task state from SQLite
description: Searched session messages in /home/davec/.hermes/state.db for yt-dlp references
resource: agentmemory://observation/obs_mxypwc4t_2fd9502373d7
tags: ["yt-dlp", "audio extraction", "SQLite state database query", "YouTube playlist download", "commandrun"]
timestamp: 2026-12-22T13:06:16.301071+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 4
confidence: 1
---
# Summary

A Python snippet queried the Hermes state database for task messages mentioning yt-dlp, returning ~20KB of content describing a YouTube playlist audio-download approach, prerequisites, command examples, prior failures, and acceptance criteria. This matters because it reconstructs task context for a music playlist download job awaiting a playlist URL.

## Facts
- Tool: execute_code via hermes_tools.terminal, status ok, duration 6272ms
- Database: /home/davec/.hermes/state.db
- Session ID: local-31084c560f6dcb05271b2465ccd536582847f1aeca7bf93c14fe6361a3c4c9d8
- SQL query selected role and content substrings where content like '%yt-dlp%', ordered by rowid
- Output length: 19999 characters containing yt-dlp audio extraction approach and steps
- Target directory: /Volumes/alpha/media/newmusic; yt-dlp version 2026.12.12 and ffmpeg/ffprobe ready
- Prior attempt 1 marked spawn_failed on 2026-12-22 03:51; playlist URL still needed
- Acceptance criteria include verified full-length music files, failure itemization, and final report

## Concepts
- yt-dlp
- audio extraction
- SQLite state database query
- YouTube playlist download

## Files
- `/home/davec/.hermes/state.db`

_Importance: 4 · Confidence: 1_
