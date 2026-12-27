---
type: Error
title: kanban_block rejected: structured ask format required
description: Task t_e558747b blocked awaiting YouTube playlist URL
resource: agentmemory://observation/obs_mxylofj5_5c1781c6ecbe
tags: ["kanban_block", "structured ask format for blocked tasks", "YouTube playlist download", "yt-dlp", "ffmpeg", "error"]
timestamp: 2026-12-22T11:08:08.993212+00:00
source: agentmemory
session_id: local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36
importance: 4
confidence: 1
---
# Summary

The agent attempted to block waiting for a YouTube playlist URL, but the kanban tool rejected the request because the reason lacked the required structured ask fields. The task remains blocked until the agent reissues the block with the proper Need/Why/How to reply format after the URL is provided.

## Facts
- kanban_block call call_65dfc46cf9577fc197c03724 failed with status blocked and is_error true because the block reason did not use the required structured ask format.
- Required lines in the block reason: Need, Why, How to reply; optional: Subject, Next step, Options (one choice per line, A — / B —).
- The agent needed a YouTube playlist URL that was not supplied in the task body, comments, attachments, environment, or workspace.
- Environment ready: yt-dlp 2026.12.12 and ffmpeg installed; target directory mounted and writable.
- Task identifiers: task_id 36822d2d-e115-417b-aca1-2c8aa506fa21 and subtask t_e558747b; turn local-73b76c99d99ad4b367c1327167af798472b9a147be82497b505a55924fd13e36.

## Concepts
- kanban_block
- structured ask format for blocked tasks
- YouTube playlist download
- yt-dlp
- ffmpeg

_Importance: 4 · Confidence: 1_
