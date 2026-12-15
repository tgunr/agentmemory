---
type: CommandRun
title: Inspect Hermes profiles and cron jobs
description: Running a shell script to aggregate session counts and cron job status
resource: agentmemory://observation/obs_mxmuub6h_faa256504e66
tags: ["Hermes profiles", "cron jobs", "sqlite3 session management", "profile auditing", "commandrun"]
timestamp: 2026-12-14T05:51:25.721672+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

The system executed a complex shell command to audit various Hermes user profiles. It extracted session counts via sqlite3 and parsed cron job configurations from JSON files to provide a summary of system activity and scheduled tasks.

## Facts
- Total Hermes root sessions: 1114, last activity: 1797227476
- Profile 'ai' has 103 sessions and 12 cron jobs (e.g., Daily Unfinished-Session Audit, agentmemory-okf-mirror)
- Profile 'ollama' has 136 sessions and 0 cron jobs
- Profile 'systems' has 73 sessions and 1 cron job: 'backup-system-monthly-check'
- Other profiles: cc (104), designer (5), default (0), worker (5)

## Concepts
- Hermes profiles
- cron jobs
- sqlite3 session management
- profile auditing

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/profiles/ai/cron/jobs.json`
- `/Users/davec/.hermes/profiles/ollama/cron/jobs.json`
- `/Users/davec/.hermes/profiles/systems/cron/jobs.json`

_Importance: 4 · Confidence: 1_
