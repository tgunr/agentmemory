---
type: Error
title: Terminal Command Failure: Himalaya CLI Syntax Error
description: Attempted to list envelope items using incorrect himalaya argument order
resource: agentmemory://observation/obs_mx3c53rl_fa410beca35e
tags: ["CLI syntax error", "himalaya CLI", "command line arguments", "error"]
timestamp: 2026-11-30T14:00:19.281642+00:00
source: agentmemory
session_id: local-c14787bcb7fb73bf86111f675c9a0b155fe83c678631300fda8215ca3a231b33
importance: 3
confidence: 1
---
# Summary

The attempt to use the Himalaya CLI failed because the '--output' flag was placed before the command. The CLI parser rejected the command due to invalid argument ordering.

## Facts
- Command executed: himalaya --output json envelope list --account default --page-size 25 after 2026-11-28
- Error message: unexpected argument '--output' found
- Exit code: 2

## Concepts
- CLI syntax error
- himalaya CLI
- command line arguments

_Importance: 3 · Confidence: 1_
