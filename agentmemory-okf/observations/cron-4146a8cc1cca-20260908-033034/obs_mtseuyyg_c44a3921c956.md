---
type: CommandRun
title: Himalaya CLI command failed
description: Attempted to read a specific message via himalaya CLI
resource: agentmemory://observation/obs_mtseuyyg_c44a3921c956
tags: ["CLI syntax error", "positional arguments", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T08:31:50.387908+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_033034
importance: 2
confidence: 1
---
# Summary

The attempt to read a message using the '--id' flag failed because the himalaya CLI expects the ID as a positional argument rather than a flagged one. The command syntax needs to be corrected to provide the ID directly after the account specification.

## Facts
- Command executed: himalaya message read --account default --id 112112
- Error: unexpected argument '--id' found
- Correct usage pattern: himalaya message read <--account <NAME>> <ID>...

## Concepts
- CLI syntax error
- positional arguments
- himalaya CLI

_Importance: 2 · Confidence: 1_
