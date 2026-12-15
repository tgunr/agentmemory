---
type: file_write
title: Create diagnostic script to filter recent JSON envelopes
description: Writing /tmp/parse.py to inspect temporal data in /tmp/recent.json
resource: agentmemory://observation/obs_mtf788ln_6fdc4d468265
tags: ["JSON parsing", "ISO 8601 datetime", "Timezone handling", "Data filtering", "file_write"]
timestamp: 2026-08-30T02:37:12.198658+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_213011
importance: 3
confidence: 1
---
# Summary

A Python script was created to debug or inspect the contents of /tmp/recent.json. It filters entries based on a specific UTC marker to distinguish between old and new data envelopes.

## Facts
- Script parses /tmp/recent.json to identify envelopes newer than 2026-08-30 02:04:35 UTC
- Uses datetime.fromisoformat with string replacement for parsing 'date' fields
- Handles timezone-naive datetime objects by forcing UTC
- Outputs counts of total vs. new envelopes and detailed metadata (id, date, sender, subject)

## Concepts
- JSON parsing
- ISO 8601 datetime
- Timezone handling
- Data filtering

## Files
- `/tmp/parse.py`
- `/tmp/recent.json`

_Importance: 3 · Confidence: 1_
