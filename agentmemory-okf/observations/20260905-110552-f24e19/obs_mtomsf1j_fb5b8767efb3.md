---
type: Search
title: Tool search found cronjob and process management tools
description: Searching for cron scheduling and job management capabilities
resource: agentmemory://observation/obs_mtomsf1j_fb5b8767efb3
tags: ["cronjob_manage", "process_manage", "cron job management", "background process management", "terminal process control", "search"]
timestamp: 2026-09-05T17:02:43.490452+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

The agent searched for cron scheduling and job management capabilities and found two relevant plugin tools. cronjob_manage covers creating, listing, updating, pausing, resuming, removing, and running scheduled cron jobs, with job IDs requiring listing first. process_manage covers managing background terminal processes, including polling logs, waiting, stdin control, and termination.

## Facts
- tool_search queried "schedule cron job reminder" and "cron job management"; total_available was 74.
- "schedule cron job reminder" matched cronjob_manage; "cron job management" matched cronjob_manage and process_manage.
- cronjob_manage comes from the cronjob plugin; action=create schedules a job from a prompt and/or skills, action=list inspects jobs, and action=update/pause/resume/remove manage one job by job_id.
- For cronjob_manage, always list jobs first and never guess job IDs; action=run fires a job immediately in the BACKGROUND, returns a handle at once, and the outcome re-enters the conversation when done, so do not wait or poll; optional prompt adds transient context.
- process_manage comes from the terminal plugin and manages background terminal processes from terminal(background=true) with actions poll, log, wait, write, submit, close, and kill.
- poll returns status plus new output; log returns full output paged; wait blocks until exit or timeout with partial output on timeout; write sends raw bytes with no newline; submit appends Enter to answer prompts; close sends EOF to stdin; kill terminates the process.

## Concepts
- cronjob_manage
- process_manage
- cron job management
- background process management
- terminal process control

_Importance: 3 · Confidence: 1_
