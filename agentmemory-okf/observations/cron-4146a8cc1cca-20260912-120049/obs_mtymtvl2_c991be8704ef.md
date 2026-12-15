---
type: CommandRun
title: himalaya envelope list failed
description: Attempting to list emails after a specific timestamp
resource: agentmemory://observation/obs_mtymtvl2_c991be8704ef
tags: ["CLI query syntax", "email search query", "himalaya CLI", "commandrun"]
timestamp: 2026-09-12T17:01:33.344105+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_120049
importance: 3
confidence: 1
---
# Summary

The attempt to list recent email envelopes using the himalaya CLI failed due to a syntax error in the search query. The parser failed to handle the timestamp format provided in the 'after' clause.

## Facts
- Command: himalaya envelope list --account default after 2026-09-12T16:31 2>&1 | tail -30
- Error: cannot parse search emails query `after 2026-09-12T16:31`
- Parsing error indicates an expected backslash or malformed syntax in the date/time string

## Concepts
- CLI query syntax
- email search query
- himalaya CLI

_Importance: 3 · Confidence: 1_
