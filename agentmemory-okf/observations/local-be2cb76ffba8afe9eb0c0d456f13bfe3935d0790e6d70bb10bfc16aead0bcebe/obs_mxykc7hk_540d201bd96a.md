---
type: CommandRun
title: Kanban task t_e558747b shows repeated blocker_auth respawns
description: Terminal command hermes kanban --board develop show t_e558747b
resource: agentmemory://observation/obs_mxykc7hk_540d201bd96a
tags: ["yt-dlp", "ffmpeg", "blocker_auth", "kanban task management", "YouTube audio download", "commandrun"]
timestamp: 2026-12-22T10:30:39.080848+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

A terminal command displayed kanban task t_e558747b, which aims to download a YouTube music playlist to /Volumes/alpha/media/newmusic. The task has encountered persistent authentication blockers, with 46 respawn_guarded events all citing blocker_auth beginning at 04:10 on 2026-12-22. The documented approach includes yt-dlp, ffmpeg, cookie workarounds, and rate limiting to overcome YouTube access restrictions.

## Facts
- Task t_e558747b: Download YouTube music playlist to /Volumes/alpha/media/newmusic
- Status: ready, assignee: default, workspace: /Users/davec/projects/Develop
- Model: subquadratic/subq-savant-1.5 (provider: kilocode), max-retries: 3
- Created 2026-12-22 03:50 by admin, started 2026-12-22 03:51
- 46 events recorded, repeated respawn_guarded with reason blocker_auth starting at 04:10
- Approach uses yt-dlp with audio extraction, ffmpeg verification, cookies fallback, rate limiting
- Acceptance criteria: verified full-length audio file, playlist completion or itemized failures, final report

## Concepts
- yt-dlp
- ffmpeg
- blocker_auth
- kanban task management
- YouTube audio download

## Files
- `/Volumes/alpha/media/newmusic`
- `/Users/davec/projects/Develop`

_Importance: 5 · Confidence: 1_
