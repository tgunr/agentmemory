---
type: CommandRun
title: himalaya envelope list fails with date argument
description: CLI email listing attempt rejected by himalaya for both default and gmail accounts
resource: agentmemory://observation/obs_mxwg8m7q_385b3a8b9060
tags: ["CLI email client", "himalaya envelope list", "date filtering", "commandrun"]
timestamp: 2026-12-20T23:00:20.726308+00:00
source: agentmemory
session_id: local-7d3e7622df5689b2366d21633bac4220db49823cb3bc6e771fbadd3b155e1106
importance: 4
confidence: 1
---
# Summary

A shell loop attempted to list email envelopes for two himalaya accounts using a date range as a positional argument. Himalaya rejected the 'date' argument for both accounts, indicating the envelope list subcommand does not support date filtering via positional args. The command needs to use himalaya's supported options (likely --after/--before or similar) instead of the date range syntax.

## Facts
- Command ran: /opt/homebrew/bin/himalaya envelope list --account {default|gmail} --page-size 40 date 2026-12-19..2026-12-20
- Error returned for both accounts: "unexpected argument 'date' found"
- himalaya envelope list does not accept a positional date argument; date range syntax is unsupported
- Tool wrapper reported status ok, exit_code 0, despite himalaya command erroring
- Duration: 199ms; tool_call_id: call_e4ac48179e1991846f5f677f

## Concepts
- CLI email client
- himalaya envelope list
- date filtering

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
