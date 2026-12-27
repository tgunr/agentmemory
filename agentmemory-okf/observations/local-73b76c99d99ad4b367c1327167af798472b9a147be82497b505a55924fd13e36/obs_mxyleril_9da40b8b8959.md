---
type: task
title: kanban_show returned YouTube download task t_e558747b
description: Task status running; workspace permission previously fixed via symlink to /Volumes/projects
resource: agentmemory://observation/obs_mxyleril_9da40b8b8959
tags: ["kanban task management", "yt-dlp YouTube audio download", "ffmpeg audio extraction", "workspace symlink permission fix", "blocker_auth respawn", "task"]
timestamp: 2026-12-22T11:00:37.965345+00:00
source: agentmemory
session_id: local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36
importance: 5
confidence: 1
---
# Summary

A kanban_show call returned details for task t_e558747b, which aims to download every track from a YouTube playlist to /Volumes/alpha/media/newmusic as verified full-length MP3 files. The task is currently running and has a history of workspace permission issues that were resolved by remapping /Users/davec/projects to /Volumes/projects, plus repeated blocker_auth respawn events. The acceptance criteria require at least one verified audio file, itemized failures, and a final report listing workarounds such as cookies or alternate player clients.

## Facts
- Task t_e558747b titled "Download YouTube music playlist to /Volumes/alpha/media/newmusic" is running with priority 0
- Task body specifies using yt-dlp and ffmpeg to download full-length audio to /Volumes/alpha/media/newmusic with --ignore-errors and a download archive
- Comments indicate workspace /Users/davec/projects was remapped to /Volumes/projects after a permission error, then restored as a symlink
- Events show multiple respawn_guarded entries with reason blocker_auth around timestamps 1797934649-1797934900
- Model override is subquadratic/subq-savant-1.5, provider override is kilocode, completion contract is local-only
- Task ID 36822d2d-e115-417b-aca1-2c8aa506fa21, run ID 3, no result or completion time yet

## Concepts
- kanban task management
- yt-dlp YouTube audio download
- ffmpeg audio extraction
- workspace symlink permission fix
- blocker_auth respawn

## Files
- `/Volumes/alpha/media/newmusic`
- `/Users/davec/projects/Develop`
- `/Users/davec/projects`
- `/Volumes/projects`

_Importance: 5 · Confidence: 1_
