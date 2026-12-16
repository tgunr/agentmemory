---
type: CommandRun
title: Terminal command failure: himalaya envelope list
description: Attempted to list email envelopes for multiple accounts and dates
resource: agentmemory://observation/obs_mxorsip0_7daafd9bcbc2
tags: ["CLI argument error", "himalaya email client", "shell scripting", "commandrun"]
timestamp: 2026-12-15T14:01:35.652355+00:00
source: agentmemory
session_id: local-4c54a4e81f072474add58765c2ebc60bacbcbfd374b777aa6ceed95d16d83328
importance: 3
confidence: 1
---
# Summary

An attempt to batch list email envelopes using the himalaya CLI failed because the command syntax was invalid. The script tried to pass the date as a direct argument to the list command, which the tool does not support.

## Facts
- Command used: a nested loop iterating through accounts (default, gmail) and dates (2026-12-15, 2026-12-14)
- The command incorrectly passed 'date' as a positional argument to 'himalaya envelope list'
- Error: unexpected argument 'date' found
- Exit code: 2

## Concepts
- CLI argument error
- himalaya email client
- shell scripting

_Importance: 3 · Confidence: 1_
