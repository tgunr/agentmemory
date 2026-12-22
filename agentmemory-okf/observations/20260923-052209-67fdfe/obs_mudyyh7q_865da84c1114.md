---
type: discovery
title: cronjob_manage tool schema discovered
description: Tool description for scheduled cron job management
resource: agentmemory://observation/obs_mudyyh7q_865da84c1114
tags: ["cron job scheduling", "scheduled task management", "job pinning to model provider", "discovery"]
timestamp: 2026-09-23T10:37:36.036751+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 5
confidence: 1
---
# Summary

The cronjob_manage tool schema was retrieved via tool_describe. It manages scheduled cron jobs with create/list/update/pause/resume/remove/run actions. Jobs run autonomously in fresh sessions without chat context, must have self-contained prompts, and can target delivery channels. This matters because it defines how scheduled tasks are created, pinned to models, and delivered across platforms.

## Facts
- Tool name: cronjob_manage
- Actions: create, list, update, pause, resume, remove, run
- Create action requires schedule and prompt fields
- Jobs run in a fresh session with no current-chat context; final response is delivered autonomously
- Schedule forms include recurring intervals ('30m'), one-shot durations ('in 30m'), natural day/time ('every monday 9am'), cron syntax ('0 9 * * *'), and absolute ISO timestamps
- deliver target options: local, all, bot-chat, platform:chat_id:thread_id; comma-combinable like 'origin,all'
- pinned parameter locks current main agent model/provider onto a job; defaults to false (follows main model)
- failure_deliver optional override target for failure notices; 'local' suppresses them

## Concepts
- cron job scheduling
- scheduled task management
- job pinning to model provider

## Files
- `cronjob_manage`

_Importance: 5 · Confidence: 1_
