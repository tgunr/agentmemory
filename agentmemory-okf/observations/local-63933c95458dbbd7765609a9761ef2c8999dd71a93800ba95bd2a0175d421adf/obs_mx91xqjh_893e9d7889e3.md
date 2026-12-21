---
type: Error
title: himalaya envelope list rejects "date" argument (exit 2)
description: Cron mail-check task failed due to invalid CLI syntax
resource: agentmemory://observation/obs_mx91xqjh_893e9d7889e3
tags: ["himalaya CLI", "email envelope listing", "cron job failure", "invalid CLI argument", "exit code 2", "error"]
timestamp: 2026-12-04T14:01:16.445254+00:00
source: agentmemory
session_id: local-63933c95458dbbd7765609a9761ef2c8999dd71a93800ba95bd2a0175d421adf
importance: 4
confidence: 1
---
# Summary

A scheduled cron job attempted to list emails for 2026-12-04 and 2026-12-03 using himalaya with a positional "date" argument, which the CLI does not support. Both calls returned exit code 2 with a usage hint. The command must be corrected by inspecting `himalaya envelope list --help` for the proper date/filter flag so the cron mail-check can succeed.

## Facts
- Command run: himalaya envelope list --account default date 2026-12-04; himalaya envelope list --account default date 2026-12-03
- Both invocations failed with exit code 2
- Error: "unexpected argument 'date' found"; usage shown is "himalaya envelope list [OPTIONS]"
- Tool: terminal, timeout 45 seconds, call_d938c930f81d46f6ae56827db0d090df
- Task ID: cron:a9b330e497a5:f3f80306c7cb441f850d27c5cc2b898d
- Duration 69ms; no mail data was retrieved for either date

## Concepts
- himalaya CLI
- email envelope listing
- cron job failure
- invalid CLI argument
- exit code 2

_Importance: 4 · Confidence: 1_
