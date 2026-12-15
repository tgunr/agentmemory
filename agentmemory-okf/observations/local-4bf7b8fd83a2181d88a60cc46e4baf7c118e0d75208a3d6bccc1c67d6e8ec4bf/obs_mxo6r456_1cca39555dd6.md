---
type: Error
title: Terminal command timeout
description: himalaya envelope list command exceeded 240s limit
resource: agentmemory://observation/obs_mxo6r456_1cca39555dd6
tags: ["CLI timeout", "himalaya CLI", "envelope listing", "error"]
timestamp: 2026-12-15T04:12:38.202313+00:00
source: agentmemory
session_id: local-4bf7b8fd83a2181d88a60cc46e4baf7c118e0d75208a3d6bccc1c67d6e8ec4bf
importance: 3
confidence: 1
---
# Summary

The attempt to list email envelopes via the himalaya CLI timed out after the 240s limit was reached. The command was unable to complete the listing for both the default and gmail accounts.

## Facts
- Command attempted to list envelopes for 'default' and 'gmail' accounts using himalaya CLI
- Exit code 124 indicates a timeout occurred
- Execution duration was 240,296ms (approx 240s)
- Tool input included specific redirection to /tmp/himalaya-default.err and /tmp/himalaya-gmail.err

## Concepts
- CLI timeout
- himalaya CLI
- envelope listing

## Files
- `/tmp/himalaya-default.err`
- `/tmp/himalaya-gmail.err`

_Importance: 3 · Confidence: 1_
