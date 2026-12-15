---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempting to list email envelopes for a specific date
resource: agentmemory://observation/obs_mxnrim2b_3d7ac0e73b7f
tags: ["CLI argument error", "himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-14T21:06:07.283577+00:00
source: agentmemory
session_id: local-2f3b87b154ce50c6b7a93e6d4da548a26b15116c4b8a993729fbb5c73c2f2fa3
importance: 3
confidence: 1
---
# Summary

The agent attempted to list email envelopes for 2026-12-14 using the himalaya CLI for both default and gmail accounts. Both attempts failed because the date argument was passed incorrectly, causing a CLI usage error.

## Facts
- Command used: himalaya envelope list --account [default|gmail] --page-size 100 "date 2026-12-14"
- Error: unexpected argument 'date 2026-12-14' found
- The syntax for filtering by date in the himalaya CLI is incorrect

## Concepts
- CLI argument error
- himalaya CLI
- email envelope listing

## Files
- `/tmp/herr1.txt`
- `/tmp/herr2.txt`

_Importance: 3 · Confidence: 1_
