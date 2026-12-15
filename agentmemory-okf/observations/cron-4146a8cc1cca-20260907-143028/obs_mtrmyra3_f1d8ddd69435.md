---
type: CommandRun
title: Failed email search via Himalaya CLI
description: Attempting to list inbox emails after a specific timestamp
resource: agentmemory://observation/obs_mtrmyra3_f1d8ddd69435
tags: ["CLI query syntax", "email filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T19:30:57.812324+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_143028
importance: 2
confidence: 1
---
# Summary

An attempt was made to filter emails in the inbox using a timestamp-based 'after' query. The Himalaya CLI rejected the query format, suggesting a syntax error in how the 'after' operator is applied to the search string.

## Facts
- Command executed: himalaya envelope list --account default inbox after 2026-09-07T19:00:57
- Error: query parser failed to recognize the 'after' keyword in the current syntax context
- Expected keywords identified by CLI: not, date, before, after, from, to, subject, body, flag

## Concepts
- CLI query syntax
- email filtering
- himalaya CLI

_Importance: 2 · Confidence: 1_
