---
type: discovery
title: cronjob_manage tool schema discovered
description: Tool describe returned full parameter documentation for cronjob management
resource: agentmemory://observation/obs_mtomshz5_e27e8794509e
tags: ["cronjob scheduling", "autonomous background jobs", "tool schema discovery", "discovery"]
timestamp: 2026-09-05T17:02:47.290510+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

Discovered the cronjob_manage tool's full schema and behavior. This enables scheduling autonomous background jobs with various schedule formats, optional delivery targets, failure handling, skills, scripts, and change-detection monitoring. Jobs cannot ask questions and must be self-contained since they run without chat context.

## Facts
- Tool name: cronjob_manage
- Actions: create, list, update, pause, resume, remove, run
- Create requires schedule and prompt parameters
- Update/pause/resume/remove/run require job_id
- Schedule forms: interval (e.g. '30m'), one-shot duration ('in 30m'), natural day/time ('every monday 9am'), cron syntax ('0 9 * * *'), absolute ISO timestamp
- Jobs run in fresh sessions with no current-chat context; final response is delivered autonomously
- Parameters include deliver, failure_deliver, skills, script, monitor, no_agent, name, repeat
- run fires job in background and returns a handle immediately

## Concepts
- cronjob scheduling
- autonomous background jobs
- tool schema discovery

_Importance: 5 · Confidence: 1_
