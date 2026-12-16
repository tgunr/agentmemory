---
type: CommandRun
title: Attempted list envelopes with incorrect syntax
description: Testing himalaya CLI command arguments
resource: agentmemory://observation/obs_muttwf3v_ffa1e2c4c994
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-10-04T13:00:20.728770+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20261004_080010
importance: 2
confidence: 1
---
# Summary

The user attempted to filter envelopes by date using the himalaya CLI. The command failed because the 'after' argument is not supported by the `envelope list` subcommand, indicating a need to check the correct syntax via --help.

## Facts
- The command `himalaya envelope list --after 2026-10-03` failed
- Error message: unexpected argument 'after' found
- The CLI does not recognize 'after' as a valid argument for the list command

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 2 · Confidence: 1_
