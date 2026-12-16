---
type: CommandRun
title: Explore Hermes cron directory and database schema
description: Inspecting output files and SQLite schema in ~/.hermes/cron
resource: agentmemory://observation/obs_mxlwhwum_8c3946e087a7
tags: ["SQLite schema", "cron job output", "database inspection", "file system structure", "commandrun"]
timestamp: 2026-12-13T13:50:00.334539+00:00
source: agentmemory
session_id: 20261213_073925_1146c6
importance: 4
confidence: 1
---
# Summary

The user inspected the file structure and database schema within the Hermes cron directory. This provides visibility into how job outputs are archived and the structure of the delivery tracking database.

## Facts
- The directory ~/.hermes/cron/output contains several subdirectories with hex-named folders (e.g., 173bdc84c4f1).
- Markdown reports are stored in output/{id}/{timestamp}.md format.
- The deliveries.db contains two tables: 'deliveries' and 'delivery_tombstones'.
- 'deliveries' table schema includes: execution_id, job_json, content, for_failure, status, owner_process_id, owner_pid, owner_started_at, created_at, finished_at, and error.

## Concepts
- SQLite schema
- cron job output
- database inspection
- file system structure

## Files
- `~/.hermes/cron/deliveries.db`

_Importance: 4 · Confidence: 1_
