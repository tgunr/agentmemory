---
type: CommandRun
title: SQLite query on macOS Mail Envelope Index fails with no such column
description: Terminal tool ran sqlite3 against ~/Library/Mail/V10/MailData/"Envelope Index"
resource: agentmemory://observation/obs_mx7fzsth_f4272710889e
tags: ["SQLite", "macOS Mail Envelope Index database", "SQL JOIN alias error", "データベースクエリエラー", "commandrun"]
timestamp: 2026-12-03T10:59:14.981663+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 4
confidence: 1
---
# Summary

A sqlite3 command querying macOS Mail's Envelope Index database failed because the SELECT clause referenced alias s.address, but the senders table was aliased as se and no table alias s existed. The query intended to fetch recent non-deleted messages from mailbox 1 with sender and subject info, but the JOIN chain had a missing/incorrect alias for the sender address column.

## Facts
- Tool: terminal, duration 79ms, status error, exit code 1
- Command targeted macOS Mail database at ~/Library/Mail/V10/MailData/"Envelope Index"
- SQL error: "no such column: s.address" — alias 's' was never defined in the FROM/JOIN clauses
- Query joined messages m, senders se, sender_addresses sa, addresses a, subjects sub but referenced s.address
- Task ID: cron:4146a8cc1cca:e5d518385bd1416c9f72e70b05f39d15

## Concepts
- SQLite
- macOS Mail Envelope Index database
- SQL JOIN alias error
- データベースクエリエラー

## Files
- `~/Library/Mail/V10/MailData/"Envelope Index"`

_Importance: 4 · Confidence: 1_
