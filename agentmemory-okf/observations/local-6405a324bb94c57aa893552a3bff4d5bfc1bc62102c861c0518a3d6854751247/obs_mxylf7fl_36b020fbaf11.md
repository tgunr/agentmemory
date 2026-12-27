---
type: CommandRun
title: Email envelope search after 2026-12-19
description: himalaya listing of recent inbox envelopes
resource: agentmemory://observation/obs_mxylf7fl_36b020fbaf11
tags: ["email monitoring", "Sanoid Syncoid ZFS backup", "cron job alerts", "commandrun"]
timestamp: 2026-12-22T11:00:58.593940+00:00
source: agentmemory
session_id: local-6405a324bb94c57aa893552a3bff4d5bfc1bc62102c861c0518a3d6854751247
importance: 3
confidence: 1
---
# Summary

Ran himalaya to list email envelopes after 2026-12-19. Results show recurring syncoid-runner cron outputs across datasets rpo/dpo/alp/bet, plus Sanoid/Syncoid monitoring alerts including a Critical Issues notice on 2026-12-22, a Chase new-device security alert, and various promotional/newsletter emails.

## Facts
- Command: himalaya envelope search --account default -s 200 after 2026-12-19
- Multiple syncoid-runner cron emails from davec@carltontc.com for datasets rpo, dpo, alp, bet on 2026-12-19 through 2026-12-22
- Sanoid/Syncoid Monitoring: Critical Issues email from root on 2026-12-22 00:00-06:00
- Sanoid/Syncoid Monitoring: Warnings emails from root on 2026-12-20 and 2026-12-22 00:00-06:00
- Chase security alert: new device sign-in on 2026-12-22 08:40+00:00
- Other emails include Harbor Freight deals, Aikido Security weekly digest, Houston Chronicle newsletter, Readwise Books welcome, Public Surplus auctions, TikTok Shop order confirmed

## Concepts
- email monitoring
- Sanoid Syncoid ZFS backup
- cron job alerts

_Importance: 3 · Confidence: 1_
