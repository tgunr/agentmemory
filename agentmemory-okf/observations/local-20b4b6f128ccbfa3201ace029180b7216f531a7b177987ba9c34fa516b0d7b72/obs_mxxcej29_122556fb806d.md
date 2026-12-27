---
type: CommandRun
title: himalaya envelope list fails with unexpected argument 'after'
description: Terminal command returned exit code 2 after 361ms
resource: agentmemory://observation/obs_mxxcej29_122556fb806d
tags: ["CLI argument validation", "himalaya email client", "commandrun"]
timestamp: 2026-12-21T14:00:44.289035+00:00
source: agentmemory
session_id: local-20b4b6f128ccbfa3201ace029180b7216f531a7b177987ba9c34fa516b0d7b72
importance: 3
confidence: 1
---
# Summary

The terminal executed a himalaya CLI command to list envelopes but failed because the 'after' positional argument is not supported by the 'envelope list' subcommand. The process exited with code 2 in 361 ms, printing a usage message suggesting '--help'. No files were modified.

## Facts
- Command: himalaya envelope list --account default --page-size 20 after 2026-12-18
- Error: unexpected argument 'after' found
- Exit code: 2, is_error: true, duration: 361 ms
- Tool call ID: call_feaabdcbfe8544298837fc489fef71d3

## Concepts
- CLI argument validation
- himalaya email client

_Importance: 3 · Confidence: 1_
