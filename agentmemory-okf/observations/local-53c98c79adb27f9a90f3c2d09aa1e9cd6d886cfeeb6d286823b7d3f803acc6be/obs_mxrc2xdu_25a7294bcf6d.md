---
type: CommandRun
title: List Himalaya email envelopes
description: Running himalaya envelope list to check mailbox contents
resource: agentmemory://observation/obs_mxrc2xdu_25a7294bcf6d
tags: ["CLI email client", "Sanoid/Syncoid monitoring", "ZFS dataset replication", "cron job notifications", "commandrun"]
timestamp: 2026-12-17T09:05:05.922366+00:00
source: agentmemory
session_id: local-53c98c79adb27f9a90f3c2d09aa1e9cd6d886cfeeb6d286823b7d3f803acc6be
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to list the recent email envelopes using the Himalaya CLI. The output reveals system monitoring alerts for Sanoid/Syncoid and various cron job execution logs related to ZFS dataset replication/cleanup.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --account default --page-size 40
- Recent emails include Sanoid/Syncoid monitoring alerts (Critical/Warnings)
- Recent emails include cron job reports for syncoid-runner on datasets: rpool/ROOT/pve-1, dpool, beta/zips, alpha/documentation
- TurnKey 19.1 release notification detected

## Concepts
- CLI email client
- Sanoid/Syncoid monitoring
- ZFS dataset replication
- cron job notifications

_Importance: 3 · Confidence: 1_
