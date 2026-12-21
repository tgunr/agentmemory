---
type: CommandRun
title: Queried Apple Mail Envelope Index database via sqlite3
description: Cron task inspected mailbox=1 message counts and sender/address table sizes
resource: agentmemory://observation/obs_mx7fzzbv_1d7c55d1df53
tags: ["sqlite3", "Apple Mail Envelope Index", "email metadata query", "commandrun"]
timestamp: 2026-12-03T10:59:23.419996+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 4
confidence: 1
---
# Summary

A sqlite3 command was executed against Apple Mail's Envelope Index database to inspect message metadata. The target mailbox (mailbox=1, not deleted) contained zero messages, while the senders, sender_addresses, and addresses tables contained 2022, 2568, and 14774 rows respectively. The command completed successfully with exit code 0.

## Facts
- Ran sqlite3 against ~/Library/Mail/V10/MailData/"Envelope Index"
- Query for messages WHERE mailbox=1 AND deleted=0 returned 0 messages, 0 senders, 0 subjects, null date range
- Second query (LIMIT 3) returned no rows
- Table counts: senders=2022, sender_addresses=2568, addresses=14774
- Exit code 0, no error, duration 155 ms
- Task ID: cron:4146a8cc1cca:e5d518385bd1416c9f72e70b05f39d15

## Concepts
- sqlite3
- Apple Mail Envelope Index
- email metadata query

## Files
- `~/Library/Mail/V10/MailData/"Envelope Index"`

_Importance: 4 · Confidence: 1_
