---
type: CommandRun
title: himalaya envelope list failed with invalid date argument
description: Cron-triggered terminal command errored while listing Gmail envelopes
resource: agentmemory://observation/obs_mxw5iu6i_ceb3257f525a
tags: ["himalaya CLI", "terminal command error", "invalid CLI argument", "commandrun"]
timestamp: 2026-12-20T18:00:21.834874+00:00
source: agentmemory
session_id: local-5e0e7b567c5ee88ecbb7b6ecb1a0a945d56053c2b74b821e8c5b94fb3e7f6316
importance: 3
confidence: 1
---
# Summary

A cron-triggered terminal command attempted to list Gmail email envelopes for December 19 and 20, 2026 using the himalaya CLI. Both invocations failed with exit code 2 because 'date' is not a valid argument for 'himalaya envelope list'. The incorrect date-filtering syntax prevented email enumeration.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-19 -s 100 2&1; echo "=== 12-20 ==="; /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-20 -s 100 2&1
- Both commands failed with exit code 2 and error: unexpected argument 'date' found
- himalaya binary path: /opt/homebrew/bin/himalaya
- Task ID: cron:4146a8cc1cca:a7da2d5fc6774e1dba1d8f0394a5c730; tool call ID: call_d8873a56ababe5a6f88ff019
- Command duration was 360 ms; status: error

## Concepts
- himalaya CLI
- terminal command error
- invalid CLI argument

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
