---
type: CommandRun
title: Failed himalaya message read command
description: Attempted to read a specific message via CLI
resource: agentmemory://observation/obs_mtsohpvb_2e3e60f0cfa4
tags: ["CLI syntax error", "positional arguments", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T13:01:28.190941+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_080015
importance: 2
confidence: 1
---
# Summary

The attempt to read a specific message using the --id flag failed because the himalaya CLI expects the message ID as a positional argument rather than a flagged argument. The command syntax needs to be corrected to follow the usage pattern indicated by the error message.

## Facts
- Command used: himalaya message read --account default --id 112112
- Error: unexpected argument '--id' found
- Correct syntax requires ID as a positional argument: himalaya message read <--account <NAME>> <ID>...

## Concepts
- CLI syntax error
- positional arguments
- himalaya CLI

_Importance: 2 · Confidence: 1_
