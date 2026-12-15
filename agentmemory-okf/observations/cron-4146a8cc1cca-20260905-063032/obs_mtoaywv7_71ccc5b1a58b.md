---
type: CommandRun
title: Attempted Himalaya envelope list
description: Listing envelopes for a specific date using himalaya CLI
resource: agentmemory://observation/obs_mtoaywv7_71ccc5b1a58b
tags: ["CLI error", "himalaya", "envelope management", "commandrun"]
timestamp: 2026-09-05T11:31:51.136929+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_063032
importance: 3
confidence: 1
---
# Summary

The agent attempted to list envelopes for 2026-09-06 using the himalaya CLI with JSON formatting. The command failed with exit code 255, indicating a CLI error or configuration issue.

## Facts
- Command executed: himalaya envelope list --account default -o json 'date 2026-09-06 order by date desc'
- Exit code: 255
- Output was empty

## Concepts
- CLI error
- himalaya
- envelope management

_Importance: 3 · Confidence: 1_
