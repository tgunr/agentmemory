---
type: CommandRun
title: Queried macOS Mail Envelope Index via sqlite3
description: Terminal command to fetch recent messages from Mail database
resource: agentmemory://observation/obs_mx7fzvqi_e362e673901c
tags: ["sqlite3", "macOS Mail database", "SQL join query", "commandrun"]
timestamp: 2026-12-03T10:59:18.762335+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 4
confidence: 1
---
# Summary

A terminal command ran sqlite3 to read the macOS Mail "Envelope Index" database, selecting the 8 most recent non-deleted messages from mailbox 1 with sender and subject joins. The query executed without error in 283ms, though the returned output field was empty. This indicates successful database access but no captured row data in the tool result.

## Facts
- Executed sqlite3 against ~/Library/Mail/V10/MailData/"Envelope Index"
- SQL query joins messages, senders, sender_addresses, addresses, and subjects tables
- Filters for mailbox=1 and deleted=0, orders by date_received DESC, LIMIT 8
- Command completed successfully with exit_code 0 and status ok
- Duration was 283ms; tool_output captured empty string despite success

## Concepts
- sqlite3
- macOS Mail database
- SQL join query

## Files
- `~/Library/Mail/V10/MailData/"Envelope Index"`

_Importance: 4 · Confidence: 1_
