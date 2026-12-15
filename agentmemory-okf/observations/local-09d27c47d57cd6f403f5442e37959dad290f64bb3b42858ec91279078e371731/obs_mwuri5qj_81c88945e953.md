---
type: Error
title: Terminal command failure: himalaya envelope list
description: Attempted to list envelopes with invalid syntax
resource: agentmemory://observation/obs_mwuri5qj_81c88945e953
tags: ["CLI syntax error", "himalaya CLI", "command line arguments", "error"]
timestamp: 2026-11-24T14:00:27.019911+00:00
source: agentmemory
session_id: local-09d27c47d57cd6f403f5442e37959dad290f64bb3b42858ec91279078e371731
importance: 3
confidence: 1
---
# Summary

The user attempted to filter himalaya envelopes by date and flag using natural language-like syntax, but the CLI rejected the 'after' argument. The command syntax is invalid for the himalaya CLI tool.

## Facts
- Command executed: himalaya envelope list --account default --page-size 35 after 2026-11-22 and not flag seen
- Error: unexpected argument 'after' found
- Exit code: 2

## Concepts
- CLI syntax error
- himalaya CLI
- command line arguments

_Importance: 3 · Confidence: 1_
