---
type: CommandRun
title: Query Hermes cron deliveries database
description: Python script execution to inspect recent job deliveries
resource: agentmemory://observation/obs_mxlwi8o9_ee5dc78c6a3f
tags: ["SQLite database", "cron jobs", "job scheduling", "Python sqlite3", "commandrun"]
timestamp: 2026-12-13T13:50:15.657496+00:00
source: agentmemory
session_id: 20261213_073925_1146c6
importance: 3
confidence: 1
---
# Summary

A Python script was executed via terminal to inspect the last 40 entries in the Hermes cron deliveries SQLite database. The script specifically looks for jobs containing 'okf' in their names to inspect their content and status, but no matching records were found in this execution.

## Facts
- Target database: ~/.hermes/cron/deliveries.db
- Query retrieves execution_id, created_at, status, for_failure, content, and job_json
- Filters results for jobs where 'okf' is present in the job name
- The command returned no output (empty output string)

## Concepts
- SQLite database
- cron jobs
- job scheduling
- Python sqlite3

## Files
- `~/.hermes/cron/deliveries.db`

_Importance: 3 · Confidence: 1_
