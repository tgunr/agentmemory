---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list envelopes for a specific date via terminal
resource: agentmemory://observation/obs_mxnzw9xd_c7d16a235dd6
tags: ["CLI syntax error", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T01:00:41.665442+00:00
source: agentmemory
session_id: local-2871946c0696b39f8d6e5c7391d3057f413020ae229089e3adf0eaf3ede51e82
importance: 3
confidence: 1
---
# Summary

The user tried to list 'himalaya' envelopes for a specific date using a shell command. The CLI rejected the date string as an unexpected argument, indicating a syntax error in how date filtering is implemented in the himalaya tool.

## Facts
- Command executed: himalaya envelope list --account default --page-size 50 "date 2026-12-14" 2&&1 | head -120
- The command failed due to an unexpected argument: 'date 2026-12-14'
- himalaya CLI syntax for filtering by date appears incorrect in the current attempt

## Concepts
- CLI syntax error
- himalaya CLI

_Importance: 3 · Confidence: 1_
