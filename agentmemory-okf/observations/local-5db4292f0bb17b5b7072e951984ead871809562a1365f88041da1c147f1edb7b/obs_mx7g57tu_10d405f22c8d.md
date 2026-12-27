---
type: CommandRun
title: Python verification script fails with ambiguous column error
description: terminal command exited with code 1
resource: agentmemory://observation/obs_mx7g57tu_10d405f22c8d
tags: ["SQL ambiguous column name", "SQLite JOIN", "Python script execution", "commandrun"]
timestamp: 2026-12-03T11:03:27.714494+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

A terminal command executed a Python verification script that failed with a SQLite OperationalError. The SQL query references column "sender" ambiguously because multiple joined tables likely contain a column with that name, causing the database to reject the statement. This indicates a JOIN column aliasing bug in the triage read verification logic.

## Facts
- Command: python3 /tmp/hermes-verify-triage-read.py 2&>1
- Exit code: 1, duration: 1331ms, is_error: true
- Error: sqlite3.OperationalError: ambiguous column name: sender
- Failing query selects m.rowid, m.date_received, m.read, m.conversation_id, a.address AS sender, sub.subject with ORDER BY m.date_received DESC
- Script location: /tmp/hermes-verify-triage-read.py, line 71
- Tool call ID: call-03e4f722-0442-4f13-9ca0-1d908541225e
- Task ID: cron:4146a8cc1cca:e5d518385bd1416c9f72e70b05f39d15

## Concepts
- SQL ambiguous column name
- SQLite JOIN
- Python script execution

## Files
- `/tmp/hermes-verify-triage-read.py`

_Importance: 5 · Confidence: 1_
