---
type: CommandRun
title: Failed himalaya message read command
description: Attempting to read a specific message via CLI
resource: agentmemory://observation/obs_mtsk8n59_a5bb2943e826
tags: ["CLI argument parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T11:02:26.346585+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_060058
importance: 2
confidence: 1
---
# Summary

An attempt to read a specific message using the `himalaya` CLI failed due to incorrect argument syntax. The tool requires the message ID to be passed as a positional argument rather than using a `--id` flag.

## Facts
- The command used was `himalaya message read --account default --id 112099`
- The tool returned a usage error indicating `--id` is an unexpected argument
- Correct syntax is `himalaya message read <--account <NAME>> <ID>...`

## Concepts
- CLI argument parsing
- himalaya CLI

_Importance: 2 · Confidence: 1_
