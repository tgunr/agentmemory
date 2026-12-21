---
type: CommandRun
title: himalaya message read failed: stray "id" keyword invalid
description: CLI rejected "id 112095" as positional ID arguments
resource: agentmemory://observation/obs_mtriq69x_63b5edf3284d
tags: ["himalaya CLI", "email reading", "CLI argument parsing", "command syntax error", "commandrun"]
timestamp: 2026-09-07T17:32:18.879762+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_123009
importance: 2
confidence: 1
---
# Summary

The agent attempted to read email 112095 via the himalaya CLI but included a literal "id" keyword before the number, which himalaya parsed as a positional ID argument and rejected as non-numeric. The read did not occur; the command must be re-run with the message number passed directly as the positional ID.

## Facts
- Command run: himalaya message read --account default id 112095 (timeout 60s)
- Error: invalid value 'id' for '<ID>...': invalid digit found in string
- himalaya treats all positionals as numeric IDs, so the literal word "id" was parsed as an ID and failed
- Suggested fix: himalaya message read --account default 112095
- Wrapper reported exit_code 0 despite the himalaya error message

## Concepts
- himalaya CLI
- email reading
- CLI argument parsing
- command syntax error

_Importance: 2 · Confidence: 1_
