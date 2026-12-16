---
type: CommandRun
title: Attempted himalaya envelope list with invalid date argument
description: Running shell command to list envelopes for specific dates
resource: agentmemory://observation/obs_mxonhjkt_1c9d071b0d51
tags: ["CLI argument error", "himalaya CLI", "envelope list", "commandrun"]
timestamp: 2026-12-15T12:01:05.117289+00:00
source: agentmemory
session_id: local-9e27fb11fdf2ef9d17433c21330bf45e8b8664d3c0a8ae378db6a44a3ff408a3
importance: 3
confidence: 1
---
# Summary

The user attempted to filter envelope listings by date using a 'date' argument in the himalaya CLI. The command failed because the 'date' parameter is not a valid argument for the 'envelope list' subcommand.

## Facts
- Command attempted: himalaya envelope list --account default --page-size 30 date 2026-12-15 --output json
- The 'date' argument is rejected by the himalaya CLI
- CLI error: unexpected argument 'date' found

## Concepts
- CLI argument error
- himalaya CLI
- envelope list

_Importance: 3 · Confidence: 1_
