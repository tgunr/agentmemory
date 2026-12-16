---
type: CommandRun
title: Failed Himalaya email search
description: Attempting to fetch email thread via CLI
resource: agentmemory://observation/obs_mtrugz9h_a7fe6d66a7fc
tags: ["CLI query syntax", "email filtering", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T23:01:05.279175+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 3
confidence: 1
---
# Summary

An attempt was made to retrieve an email thread using a numeric ID directly in the query. The Himalaya CLI rejected this because the query syntax requires specific search operators rather than a raw ID.

## Facts
- Command executed: `himalaya envelope thread --account default 112103`
- Error: `cannot parse search emails query 112103`
- Himalaya expects specific filter keywords like `from`, `to`, `subject`, or `body` instead of a raw numeric ID

## Concepts
- CLI query syntax
- email filtering
- himalaya CLI

_Importance: 3 · Confidence: 1_
