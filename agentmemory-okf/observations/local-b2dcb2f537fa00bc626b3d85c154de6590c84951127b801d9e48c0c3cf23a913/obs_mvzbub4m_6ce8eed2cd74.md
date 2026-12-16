---
type: CommandRun
title: Himalaya CLI command failure
description: Attempted to list envelopes with a date filter
resource: agentmemory://observation/obs_mvzbub4m_6ce8eed2cd74
tags: ["CLI syntax error", "himalaya CLI", "commandrun"]
timestamp: 2026-11-02T14:01:08.559888+00:00
source: agentmemory
session_id: local-b2dcb2f537fa00bc626b3d85c154de6590c84951127b801d9e48c0c3cf23a913
importance: 2
confidence: 1
---
# Summary

The attempt to list envelopes via the Himalaya CLI failed because 'date' was passed as an unexpected positional argument. The user likely intended to filter by date, but the CLI syntax for filtering is incorrect.

## Facts
- Command used: himalaya envelope list --account default --page-size 50 date 2026-11-02
- Error: unexpected argument 'date' found
- Exit code: 2

## Concepts
- CLI syntax error
- himalaya CLI

_Importance: 2 · Confidence: 1_
