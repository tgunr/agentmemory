---
type: Search
title: Found process polling and background job management tools
description: Searched for process poll/wait patterns; discovered cronjob_manage and process_manage plugins
resource: agentmemory://observation/obs_muupk6vp_327ac1d3467f
tags: ["process polling", "background job management", "terminal process management", "cron job scheduling", "search"]
timestamp: 2026-10-05T03:46:37.906977+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

The agent searched for tools to handle background process polling and output retrieval. The search returned two relevant plugins: cronjob_manage for scheduled background jobs and process_manage for interactive terminal process control. process_manage is the key tool for polling background terminal processes, waiting for completion, and retrieving output without blocking the main conversation.

## Facts
- Search queries: "process poll background job output" and "process manage wait poll"
- Total available tools: 212; two matches found across both queries
- cronjob_manage (plugin/cronjob): manages scheduled cron jobs with actions create, list, update, pause, resume, remove, run; 'run' fires jobs in BACKGROUND returning a handle immediately, outcome re-enters conversation when done
- process_manage (plugin/terminal): polls, waits on, or kills background terminal processes; actions include poll (status + new output), log (full paged output), wait (block until exit or timeout), write (raw bytes), submit (append Enter), close (EOF stdin), kill (terminate)
- process_manage retains completed results by session_id for up to 7 days, newest 64 results per profile, with rolling output tail

## Concepts
- process polling
- background job management
- terminal process management
- cron job scheduling

_Importance: 5 · Confidence: 1_
