---
type: CommandRun
title: Checked Hermes cron list for matching scheduled tasks
description: Ran a filtered cron listing from ~/.hermes; no matching jobs were returned.
resource: agentmemory://observation/obs_mtzdz1ri_c9842dfe109c
tags: ["Hermes cron", "cron job listing", "scheduled tasks", "grep filtering", "commandrun"]
timestamp: 2026-09-13T05:41:24.261282+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 1
confidence: 1
---
# Summary

The command filtered the Hermes cron job list for several named scheduled tasks. No matching cron entries appeared in the output, indicating none of those named jobs were listed or matched at that time.

## Facts
- Command run in /Users/davec/.hermes: cd ~/.hermes && hermes cron list 2>&1 | grep -E 'frontier|balanced|efficient|Morning briefing|Important-mail|Workday start|Delete old HF' || true
- Command exited with code 0 and produced empty output.
- The grep pattern searched for multiple Hermes cron job labels, including frontier, balanced, efficient, Morning briefing, Important-mail, Workday start, and Delete old HF.

## Concepts
- Hermes cron
- cron job listing
- scheduled tasks
- grep filtering

_Importance: 1 · Confidence: 1_
