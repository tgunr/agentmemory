---
type: CommandRun
title: Query Mail Envelope Index SQLite database
description: Running node script to count messages in Apple Mail database
resource: agentmemory://observation/obs_mxo97824_cdb208dfa993
tags: ["SQLite", "node:sqlite", "Apple Mail database", "Envelope Index", "commandrun"]
timestamp: 2026-12-15T05:21:09.004323+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 3
confidence: 1
---
# Summary

Executed a shell command using Node.js to query the local Apple Mail 'Envelope Index' SQLite database. The operation successfully returned the total count of messages in read-only mode.

## Facts
- Node.js version is v22.22.3
- Database path: /Users/davec/Library/Mail/V10/MailData/Envelope Index
- The database contains 58,431 messages
- Used node:sqlite (DatabaseSync) experimental module

## Concepts
- SQLite
- node:sqlite
- Apple Mail database
- Envelope Index

## Files
- `/Users/davec/Library/Mail/V10/MailData/Envelope Index`

_Importance: 3 · Confidence: 1_
