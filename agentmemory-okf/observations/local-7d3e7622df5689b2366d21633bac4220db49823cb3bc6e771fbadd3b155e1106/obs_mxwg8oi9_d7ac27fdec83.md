---
type: CommandRun
title: himalaya envelope search help displayed
description: Terminal command /opt/homebrew/bin/himalaya envelope search --help
resource: agentmemory://observation/obs_mxwg8oi9_d7ac27fdec83
tags: ["himalaya CLI", "email envelope search", "query DSL", "command-line help", "commandrun"]
timestamp: 2026-12-20T23:00:23.697492+00:00
source: agentmemory
session_id: local-7d3e7622df5689b2366d21633bac4220db49823cb3bc6e771fbadd3b155e1106
importance: 2
confidence: 1
---
# Summary

A terminal command was run to view the help for `himalaya envelope search`. The output documents the subcommand's query DSL for filtering and sorting email envelopes, including condition patterns, boolean operators, and available CLI options. The command completed successfully with exit code 0.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help 2&gt;1 | head -40
- Exit code: 0, status ok, no error
- envelope search searches envelopes for the active account using a shared query DSL
- Query conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft); combined with and, or, not; grouped with parentheses
- Sort syntax: order by <date|from|to|subject> [asc|desc]
- Options: -m/--mailbox, -p/--page (default 1), -s/--page-size (fallback 25), -w/--max-width, -r/--recipient

## Concepts
- himalaya CLI
- email envelope search
- query DSL
- command-line help

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
