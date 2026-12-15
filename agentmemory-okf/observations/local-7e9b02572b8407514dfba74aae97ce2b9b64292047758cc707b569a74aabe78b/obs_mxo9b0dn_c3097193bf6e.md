---
type: CommandRun
title: Analyze Apple Mail SQLite Database
description: Running diagnostic queries on Envelope Index
resource: agentmemory://observation/obs_mxo9b0dn_c3097193bf6e
tags: ["SQLite", "Apple Mail Envelope Index", "Relational database joins", "Node.js DatabaseSync", "commandrun"]
timestamp: 2026-12-15T05:24:05.675507+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 5
confidence: 1
---
# Summary

A Node.js script was executed via terminal to perform integrity checks on the Apple Mail 'Envelope Index' SQLite database. The queries verified that messages within the specified date range correctly join with addresses, subjects, mailboxes, and summaries tables.

## Facts
- Target database: /Users/davec/Library/Mail/V10/MailData/Envelope Index
- Time range: 2026-12-03T10:55:00Z to current
- Message count found: 2030
- Joined counts (addresses, subjects, mailboxes, summaries) all match base message count (2030)

## Concepts
- SQLite
- Apple Mail Envelope Index
- Relational database joins
- Node.js DatabaseSync

## Files
- `/Users/davec/Library/Mail/V10/MailData/Envelope Index`
- `/tmp/q2.txt`

_Importance: 5 · Confidence: 1_
