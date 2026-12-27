---
type: CommandRun
title: IMAP sent-mail check for backup alerts and test subjects
description: Ran /tmp/imap_check.py against imap.gmail.com as davec@polymicro.net
resource: agentmemory://observation/obs_mtoj86ta_c34b79fc337b
tags: ["IMAP email inspection", "Gmail IMAP sent folders", "syncoid backup alert monitoring", "imaplib Python IMAP client", "commandrun"]
timestamp: 2026-09-05T15:23:00.858067+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 5
confidence: 1
---
# Summary

A Python IMAP inspection script was written to /tmp/imap_check.py and executed to verify email delivery. It listed Gmail Sent folders, then scanned the last six messages in each for subjects containing "hermes template test" or "BACKUP CHECK". The test subjects were confirmed delivered to [Gmail]/Sent Mail today, and several backup-check alert emails about syncoid errors/hung processes were also present, indicating the monitoring pipeline is sending mail but may have underlying backup issues.

## Facts
- Script connected to IMAP4_SSL imap.gmail.com:993 and logged in as davec@polymicro.net
- Two Sent folders identified: "Sent Messages" (13 msgs) and "[Gmail]/Sent Mail" (853 msgs)
- Found today's "hermes template test" messages (10:24, 10:26 post-fix x2) in [Gmail]/Sent Mail dated Sep 5 2026
- Found [BACKUP CHECK] PROBLEMS emails about syncoid RUNNING but NO log activity in 30min and 1462158 critical syncoid errors
- Backup alert emails mention offsite data1 at 96% full and possible hung syncoid process

## Concepts
- IMAP email inspection
- Gmail IMAP sent folders
- syncoid backup alert monitoring
- imaplib Python IMAP client

## Files
- `/tmp/imap_check.py`

_Importance: 5 · Confidence: 1_
