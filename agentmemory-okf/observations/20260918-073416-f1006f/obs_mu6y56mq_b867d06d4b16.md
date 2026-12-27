---
type: CommandRun
title: Listed OKF-related cron jobs from Hermes jobs config
description: Ran python3 filter on /Users/davec/.hermes/cron/jobs.json for jobs containing 'okf'
resource: agentmemory://observation/obs_mu6y56mq_b867d06d4b16
tags: ["cron jobs", "OKF mirror", "AgentMemory", "Hermes", "commandrun"]
timestamp: 2026-09-18T12:40:26.064110+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

A terminal command queried the Hermes cron jobs JSON and printed all entries matching 'okf'. Three nightly maintenance jobs were found: an AgentMemory OKF mirror, a Hermes conversation OKF bundle exporter, and a nightly OKF-to-AgentMemory consolidation indexer. All are enabled, scheduled, and reporting OK status with no failures.

## Facts
- Found job id 9dfd463ca7d0 named agentmemory-okf-mirror, runs bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh daily at 0 3 * * *, last run 2026-09-18T03:09:44-05:00 with status ok
- Found job id 4b310d35c4fd named hermes-conversations-okf-mirror, runs /Users/davec/.hermes/scripts/hermes-okf-mirror.sh daily at 0 3 * * *, last run 2026-09-18T03:02:09-05:00 with status ok
- Found job id df2ba22a5941 named nightly-okf-index, runs /Users/davec/.hermes/scripts/nightly_okf_index.sh daily at 0 3 * * *, indexes conversations into AgentMemory on port 3111
- All three jobs use model nousresearch/hermes-3-llama-3.1-405b:free, provider Nous, deliver local, enabled true, state scheduled, failure_streak 0
- Both completed jobs show next_run_at 2026-09-19T03:00:00-05:00 and identical last_dispatch lateness of 44.9 seconds

## Concepts
- cron jobs
- OKF mirror
- AgentMemory
- Hermes

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
