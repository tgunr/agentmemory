---
type: CommandRun
title: Listed inbox messages via himalaya for default and gmail accounts
description: Ran himalaya envelope list --page-size 60 for two mail accounts; output was truncated mid-listing
resource: agentmemory://observation/obs_my15ktdi_4e75df99d691
tags: ["himalaya email CLI", "mailbox envelope listing", "Syncoid/ZFS snapshot replication cron jobs", "commandrun"]
timestamp: 2026-12-24T06:00:44.982841+00:00
source: agentmemory
session_id: local-18b81fc4d99aa5d057185e99bfeea9496f4e942dbf29e683432701473e067aa5
importance: 2
confidence: 1
---
# Summary

A terminal command enumerated recent inbox messages from two himalaya mail accounts to survey the mailbox. The output shows routine backup/cron notifications mixed with promotional mail, with the listing cut off before all entries were visible.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope list with --page-size 60 for accounts default and gmail, then awk/sed parsing and head -70 per account.
- Default account inbox included Sanoid/Syncoid monitoring warnings for root covering 2026-12-24 00:00-06:00 and a critical issues email.
- Multiple cron notifications came from root@pve via /usr/local/bin/syncoid-runner --cleanup for datasets rpool/ROOT/pve-1, dpool, alpha/documentation, beta/zips, alpha/www, and beta/3cl.
- Other messages were mostly marketing, news, and promotional mail (e.g., Robinhood, USAA, TurboTax, Setapp), and the output was truncated before the full listing was shown.

## Concepts
- himalaya email CLI
- mailbox envelope listing
- Syncoid/ZFS snapshot replication cron jobs

_Importance: 2 · Confidence: 1_
