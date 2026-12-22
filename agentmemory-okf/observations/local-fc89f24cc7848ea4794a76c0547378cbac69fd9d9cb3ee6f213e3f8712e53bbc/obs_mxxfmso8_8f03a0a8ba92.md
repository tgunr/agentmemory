---
type: CommandRun
title: himalaya email envelope search for default and gmail accounts
description: Cron task listing recent messages for 2026-12-20 and 2026-12-21 across two accounts
resource: agentmemory://observation/obs_mxxfmso8_8f03a0a8ba92
tags: ["himalaya CLI", "email envelope search", "cron notifications", "syncoid", "ZFS replication", "Python parsing", "commandrun"]
timestamp: 2026-12-21T15:31:08.840576+00:00
source: agentmemory
session_id: local-fc89f24cc7848ea4794a76c0547378cbac69fd9d9cb3ee6f213e3f8712e53bbc
importance: 3
confidence: 1
---
# Summary

The agent ran a batch email envelope search using himalaya across two accounts and two dates to inspect recent messages. The output was truncated but included ordinary marketing and administrative mail, account-security notices, an appointment reminder, and several cron/syncoid replication notifications.

## Facts
- Command ran himalaya envelope search for accounts default and gmail on dates 2026-12-20 and 2026-12-21 with --page-size 300, piped through python3 to output ID|subject|from|date.
- Execution succeeded with status ok, no error_message, and duration of about 4334 ms; output was truncated by the tool.
- Visible default-account email IDs include 369797 through 369819, covering marketing, product, news, and administrative messages.
- Notable messages include a VA appointment on Tuesday January 19, 2027 (ID 369793), a USAA P&C insurance bill (369812), IMDb sign-in now using Amazon (369814), and GoDaddy renewals (369800).
- Cron notifications from root@pve report /usr/local/bin/syncoid-runner --cleanup --cleanup jobs for datasets beta/3cl, alpha/www, alpha/documentation, beta/zips, dpool, and rpool/ROOT/pve-1.
- No gmail-account results appear in the truncated output.

## Concepts
- himalaya CLI
- email envelope search
- cron notifications
- syncoid
- ZFS replication
- Python parsing

_Importance: 3 · Confidence: 1_
