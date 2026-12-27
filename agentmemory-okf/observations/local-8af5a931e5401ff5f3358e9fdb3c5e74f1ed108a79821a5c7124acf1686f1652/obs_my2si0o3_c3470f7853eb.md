---
type: CommandRun
title: Himalaya envelope list failed: unexpected argument 'date'
description: Attempted to list emails for 2026-12-24
resource: agentmemory://observation/obs_my2si0o3_c3470f7853eb
tags: ["himalaya CLI", "email envelope listing", "CLI argument syntax", "commandrun"]
timestamp: 2026-12-25T09:30:11.811701+00:00
source: agentmemory
session_id: local-8af5a931e5401ff5f3358e9fdb3c5e74f1ed108a79821a5c7124acf1686f1652
importance: 2
confidence: 1
---
# Summary

The himalaya CLI rejected 'date' as a positional argument. The correct syntax likely requires a filter flag rather than a bare date keyword. No emails were retrieved.

## Facts
- Command: himalaya envelope list --account default date 2026-12-24 --page-size 100
- Error: unexpected argument 'date' found
- Exit code 0 despite error message

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument syntax

_Importance: 2 · Confidence: 1_
