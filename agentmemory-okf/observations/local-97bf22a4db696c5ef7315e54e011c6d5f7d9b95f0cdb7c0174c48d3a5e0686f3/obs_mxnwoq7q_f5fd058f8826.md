---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempting to list emails for specific accounts by date
resource: agentmemory://observation/obs_mxnwoq7q_f5fd058f8826
tags: ["CLI syntax error", "himalaya CLI", "envelope list", "commandrun"]
timestamp: 2026-12-14T23:30:50.678783+00:00
source: agentmemory
session_id: local-97bf22a4db696c5ef7315e54e011c6d5f7d9b95f0cdb7c0174c48d3a5e0686f3
importance: 3
confidence: 1
---
# Summary

The attempt to list email envelopes using the 'date' argument in the himalaya CLI failed because 'date' is not a valid argument for the 'envelope list' command. The tool output indicates the command syntax needs to be corrected using the provided help instructions.

## Facts
- Command used: himalaya envelope list --account [account] date [date]
- Error message: unexpected argument 'date' found
- Accounts targeted: 'default' and 'gmail'

## Concepts
- CLI syntax error
- himalaya CLI
- envelope list

_Importance: 3 · Confidence: 1_
