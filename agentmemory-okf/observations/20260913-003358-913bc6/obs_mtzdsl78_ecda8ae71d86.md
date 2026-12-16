---
type: Error
title: Python script failed during usage audit
description: Analyzing usage_audit.jsonl for token distribution
resource: agentmemory://observation/obs_mtzdsl78_ecda8ae71d86
tags: ["JSONL parsing", "token usage audit", "Python TypeError", "data aggregation", "error"]
timestamp: 2026-09-13T05:36:22.863998+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 3
confidence: 1
---
# Summary

The user attempted to run a Python script to audit LLM usage via a JSONL log file. The execution failed because some log entries contain 'None' values for token counts, causing a type mismatch during arithmetic operations.

## Facts
- The script attempted to aggregate token usage by job_id from /Users/davec/.hermes/cron/usage_audit.jsonl
- A TypeError occurred: unsupported operand type(s) for +=: 'int' and 'NoneType'
- The error was triggered at line 21 during token summation

## Concepts
- JSONL parsing
- token usage audit
- Python TypeError
- data aggregation

## Files
- `/Users/davec/.hermes/cron/usage_audit.jsonl`

_Importance: 3 · Confidence: 1_
