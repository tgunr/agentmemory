---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list email envelopes for a specific date
resource: agentmemory://observation/obs_mxnywc58_09be7fc8614b
tags: ["CLI argument error", "himalaya CLI", "email envelope", "commandrun"]
timestamp: 2026-12-15T00:32:44.924931+00:00
source: agentmemory
session_id: local-63ef0e08c64efce856783310363a6b6ed2855b0b4c19d5146dffdd0408066ed2
importance: 3
confidence: 1
---
# Summary

The user attempted to filter himalaya envelope list results by a date string passed as a positional argument. The command failed because the 'himalaya' CLI does not accept 'date YYYY-MM-DD' as a direct argument in this manner.

## Facts
- Command: himalaya envelope list --account default --page-size 30 'date 2026-12-14'
- Error: unexpected argument 'date 2026-12-14' found
- The error occurred for both 'default' and 'gmail' accounts

## Concepts
- CLI argument error
- himalaya CLI
- email envelope

_Importance: 3 · Confidence: 1_
