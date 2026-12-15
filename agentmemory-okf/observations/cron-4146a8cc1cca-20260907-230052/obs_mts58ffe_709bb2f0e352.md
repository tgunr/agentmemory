---
type: CommandRun
title: Failed email search with Himalaya CLI
description: Attempting to list envelopes using a date-based query
resource: agentmemory://observation/obs_mts58ffe_709bb2f0e352
tags: ["CLI query syntax", "email filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T04:02:22.101867+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_230052
importance: 3
confidence: 1
---
# Summary

An attempt was made to filter emails by date using the Himalaya CLI, but the tool rejected the query syntax. This prevents the retrieval of recent envelopes and requires finding the correct query language for Himalaya.

## Facts
- Command executed: himalaya envelope list -o json 'date after 2026-09-08T02:31:24+00:00'
- The query parser failed to recognize the 'date after' syntax
- Error message indicates a syntax error at the 'after' keyword

## Concepts
- CLI query syntax
- email filtering
- himalaya CLI

_Importance: 3 · Confidence: 1_
