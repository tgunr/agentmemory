---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list envelopes with filtering and JSON output
resource: agentmemory://observation/obs_mwrwmaih_0a0747ae0f52
tags: ["CLI argument error", "himalaya CLI", "envelope management", "commandrun"]
timestamp: 2026-11-22T14:00:19.381489+00:00
source: agentmemory
session_id: local-8b66bf3ef9e78198fdb9c6455b83ca7f764d20473085d2cd22c03091e7c1c7b9
importance: 2
confidence: 1
---
# Summary

An attempt was made to retrieve a list of envelopes using the himalaya CLI with JSON formatting and specific filters. The command failed because the '--output' argument is not recognized by this subcommand.

## Facts
- Command used: himalaya envelope list --account default --output json --page-size 40 'after 2026-11-19 and not flag seen'
- Exit code: 2
- Error: unexpected argument '--output' found
- The 'himalaya' CLI does not support the '--output' flag for the 'envelope list' subcommand

## Concepts
- CLI argument error
- himalaya CLI
- envelope management

_Importance: 2 · Confidence: 1_
