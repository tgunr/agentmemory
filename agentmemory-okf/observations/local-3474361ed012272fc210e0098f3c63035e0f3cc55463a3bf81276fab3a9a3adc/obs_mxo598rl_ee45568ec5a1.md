---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list email envelopes for a specific date
resource: agentmemory://observation/obs_mxo598rl_ee45568ec5a1
tags: ["CLI argument error", "himalaya CLI", "email envelope", "commandrun"]
timestamp: 2026-12-15T03:30:44.769092+00:00
source: agentmemory
session_id: local-3474361ed012272fc210e0098f3c63035e0f3cc55463a3bf81276fab3a9a3adc
importance: 3
confidence: 1
---
# Summary

The user attempted to list email envelopes using the himalaya CLI with a 'date' argument. The command failed because 'date' is not a valid argument for the 'envelope list' subcommand, indicating incorrect CLI syntax.

## Facts
- Command used: himalaya --account default envelope list date 2026-12-14
- Error: unexpected argument 'date' found
- Error occurred for both 'default' and 'gmail' accounts

## Concepts
- CLI argument error
- himalaya CLI
- email envelope

_Importance: 3 · Confidence: 1_
