---
type: CommandRun
title: Python script queried Apple Mail Envelope Index SQLite database
description: terminal command executed via tool_call_id call-8bb4c2c8-5864-48db-8129-736163fc87a4
resource: agentmemory://observation/obs_mx7g3apt_86513f2d33c0
tags: ["SQLite database query", "Apple Mail Envelope Index", "email recipient lookup", "commandrun"]
timestamp: 2026-12-03T11:01:58.145679+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 4
confidence: 1
---
# Summary

A Python script connected to Apple Mail's Envelope Index SQLite database to inspect recent messages and their recipients across three mailboxes, then checked for messages with null senders. The query successfully retrieved recipient addresses by joining messages, recipients, and addresses tables, confirming all messages have a sender.

## Facts
- Database path: /Users/davec/Library/Mail/V10/MailData/Envelope Index
- Queried mailboxes 3, 4, and 102 for most recent non-deleted message by date_received
- Mailbox 3 recipients: davec@mac.com
- Mailbox 4 recipients: davec@polymicro.net
- Mailbox 102 recipients: carltontechconsulting@gmail.com
- Count of messages with sender=0 OR sender IS NULL: 0
- Command completed successfully with exit_code 0, duration 168ms, no error

## Concepts
- SQLite database query
- Apple Mail Envelope Index
- email recipient lookup

## Files
- `/Users/davec/Library/Mail/V10/MailData/Envelope Index`

_Importance: 4 · Confidence: 1_
