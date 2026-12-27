---
type: file_write
title: Wrote Apple Mail triage parsing script
description: Python script to identify emails with empty senders in Mail V10 database
resource: agentmemory://observation/obs_mx7g76tc_9ef662d70bbf
tags: ["Python script", "Apple Mail V10 database parsing", "SQLite query", ".emlx file parsing", "email sender analysis", "file_write"]
timestamp: 2026-12-03T11:04:59.712173+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

A Python script was written to /tmp/hermes-verify-triage-parseall.py that parses Apple Mail's V10 Envelope Index SQLite database and associated .emlx files. It identifies messages with missing sender addresses, filters out known personal and bulk marketing senders, and outputs individual-looking emails with their metadata. The write succeeded with no errors and passed linting.

## Facts
- Tool: write_file, path: /tmp/hermes-verify-triage-parseall.py (resolved: /private/tmp/hermes-verify-triage-parseall.py)
- Bytes written: 3225, lint status: ok, dirs_created: true, verified: true
- Task ID: cron:4146a8cc1cca:e5d518385bd1416c9f72e70b05f39d15, status: ok, no error
- Script connects to SQLite DB at /Users/davec/Library/Mail/V10/MailData/Envelope Index
- Queries messages with empty sender addresses from mailboxes 3, 4, 102 where date_received > 1789277483
- Walks /Users/davec/Library/Mail/V10 to index .emlx files and extracts From headers
- Filters out personal addresses (ME set) and noise/bulk marketing domains, prints individual-looking senders

## Concepts
- Python script
- Apple Mail V10 database parsing
- SQLite query
- .emlx file parsing
- email sender analysis

## Files
- `/tmp/hermes-verify-triage-parseall.py`
- `/private/tmp/hermes-verify-triage-parseall.py`

_Importance: 5 · Confidence: 1_
