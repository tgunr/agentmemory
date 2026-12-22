---
type: CommandRun
title: himalaya envelope list --help
description: Inspected email CLI options via terminal
resource: agentmemory://observation/obs_mxwlldiq_7d3a610f1cb9
tags: ["himalaya CLI", "email envelope list", "terminal command help", "commandrun"]
timestamp: 2026-12-21T01:30:14.066014+00:00
source: agentmemory
session_id: local-03c774395329fad06c0d1f394c193ffaa98399e24964101111875c54597a8705
importance: 2
confidence: 1
---
# Summary

A terminal command displayed the help output for `himalaya envelope list`, confirming its CLI flags and behavior for listing email envelopes. The command completed successfully with exit code 0 in 188ms.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help 2>&1 | head -50
- Exit code: 0, duration: 188ms, status: ok
- Lists envelopes for the active account, ordered by date descending; filtering/sorting uses `envelope search` DSL
- Options include -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient, --has-attachment, -c/--config, -a/--account
- Default page size fallback is 25; HIMALAYA_CONFIG env var supported

## Concepts
- himalaya CLI
- email envelope list
- terminal command help

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
