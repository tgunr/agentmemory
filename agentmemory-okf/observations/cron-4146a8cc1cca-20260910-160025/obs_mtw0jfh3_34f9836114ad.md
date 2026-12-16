---
type: CommandRun
title: Himalaya CLI query error
description: Attempting to list email envelopes with timestamp filter
resource: agentmemory://observation/obs_mtw0jfh3_34f9836114ad
tags: ["CLI query syntax", "email envelope filtering", "Himalaya CLI", "commandrun"]
timestamp: 2026-09-10T21:02:01.999758+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_160025
importance: 3
confidence: 1
---
# Summary

The attempt to filter email envelopes using a timestamp string via the Himalaya CLI failed. The CLI's query parser rejected the 'after' syntax, indicating an incorrect query format for the search parameter.

## Facts
- Command: himalaya -o json envelope list --account default "after 2026-09-10T20:31:00Z"
- Error: cannot parse search emails query due to unexpected end of input
- The parser expected a backslash or different syntax for the timestamp query

## Concepts
- CLI query syntax
- email envelope filtering
- Himalaya CLI

_Importance: 3 · Confidence: 1_
