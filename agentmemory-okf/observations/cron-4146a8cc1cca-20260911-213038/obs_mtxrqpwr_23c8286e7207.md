---
type: CommandRun
title: Himalaya envelope list command failed
description: Attempting to list email envelopes for a specific date range
resource: agentmemory://observation/obs_mtxrqpwr_23c8286e7207
tags: ["CLI query syntax", "email filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-12T02:31:17.913979+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260911_213038
importance: 2
confidence: 1
---
# Summary

The attempt to list emails using a range syntax (..) failed because the himalaya CLI does not support this specific format. The user needs to use valid query operators like 'after' or 'before' to filter by date.

## Facts
- Command used: himalaya envelope list --account default 2026-09-12..2026-09-13
- Error: invalid query syntax for date range
- Expected query keywords: not, date, before, after, from, to, subject, body, flag

## Concepts
- CLI query syntax
- email filtering
- himalaya CLI

_Importance: 2 · Confidence: 1_
