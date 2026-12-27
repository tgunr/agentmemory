---
type: CommandRun
title: Himalaya envelope search for emails after 2026-12-21
description: Cron task checked default mail account; output truncated at 100 page size
resource: agentmemory://observation/obs_my0eryar_4d94a2e1a13e
tags: ["email monitoring", "syncoid", "sanoid", "ZFS snapshot replication", "himalaya CLI", "commandrun"]
timestamp: 2026-12-23T17:30:28.323511+00:00
source: agentmemory
session_id: local-1238cd298c5571249024458d624e510d9b5f4233930b2e8396916e5093253da1
importance: 3
confidence: 1
---
# Summary

A scheduled cron task searched the default Himalaya mail account for envelopes after 2026-12-21, returning syncoid cron reports, Sanoid/Syncoid monitoring alerts (including a Critical Issues notice), and several promotional/security emails. The listing was truncated, so the full set of matching envelopes is not available in this observation.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --page-size 100 "after 2026-12-21"
- Returned at least 14 envelopes dated 2026-12-21 and 2026-12-22; full listing truncated
- Notable: Sanoid/Syncoid Monitoring "Critical Issues" from root on 2026-12-22 00:00-06:00 (ID 369927, 8.43 KiB)
- Notable: Sanoid/Syncoid Monitoring "Warnings" from root on 2026-12-22 00:00-06:00 (ID 369928, 8.92 KiB)
- Cron syncoid-runner cleanup ran for datasets rpool/ROOT/pve-1, dpool, alpha/work, alpha/data, alpha/sources (IDs 369924, 369925, 369932-369935)
- Other senders: Harbor Freight, Houston Chronicle (713 Evening), Readwise Books, Chase (new device sign-in alert), Public Surplus (auctions)
- One additional envelope ID 369941 with subject starting "Your" was cut off by truncation

## Concepts
- email monitoring
- syncoid
- sanoid
- ZFS snapshot replication
- himalaya CLI

_Importance: 3 · Confidence: 1_
