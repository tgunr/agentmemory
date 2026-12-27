---
type: CommandRun
title: himalaya envelope search --help queried for output flags
description: Inspected himalaya CLI help output for output-related options
resource: agentmemory://observation/obs_my22sdia_840db7e2433f
tags: ["himalaya CLI", "command-line help", "JSON output", "commandrun"]
timestamp: 2026-12-24T21:30:24.994003+00:00
source: agentmemory
session_id: local-7e28686b95292eae7dd4ef05982f6e9b4c6106bac2b7cb7ebfe716d6e9fe785d
importance: 3
confidence: 1
---
# Summary

The user ran a help query on himalaya's envelope search subcommand to find output-related flags. The command succeeded and revealed JSON output support, log-level filtering, and log file appending options. This helps configure himalaya for scriptable or machine-readable email operations.

## Facts
- Command: cd ~; /opt/homebrew/bin/himalaya envelope search --account default --help 2&>1 | grep -i -A2 "output"
- Exit code 0, status ok, duration 217 ms
- Help confirms JSON output mode: "Enable JSON output... command output (data or errors) is displayed as JSON string"
- Also documents --log-level <LEVEL> and appending log output to a file instead of stderr

## Concepts
- himalaya CLI
- command-line help
- JSON output

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
