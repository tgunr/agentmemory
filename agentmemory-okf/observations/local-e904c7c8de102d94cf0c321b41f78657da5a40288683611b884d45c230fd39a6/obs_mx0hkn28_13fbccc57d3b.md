---
type: CommandRun
title: Himalaya CLI command failed
description: Attempted to list envelopes with an invalid 'date' argument
resource: agentmemory://observation/obs_mx0hkn28_13fbccc57d3b
tags: ["CLI argument error", "himalaya cli", "envelope management", "commandrun"]
timestamp: 2026-11-28T14:09:03.680119+00:00
source: agentmemory
session_id: local-e904c7c8de102d94cf0c321b41f78657da5a40288683611b884d45c230fd39a6
importance: 3
confidence: 1
---
# Summary

The user attempted to list mail envelopes using the Himalaya CLI, but the command was syntactically incorrect because 'date' was passed as a positional argument rather than a valid option. The CLI returned a usage error indicating 'date' is an unexpected argument.

## Facts
- Command executed: command -v himalaya; himalaya envelope list --account default --page-size 30 date 2026-11-28
- The 'himalaya' binary is located at /opt/homebrew/bin/himalaya
- The command failed with exit code 2 due to an unexpected argument 'date'

## Concepts
- CLI argument error
- himalaya cli
- envelope management

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
