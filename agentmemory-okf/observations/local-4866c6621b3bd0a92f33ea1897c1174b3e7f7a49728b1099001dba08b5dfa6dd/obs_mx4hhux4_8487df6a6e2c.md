---
type: FileRead
title: Read nightly log for consolidated-okf
description: Inspecting nightly.log for error patterns
resource: agentmemory://observation/obs_mx4hhux4_8487df6a6e2c
tags: ["connection refused", "error logging", "urlopen error", "Errno 61", "fileread"]
timestamp: 2026-12-01T09:17:58.600648+00:00
source: agentmemory
session_id: local-4866c6621b3bd0a92f33ea1897c1174b3e7f7a49728b1099001dba08b5dfa6dd
importance: 4
confidence: 1
---
# Summary

The user read the tail end of the nightly log to investigate processing status. The log reveals a series of connection refused errors (Errno 61) when attempting to process hermes markdown files, suggesting a network or service availability issue.

## Facts
- Log file path: /Users/davec/data/consolidated-okf/nightly.log
- Error pattern identified: multiple "FAIL" entries with "HTTP 0 <urlopen error [Errno 61] Connection refused>"
- Failures occur on hermes__*.md files
- Metrics tracked: unified_docs, hermes_sessions, kilo_tasks, indexed, skipped, failed

## Concepts
- connection refused
- error logging
- urlopen error
- Errno 61

## Files
- `/Users/davec/data/consolidated-okf/nightly.log`

_Importance: 4 · Confidence: 1_
