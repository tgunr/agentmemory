---
type: CommandRun
title: kanban_show returned task t_c9a13b5c: Implement Reddit source collector
description: Tool call_db9670f8cf8ce45fbf2065d5, task_id t_c9a13b5c, status ok
resource: agentmemory://observation/obs_mxw1lb4l_11b83adb8194
tags: ["kanban task management", "Reddit source collector", "data ingestion pipeline", "JSONL output", "dedupe state", "commandrun"]
timestamp: 2026-12-20T16:10:18.645821+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 5
confidence: 1
---
# Summary

A kanban_show call retrieved task t_c9a13b5c ("Implement Reddit source collector"), which is currently todo but blocked by parent task t_5539956c (running). The task outlines building a Reddit data ingestion collector with config-driven source selection, rate-limit handling, keyword/time filtering, normalized JSONL output, dedupe state, backoff for 429/5xx, and a --dry-run flag. This captures planned work but no code has been written yet.

## Facts
- Tool: kanban_show with input task_id=t_c9a13b5c
- Task title: Implement Reddit source collector
- Task status: todo, assignee: default, workspace_kind: scratch
- Parent task t_5539956c is running (unsatisfied, blocking this task)
- Children: t_8742a3cd, t_88f1e873
- Task created by auto-decomposer at 1797782884
- Requirements: read enabled reddit sources from config, fetch posts/comments per subreddit via Reddit JSON endpoints or PRAW, respect User-Agent/rate limits, filter by keywords and time window
- Normalize items to {source_id, source_type, url, title, text, author, created_utc, fetched_at}
- Persist dedupe state; handle 429/5xx with backoff; log counts; support --dry-run mode
- Acceptance: run against one subreddit writes normalized JSONL and updates state; rerun produces no duplicates; disabled sources skipped

## Concepts
- kanban task management
- Reddit source collector
- data ingestion pipeline
- JSONL output
- dedupe state

_Importance: 5 · Confidence: 1_
