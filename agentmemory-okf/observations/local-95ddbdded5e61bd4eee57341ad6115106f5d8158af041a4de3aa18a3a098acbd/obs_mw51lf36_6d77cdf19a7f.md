---
type: CommandRun
title: Failed Himalaya envelope list command
description: Attempting to list envelopes for a specific date
resource: agentmemory://observation/obs_mw51lf36_6d77cdf19a7f
tags: ["CLI argument parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-11-06T14:00:54.687632+00:00
source: agentmemory
session_id: local-95ddbdded5e61bd4eee57341ad6115106f5d8158af041a4de3aa18a3a098acbd
importance: 2
confidence: 1
---
# Summary

The user attempted to filter the Himalaya envelope list by a specific date using an incorrect syntax. The CLI rejected the 'date' argument, indicating that date filtering likely requires a specific flag or option instead of a positional argument.

## Facts
- Command executed: himalaya envelope list --account default --page-size 30 date 2026-11-06
- Command failed with exit code 2
- Error: unexpected argument 'date' found

## Concepts
- CLI argument parsing
- himalaya CLI

_Importance: 2 · Confidence: 1_
