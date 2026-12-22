---
type: CommandRun
title: List INBOX emails via himalaya CLI
description: Ran himalaya envelope list in /tmp showing 20 recent messages
resource: agentmemory://observation/obs_mxvpg3ey_7865b5aef104
tags: ["himalaya", "email CLI", "IMAP INBOX listing", "ZFS syncoid cron monitoring", "commandrun"]
timestamp: 2026-12-20T10:30:19.973351+00:00
source: agentmemory
session_id: local-fc2b3df2248f135e86f2651144f1c61ada0382d2c646adc92763aaf90aa1c29f
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list the 20 most recent emails in the default INBOX. The inbox is dominated by automated ZFS syncoid cron job notifications from davec@carltontc.com, plus system monitoring alerts from Sanoid/Syncoid and various promotional and service emails. No emails were read, sent, or modified; this was a read-only listing operation.

## Facts
- Command: himalaya envelope list --account default -m INBOX -s 20 -w 200
- Working directory: /tmp
- Output truncated at 40 lines; visible email IDs range from 369775 to 369756
- Cron emails from davec@carltontc.com report syncoid-runner --cleanup on ZFS datasets: beta/ai, alpha/sources, rpool/ROOT/pve-1, alpha/work, alpha/data, dpool, beta/zips
- System alerts from root: Sanoid/Syncoid Monitoring Warnings and Critical Issues dated 2026-12-20
- Promotional emails from Harvey Tools, Amazon.com, Wikiloc, Harbor Freight dated 2026-12-20
- Service notifications from Quora, Apple (subscription renewing), Cloudflare (certificate activity for polymicro.net)
- Email dates span 2026-12-19 to 2026-12-20 with timezones -06:00 and +00:00

## Concepts
- himalaya
- email CLI
- IMAP INBOX listing
- ZFS syncoid cron monitoring

_Importance: 3 · Confidence: 1_
