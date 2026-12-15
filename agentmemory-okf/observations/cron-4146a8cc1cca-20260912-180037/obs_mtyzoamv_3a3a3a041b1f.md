---
type: CommandRun
title: Failed Himalaya envelope list query
description: Attempted to list emails after a specific timestamp
resource: agentmemory://observation/obs_mtyzoamv_3a3a3a041b1f
tags: ["CLI error parsing", "himalaya CLI", "email envelope search", "ISO8601 timestamp formatting", "commandrun"]
timestamp: 2026-09-12T23:01:07.920872+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_180037
importance: 3
confidence: 1
---
# Summary

An attempt to list email envelopes using the himalaya CLI failed because the search query parser could not handle the ISO8601 timestamp without proper escaping or a different syntax. This prevents retrieving recent email envelopes for investigation.

## Facts
- Command used: himalaya envelope list --account default after 2026-09-12T22:32:42Z
- Error: parser expected a backslash at the end of the timestamp input
- The query syntax for 'after' in himalaya is invalid or incorrectly formatted

## Concepts
- CLI error parsing
- himalaya CLI
- email envelope search
- ISO8601 timestamp formatting

_Importance: 3 · Confidence: 1_
