---
type: CommandRun
title: Himalaya Gmail envelope search fails to parse --page-size flag
description: Terminal tool call via himalaya CLI
resource: agentmemory://observation/obs_mxzmwo7k_906a8f809111
tags: ["Himalaya CLI", "email search", "CLI argument parsing", "Gmail envelope search", "commandrun"]
timestamp: 2026-12-23T04:30:19.280574+00:00
source: agentmemory
session_id: local-84feabe26f761f2572d6174ea321f96b60a6b2bed2db5e61e82b8f15bf31d5f5
importance: 4
confidence: 1
---
# Summary

A terminal command using the himalaya CLI to search Gmail envelopes failed because --page-size 100 was interpreted as part of the search query string instead of a CLI flag. The himalaya envelope search subcommand does not accept --page-size in that position, causing a query parse error. This prevents automated email retrieval from Gmail in the associated cron task.

## Facts
- Tool: terminal, tool_call_id: call_bfe485a596b5624a2656ff97, task_id: cron:4146a8cc1cca:dc186ad8f37945b99bb07ec80d7a0cf4
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail 'date 2026-12-22' --page-size 100 2>&1 | tail -80
- Error: cannot parse search emails query `date 2026-12-22 --page-size 100`; found '-' expected space between filters, `and`, `or`, or end of input
- The --page-size flag is being consumed as part of the search query rather than as a CLI option
- Tool wrapper reports exit_code: 0 and is_error: false despite the command producing an error message

## Concepts
- Himalaya CLI
- email search
- CLI argument parsing
- Gmail envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
