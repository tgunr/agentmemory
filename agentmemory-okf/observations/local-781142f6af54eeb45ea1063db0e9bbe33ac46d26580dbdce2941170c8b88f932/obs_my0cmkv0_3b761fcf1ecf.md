---
type: Error
title: Himalaya envelope list rejected 'date' argument
description: Cron email-fetch task failed due to invalid CLI argument
resource: agentmemory://observation/obs_my0cmkv0_3b761fcf1ecf
tags: ["Himalaya CLI", "email envelope listing", "CLI argument error", "error"]
timestamp: 2026-12-23T16:30:18.396030+00:00
source: agentmemory
session_id: local-781142f6af54eeb45ea1063db0e9bbe33ac46d26580dbdce2941170c8b88f932
importance: 4
confidence: 1
---
# Summary

A cron task attempted to list Gmail envelopes for 2026-12-23 by passing 'date 2026-12-23' as positional arguments to himalaya envelope list. The CLI rejected 'date' as an unexpected argument, printing usage help instead of returning envelopes. The correct approach likely requires a query filter or date-range flag supported by himalaya.

## Facts
- Command: himalaya envelope list --account gmail --page-size 60 date 2026-12-23
- Error: unexpected argument 'date' found
- Exit code reported 0 but stderr contained usage error
- Himalaya envelope list does not accept positional 'date' argument

## Concepts
- Himalaya CLI
- email envelope listing
- CLI argument error

_Importance: 4 · Confidence: 1_
