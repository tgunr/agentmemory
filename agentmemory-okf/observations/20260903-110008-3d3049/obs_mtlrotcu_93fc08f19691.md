---
type: discovery
title: Cron job list returned 9 scheduled maintenance jobs
description: cronjob_manage list output for scheduled jobs
resource: agentmemory://observation/obs_mtlrotcu_93fc08f19691
tags: ["cronjob_manage list", "scheduled cron jobs", "OKF mirror", "AgentMemory consolidation", "google-workspace skill", "local delivery", "discovery"]
timestamp: 2026-09-03T16:56:34.970905+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 5
confidence: 1
---
# Summary

The cron job listing showed nine scheduled maintenance jobs, including nightly audits, OKF mirrors, an OKF-to-AgentMemory consolidation, and a morning briefing. Several known jobs had last_status error, so the listing is useful for diagnosing recurring nightly failures.

## Facts
- cronjob_manage action=list succeeded with count 9; the response was truncated after partial data for the fifth job.
- Daily Unfinished-Session Audit job_id 6be6f050b670, schedule 0 2 * * *, script unfinished_session_audit.py, no_agent true, deliver local, next_run_at 2026-09-04T02:00:00-05:00, last_run_at 2026-09-03T02:01:33.640772-05:00, last_status ok.
- agentmemory-okf-mirror job_id 9dfd463ca7d0, prompt runs bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh, schedule 0 3 * * *, model qwen3:14b provider ollama-launch, next_run_at 2026-09-04T03:00:00-05:00, last_status error.
- hermes-conversations-okf-mirror job_id 4b310d35c4fd, prompt runs /Users/davec/.hermes/scripts/hermes-okf-mirror.sh, schedule 0 3 * * *, model qwen3:14b provider ollama-launch, next_run_at 2026-09-04T03:00:00-05:00, last_status error.
- nightly-okf-index job_id df2ba22a5941, skill kilo-agentmemory-integration, schedule 17 3 * * *, model qwen3:14b provider ollama-launch, next_run_at 2026-09-04T03:17:00-05:00, last_status error.
- Morning briefing job_id a9b330e497a5, skill google-workspace, schedule 0 8 * * *, next_run_at 2026-09-04T08:00:00-05:00, last_status error; data was truncated after this job.
- All visible jobs had enabled true and state scheduled, with deliver local.

## Concepts
- cronjob_manage list
- scheduled cron jobs
- OKF mirror
- AgentMemory consolidation
- google-workspace skill
- local delivery

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 5 · Confidence: 1_
