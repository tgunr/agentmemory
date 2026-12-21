---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Ran himalaya envelope list after 90-second sleep, showing 6 recent messages
resource: agentmemory://observation/obs_mu2tg1kn_e5dafc8e2b4e
tags: ["himalaya email client", "CLI email envelope listing", "syncoid backup monitoring", "commandrun"]
timestamp: 2026-09-15T15:17:49.935188+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260915_100302
importance: 2
confidence: 1
---
# Summary

A terminal command listed the 6 most recent email envelopes using the himalaya CLI, filtering out warnings and limiting output. The newest message is a critical syncoid backup alert dated 2026-09-15, alongside personal and service emails. Exit code was 0 with no errors.

## Facts
- Command: sleep 90; himalaya envelope list --page-size 6 2&>1 | grep -v WARN | head -10
- Exit code: 0, no errors
- Latest email ID 112283: "[BACKUP CHECK] PROBLEMS: 1465099 critical syncoid errors (last 7d)" from davec@polymicro.net, dated 2026-09-15 15:03+00:00
- Flagged emails (*): IDs 112283 and 112282 are marked with FLAGS
- Other senders include Nextdoor, anker support team, Taskade, Suno, Google Maps

## Concepts
- himalaya email client
- CLI email envelope listing
- syncoid backup monitoring

_Importance: 2 · Confidence: 1_
