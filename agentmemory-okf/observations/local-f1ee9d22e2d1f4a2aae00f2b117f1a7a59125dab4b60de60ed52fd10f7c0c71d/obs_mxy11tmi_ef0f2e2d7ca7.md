---
type: CommandRun
title: himalaya email CLI list/search commands failed due to syntax errors
description: Terminal command attempted to query emails via himalaya envelope subcommands
resource: agentmemory://observation/obs_mxy11tmi_ef0f2e2d7ca7
tags: ["himalaya CLI email client", "envelope list subcommand", "envelope search query syntax", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-22T01:30:41.850945+00:00
source: agentmemory
session_id: local-f1ee9d22e2d1f4a2aae00f2b117f1a7a59125dab4b60de60ed52fd10f7c0c71d
importance: 4
confidence: 1
---
# Summary

An attempt to list and search emails using the himalaya CLI failed because of incorrect argument syntax. The envelope list command rejects a bare date argument, and the envelope search command cannot parse --page-size when it is embedded inside the quoted query string. This matters for correctly scripting email retrieval with himalaya.

## Facts
- Command ran: himalaya envelope list --account default date 2026-12-21 --page-size 50
- First failure: error: unexpected argument 'date' found — envelope list does not accept date as a positional argument
- Second failure: cannot parse search emails query `after 2026-12-20 --page-size 20` — --page-size was inside the quoted query string and caused a parse error at position 18
- himalaya search query syntax expects filters separated by space, and, or, or end of input; flags like --page-size must be outside the quoted query
- Commands executed in /tmp with himalaya binary at /opt/homebrew/bin/himalaya, account default
- Overall tool status ok, exit_code 0, duration 1196ms, despite individual command errors

## Concepts
- himalaya CLI email client
- envelope list subcommand
- envelope search query syntax
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
