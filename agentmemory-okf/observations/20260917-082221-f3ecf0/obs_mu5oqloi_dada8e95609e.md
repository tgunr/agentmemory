---
type: CommandRun
title: iMessage database diagnostics report generated
description: imessage-exporter --diagnostics executed via terminal
resource: agentmemory://observation/obs_mu5oqloi_dada8e95609e
tags: ["iMessage database diagnostics", "message exporter tooling", "attachment recovery", "commandrun"]
timestamp: 2026-09-17T15:29:23.007463+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 3
confidence: 1
---
# Summary

Ran imessage-exporter --diagnostics to inspect the iMessage database. The report shows 7904 messages across 1674 chats over a one-year period, with significant attachment data loss (952 of 1318 attachments missing from disk). Schema supports deleted message recovery, reply threads, tapbacks, and message filter categories.

## Facts
- Command: imessage-exporter --diagnostics 2&>1 | head -40
- Cache built across 5 stages: chats, chatrooms, participants, tapbacks, translations
- Total handles: 1850; duplicated handles: 147
- Total messages: 7904; 1187 not associated with a chat; 1 in multiple chats; 65 recoverable
- Message date range: Sep 17, 2025 12:02:04 PM to Sep 17, 2026 9:26:10 AM (364 days, 21 hours, 24 minutes, 6 seconds)
- Total attachments: 1318; 2.07 GB referenced in table; 129.16 MB present on disk
- Missing attachment files: 952 (72%); 120 with no path, 832 not located on disk
- Total chats: 1674; duplicated chats: 47
- Database size: 20.96 MB; resolved names: 214/1703 (13%)
- Schema capabilities detected: recoverable deleted messages, reply threads, tapbacks and poll votes, message filter categories
- Output truncated by head -40 at Environment Diagnostics section

## Concepts
- iMessage database diagnostics
- message exporter tooling
- attachment recovery

_Importance: 3 · Confidence: 1_
