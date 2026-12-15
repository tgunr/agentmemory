---
type: CommandRun
title: Database Schema Discovery
description: Running hermes-verify-mdsql.js to inspect SQLite schema
resource: agentmemory://observation/obs_mxo97eyh_5d2f480f2f13
tags: ["SQLite schema", "database inspection", "relational mapping", "commandrun"]
timestamp: 2026-12-15T05:21:17.945648+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 5
confidence: 1
---
# Summary

The system executed a Node.js script to dump the schema of a local SQLite database. This provides the structural context necessary for performing SQL queries on messages, mailboxes, and related metadata.

## Facts
- The database contains numerous tables including messages, mailboxes, addresses, recipients, attachments, and subjects.
- The 'messages' table contains critical fields: message_id, global_message_id, sender, subject, mailbox, and conversation_id.
- The 'mailboxes' table tracks unread, deleted, and unseen counts alongside change identifiers.
- The command returned exit code 0, indicating successful schema extraction.

## Concepts
- SQLite schema
- database inspection
- relational mapping

## Files
- `/tmp/hermes-verify-mdsql.js`

_Importance: 5 · Confidence: 1_
