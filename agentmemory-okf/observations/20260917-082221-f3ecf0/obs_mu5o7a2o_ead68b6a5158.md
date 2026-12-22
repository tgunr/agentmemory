---
type: CommandRun
title: Queried macOS Messages chat.db handle table
description: sqlite3 SELECT on /Users/davec/Library/Messages/chat.db filtering handles by ROWID, 'loveharder', or '936'
resource: agentmemory://observation/obs_mu5o7a2o_ead68b6a5158
tags: ["SQLite database query", "macOS Messages chat.db", "iMessage SMS RCS handle", "commandrun"]
timestamp: 2026-09-17T15:14:21.499232+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

Ran a SQLite query against the local macOS Messages database to inspect handle records matching specific ROWIDs or containing 'loveharder' or '936' in the id field. The result surfaced numerous masked phone numbers with service types (iMessage, SMS, RCS), including an iCloud email handle scarlettlopez936@icloud.com at ROWID 327. This appears to be investigative data exploration of the message handle table.

## Facts
- Command: sqlite3 "/Users/davec/Library/Messages/chat.db" querying handle table (ROWID, id, service, uncanonicalized_id)
- Filters: ROWID IN (1989, 1996, 1501, 1388) OR id LIKE '%loveharder%' OR id LIKE '%936%'
- Output truncated; includes many masked +193**** phone numbers across iMessage, SMS, and RCS services
- Notable match: ROWID 327, id=scarlettlopez936@icloud.com, service=iMessage (matched '%936%')
- Uncanonicalized_id column contains raw identifiers for some records (e.g., 9364421690, 7143936423)

## Concepts
- SQLite database query
- macOS Messages chat.db
- iMessage SMS RCS handle

## Files
- `/Users/davec/Library/Messages/chat.db`

_Importance: 5 · Confidence: 1_
