---
type: CommandRun
title: Himalaya email search command failed due to argument ordering
description: post_tool_call hook, terminal tool
resource: agentmemory://observation/obs_mxzmxddr_08583b34a44d
tags: ["himalaya CLI", "email search", "command line argument parsing", "commandrun"]
timestamp: 2026-12-23T04:30:51.903090+00:00
source: agentmemory
session_id: local-84feabe26f761f2572d6174ea321f96b60a6b2bed2db5e61e82b8f15bf31d5f5
importance: 3
confidence: 1
---
# Summary

A himalaya CLI email search command was executed to find emails after 2026-12-15 with JSON output. The command failed because the --output json flag was placed before the search query, causing himalaya to parse it as part of the query string rather than as an output format option. The flag placement needs to be corrected for the command to work.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --page-size 20 --output json 'after 2026-12-15'
- Error: cannot parse search emails query `--output json after 2026-12-15`
- Himalaya interpreted --output json as part of the search query instead of a CLI flag
- Tool output exit_code was 0 but contained an error message in stdout
- Suggestion from error: run with --log-level for verbose logs

## Concepts
- himalaya CLI
- email search
- command line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
