---
type: CommandRun
title: Himalaya CLI command failure
description: Attempted to list envelopes by date
resource: agentmemory://observation/obs_mwrwmfrt_6f94b85e534b
tags: ["CLI argument error", "himalaya cli", "commandrun"]
timestamp: 2026-11-22T14:00:26.197245+00:00
source: agentmemory
session_id: local-8b66bf3ef9e78198fdb9c6455b83ca7f764d20473085d2cd22c03091e7c1c7b9
importance: 2
confidence: 1
---
# Summary

The attempt to filter himalaya envelopes by date via the command line failed because 'date' is not a valid argument for the envelope list command. The CLI syntax requires checking the help documentation to find the correct way to filter by date.

## Facts
- Command used: himalaya envelope list --account default date 2026-11-22
- The CLI returned error: unexpected argument 'date' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya cli

_Importance: 2 · Confidence: 1_
