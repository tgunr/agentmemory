---
type: discovery
title: cronjob_manage tool capabilities documented
description: tool_describe returned full parameter schema for cronjob_manage
resource: agentmemory://observation/obs_mtlroge5_5c407accb869
tags: ["cron job management", "scheduled task automation", "cronjob_manage", "discovery"]
timestamp: 2026-09-03T16:56:18.169905+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 4
confidence: 1
---
# Summary

The agent retrieved the full description of the cronjob_manage tool via tool_describe, learning its complete parameter schema and operational rules. This matters because cron jobs run autonomously in fresh sessions without chat context, so prompts must be self-contained and the agent must list jobs before referencing job IDs to avoid guessing.

## Facts
- Tool cronjob_manage manages scheduled cron jobs with actions: create, list, update, pause, resume, remove, run
- Create action requires schedule and prompt fields; update/pause/resume/remove/run require job_id
- Schedule supports recurring intervals ('30m'), one-shot durations ('in 30m'), natural day/time ('every monday 9am'), cron syntax ('0 9 * * *'), and absolute ISO timestamps
- Deliver options include local, all, bot-chat, and platform:chat_id:thread_id; monitor gates agent runs via URL or script diff detection
- no_agent=true runs only a script with no LLM; jobs execute in fresh sessions with autonomous final response delivery

## Concepts
- cron job management
- scheduled task automation
- cronjob_manage

_Importance: 4 · Confidence: 1_
