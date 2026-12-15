---
type: file_edit
title: Update Hermes workspace context documentation
description: Refining decision criteria for bot workloads and profile maintenance
resource: agentmemory://observation/obs_mxmwy1g5_5c6bb6d747dc
tags: ["workload management", "profile auditing", "sqlite3 database inspection", "cron job vs bot distinction", "file_edit"]
timestamp: 2026-12-14T06:50:18.965081+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The documentation for `roster-and-sections.md` was updated to provide clear decision-making logic for managing Hermes profiles. This helps distinguish between useful autonomous bots and redundant profiles that merely hold models or recurring cron jobs.

## Facts
- Added criteria for identifying redundant bots: per-model bots are redundant if users switch models via slash commands.
- Included a shell script to audit profiles using sqlite3 on `state.db` to check session frequency and last activity.
- Defined that cron jobs may be the real owners of workload, rather than the bot profiles themselves.
- Emphasized maintenance cost (config, skills, memory) as the primary metric for judging profile density.

## Concepts
- workload management
- profile auditing
- sqlite3 database inspection
- cron job vs bot distinction

## Files
- `references/roster-and-sections.md`

_Importance: 5 · Confidence: 1_
