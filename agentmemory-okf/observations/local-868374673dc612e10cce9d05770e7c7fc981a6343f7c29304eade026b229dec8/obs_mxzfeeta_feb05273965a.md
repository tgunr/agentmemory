---
type: CommandRun
title: Himalaya email envelope listing
description: Routine inbox check via cron task
resource: agentmemory://observation/obs_mxzfeeta_feb05273965a
tags: ["email client", "himalaya CLI", "cron notification", "inbox triage", "commandrun"]
timestamp: 2026-12-23T01:00:09.982470+00:00
source: agentmemory
session_id: local-868374673dc612e10cce9d05770e7c7fc981a6343f7c29304eade026b229dec8
importance: 2
confidence: 1
---
# Summary

Executed a routine inbox listing using himalaya v2.1.0 to fetch the 25 most recent email envelopes. The inbox is dominated by newsletters, promotional mail, Amazon order updates, Nextdoor alerts, political emails, and several cron-generated syncoid-runner cleanup reports. No errors occurred; output was truncated mid-list.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya with smtp, imap, jmap, gmail, maildir support
- Listed 25 most recent envelopes from default account (IDs 369997-370011)
- Inbox contains mix of newsletters, Amazon shipping/delivery notices, Nextdoor alerts, cron syncoid-runner notifications, political emails, and promotional content
- Cron emails from davec@carltontc.com reference syncoid-runner cleanup across datasets beta/zips, alpha/documentation, beta/3cl, alpha/www
- Amazon activity: shipped automotive item and delivered fasteners item
- Output was truncated after ID 369997

## Concepts
- email client
- himalaya CLI
- cron notification
- inbox triage

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
