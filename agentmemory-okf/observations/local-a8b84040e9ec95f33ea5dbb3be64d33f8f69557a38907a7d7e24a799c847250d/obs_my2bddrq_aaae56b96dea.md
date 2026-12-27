---
type: CommandRun
title: Hermes cron deliveries database schema inspected
description: sqlite3 query on ~/.hermes/cron/deliveries.db showing deliveries table structure and row count
resource: agentmemory://observation/obs_my2bddrq_aaae56b96dea
tags: ["SQLite database schema", "cron delivery tracking", "Hermes cron system", "commandrun"]
timestamp: 2026-12-25T01:30:42.038917+00:00
source: agentmemory
session_id: local-a8b84040e9ec95f33ea5dbb3be64d33f8f69557a38907a7d7e24a799c847250d
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the Hermes cron delivery SQLite database, revealing the deliveries table schema with 11 columns including status tracking and error fields. The database contains 232 total deliveries with status values constrained to pending, delivering, delivered, failed, unknown, or suppressed.

## Facts
- Database path: ~/.hermes/cron/deliveries.db
- Table: deliveries with columns execution_id (TEXT PRIMARY KEY), job_json (TEXT NOT NULL), content (TEXT NOT NULL), for_failure (INTEGER DEFAULT 0), status (TEXT CHECK constraint), owner_process_id (TEXT), owner_pid (INTEGER), owner_started_at (INTEGER), created_at (TEXT NOT NULL), finished_at (TEXT), error (TEXT)
- Status constraint values: pending, delivering, delivered, failed, unknown, suppressed
- Total delivery count: 232 rows
- Query searched for 'past due' or 'VoIP' content with no visible matches returned

## Concepts
- SQLite database schema
- cron delivery tracking
- Hermes cron system

## Files
- `~/.hermes/cron/deliveries.db`

_Importance: 3 · Confidence: 1_
