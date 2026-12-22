---
type: CommandRun
title: List Hermes cron jobs via terminal
description: Ran python3 and hermes cron list to enumerate scheduled jobs
resource: agentmemory://observation/obs_mxw16bak_4e2034c55bb0
tags: ["Hermes cron jobs", "cron scheduling", "task automation", "commandrun"]
timestamp: 2026-12-20T15:58:39.020416+00:00
source: agentmemory
session_id: local-ca205adfacb8b0a8496dea85f8457e1da3046e11f4abf4515d3c6565fb33d41a
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to list all Hermes cron jobs by reading the jobs JSON file and invoking hermes cron list. All 11 scheduled jobs are enabled and active, covering tasks like session audits, mirrors, indexing, briefings, reminders, sync, pruning, and mail monitoring. The command completed successfully with no errors.

## Facts
- 11 cron jobs enumerated from /home/davec/.hermes/cron/jobs.json and hermes cron list
- All 11 jobs are enabled (True) and active
- Job IDs: 6be6f050b670, 9dfd463ca7d0, 4b310d35c4fd, df2ba22a5941, a9b330e497a5, 579965e2d62f, d83aeb5238b5, 416d80c0427d, a698dc8ffaab, 3ab5b1d9245e
- Job names include Daily Unfinished-Session Audit, agentmemory-okf-mirror, hermes-conversations-okf-mirror, nightly-okf-index, Morning briefing, Evening wind-down, Workday start reminder, shared-skills-sync, prune-request-dumps, Important-mail monitor (pve)
- Command completed in 18751ms with exit code 0 and no errors
- Command was auto-approved via saved 'always' approval for script execution via -c flag

## Concepts
- Hermes cron jobs
- cron scheduling
- task automation

## Files
- `/home/davec/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
