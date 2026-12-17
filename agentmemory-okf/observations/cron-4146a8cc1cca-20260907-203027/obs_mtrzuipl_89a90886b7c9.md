---
type: CommandRun
title: Failed himalaya message read command
description: Attempted to read a specific message by ID using himalaya CLI
resource: agentmemory://observation/obs_mtrzuipl_89a90886b7c9
tags: ["CLI syntax error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T01:31:35.093019+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_203027
importance: 2
confidence: 1
---
# Summary

An attempt to retrieve a specific message via the himalaya CLI failed because the --id flag was used incorrectly. The command syntax requires the ID to be a positional argument rather than a flagged argument.

## Facts
- Command used: himalaya message read --account default --id 112101
- The CLI returned an error: unexpected argument '--id'
- Correct usage pattern is: himalaya message read <--account <NAME>> <ID>...

## Concepts
- CLI syntax error
- himalaya CLI

_Importance: 2 · Confidence: 1_
