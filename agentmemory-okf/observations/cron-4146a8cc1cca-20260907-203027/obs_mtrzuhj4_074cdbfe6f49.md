---
type: CommandRun
title: Failed Himalaya message read command
description: Attempting to read a specific message via Himalaya CLI
resource: agentmemory://observation/obs_mtrzuhj4_074cdbfe6f49
tags: ["CLI argument parsing", "himalaya cli", "commandrun"]
timestamp: 2026-09-08T01:31:33.541837+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_203027
importance: 2
confidence: 1
---
# Summary

The attempt to read a specific Himalaya message failed because the --id flag was used incorrectly. The CLI expects the ID to be a positional argument rather than a flagged argument.

## Facts
- Command used: himalaya message read --account default --id 112108
- Error: unexpected argument '--id' found
- Correct usage pattern: himalaya message read <--account <NAME>> <ID>...

## Concepts
- CLI argument parsing
- himalaya cli

_Importance: 2 · Confidence: 1_
