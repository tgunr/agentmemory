---
type: CommandRun
title: Failed himalaya message read command
description: Attempted to read a specific message by ID
resource: agentmemory://observation/obs_mtsk8lsv_fd0e0b37dd56
tags: ["CLI argument parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T11:02:24.588945+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_060058
importance: 2
confidence: 1
---
# Summary

The attempt to read a specific message using the --id flag failed because the 'himalaya' CLI expects the ID as a positional argument rather than a flagged argument. The error message provides the correct syntax for the command.

## Facts
- Command used: himalaya message read --account default --id 112101
- Command failed due to incorrect argument syntax
- Correct usage pattern identified: himalaya message read <--account <NAME>> <ID>...

## Concepts
- CLI argument parsing
- himalaya CLI

_Importance: 2 · Confidence: 1_
