---
type: CommandRun
title: Himalaya email search query failed due to syntax error
description: Cron task searching Gmail with malformed query
resource: agentmemory://observation/obs_mxwjgqpw_dc37d661a388
tags: ["himalaya CLI", "email search query syntax", "cron job", "commandrun"]
timestamp: 2026-12-21T00:30:38.660883+00:00
source: agentmemory
session_id: local-2814a9d36deaa12237bb17b6c1cad46c90cc32fead3ac63a5a1d9b062aca1f14
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to search Gmail emails using the himalaya CLI but failed because the -s 100 limit flag was placed directly after the date filter without a separating keyword like `and`. The himalaya query parser requires filters to be separated by `and`, `or`, or end of input. Despite the parse error, the shell reported exit code 0.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail after 2026-12-18 -s 100 order by date desc
- Error: cannot parse search emails query - found '-' expected space between filters, `and`, `or`, or end of input
- The -s 100 limit flag was placed directly after the date filter without a separator keyword
- Exit code: 0, duration: 648ms, task ID: cron:4146a8cc1cca:af54b76aff3a49b6aaeff88ee9026a71

## Concepts
- himalaya CLI
- email search query syntax
- cron job

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
