---
type: CommandRun
title: Listed Hermes cron directory contents
description: Inspected ~/.hermes/cron and profile cron directories
resource: agentmemory://observation/obs_mxz1njsr_9d440d9823cb
tags: ["Hermes cron", "directory listing", "commandrun"]
timestamp: 2026-12-22T18:35:21.723683+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 2
confidence: 1
---
# Summary

A diagnostic listing showed the Hermes cron directory has many job, state, database, and backup artifacts. The follow-up file count returned 60 matching files across the main and profile cron directories.

## Facts
- ~/.hermes/cron contains jobs.json, deliveries.db, executions.db, notepad.db, output, external-workers, admissions, catch_up_occurrences, dispatch_held.json, and multiple state/backup files.
- Found 60 files under ~/.hermes/cron and ~/.hermes/profiles/*/cron at max depth 1.
- Command completed successfully with exit code 0.

## Concepts
- Hermes cron
- directory listing

## Files
- `~/.hermes/cron`

_Importance: 2 · Confidence: 1_
