---
type: CommandRun
title: Inspected Hermes cron jobs for agentmemory-related tasks
description: execute_code queried /Users/davec/.hermes/cron/jobs.json
resource: agentmemory://observation/obs_mxvy6u0a_1769c744dccf
tags: ["cron jobs", "agentmemory", "Hermes scheduling", "commandrun"]
timestamp: 2026-12-20T14:35:04.426613+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

A Python script was run to list and filter cron jobs from the Hermes jobs config, searching for entries containing "3111" or "agentmemory". Two enabled agentmemory-related jobs were identified: an OKF mirror task at 3:00 AM and a nightly OKF→AgentMemory consolidation index at 3:17 AM. This reveals the scheduled automation that feeds AgentMemory from OKF sources.

## Facts
- 10 total cron jobs loaded from /Users/davec/.hermes/cron/jobs.json
- Job 9dfd463ca7d0 "agentmemory-okf-mirror" scheduled at 0 3 * * *, enabled, runs /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Job df2ba22a5941 "nightly-okf-index" scheduled at 17 3 * * *, enabled, runs /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Execution succeeded with exit_code 0, 789 bytes of output captured

## Concepts
- cron jobs
- agentmemory
- Hermes scheduling

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
