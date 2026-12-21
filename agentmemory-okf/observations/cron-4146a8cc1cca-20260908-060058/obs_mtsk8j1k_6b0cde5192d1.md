---
type: CommandRun
title: himalaya message read rejected --id flag
description: Terminal command failed with argument parsing error
resource: agentmemory://observation/obs_mtsk8j1k_6b0cde5192d1
tags: ["CLI argument parsing", "himalaya email client", "positional arguments vs named flags", "commandrun"]
timestamp: 2026-09-08T11:02:21.028792+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_060058
importance: 3
confidence: 1
---
# Summary

The user tried to read email message 112112 using himalaya CLI with a --id flag, but the tool expects message IDs as positional arguments. The failed command revealed the correct syntax where --account is an optional named parameter and IDs follow positionally.

## Facts
- Command attempted: himalaya message read --account default --id 112112 2>&1 | tail -n 80
- Error message: unexpected argument '--id' found
- Correct usage per tool: himalaya message read <--account <NAME>> <ID>...
- Message ID must be supplied as a positional argument, not via --id flag
- Process exit code was 0 despite stderr error output

## Concepts
- CLI argument parsing
- himalaya email client
- positional arguments vs named flags

_Importance: 3 · Confidence: 1_
