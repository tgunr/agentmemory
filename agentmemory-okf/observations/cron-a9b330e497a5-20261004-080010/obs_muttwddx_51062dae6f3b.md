---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list envelopes with an invalid 'after' argument
resource: agentmemory://observation/obs_muttwddx_51062dae6f3b
tags: ["CLI syntax error", "himalaya CLI", "commandrun"]
timestamp: 2026-10-04T13:00:18.498055+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20261004_080010
importance: 2
confidence: 1
---
# Summary

An attempt was made to filter envelopes by date using a non-existent 'after' flag in the himalaya CLI. The command failed, indicating the syntax for filtering envelopes needs to be discovered via --help.

## Facts
- Command: himalaya envelope list --account default after 2026-10-03
- Error: unexpected argument 'after' found
- The 'himalaya' CLI does not support an 'after' positional argument for the envelope list command

## Concepts
- CLI syntax error
- himalaya CLI

_Importance: 2 · Confidence: 1_
