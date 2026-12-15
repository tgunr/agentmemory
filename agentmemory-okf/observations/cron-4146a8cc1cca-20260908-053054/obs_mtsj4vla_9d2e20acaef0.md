---
type: CommandRun
title: Failed email search with himalaya
description: Attempted to list envelopes after a specific timestamp
resource: agentmemory://observation/obs_mtsj4vla_9d2e20acaef0
tags: ["CLI syntax error", "email search query", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T10:31:31.051132+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_053054
importance: 2
confidence: 1
---
# Summary

An attempt to list emails from a specific time using the himalaya CLI failed due to a syntax error in the search query. The parser requires an escape character or different formatting for the timestamp-based search.

## Facts
- Command executed: himalaya envelope list --account default after 2026-09-08T10:03:03Z
- Error: parser expected a backslash at the end of the query string
- The search query syntax for the 'after' filter is incorrectly formatted for the himalaya CLI

## Concepts
- CLI syntax error
- email search query
- himalaya CLI

_Importance: 2 · Confidence: 1_
