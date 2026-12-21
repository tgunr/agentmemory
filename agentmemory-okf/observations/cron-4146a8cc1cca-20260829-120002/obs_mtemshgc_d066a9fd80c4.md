---
type: CommandRun
title: Himalaya CLI top-level and envelope thread help output
description: Inspected himalaya email CLI commands and thread subcommand options
resource: agentmemory://observation/obs_mtemshgc_d066a9fd80c4
tags: ["himalaya CLI", "email threading", "envelope thread command", "TOML configuration", "JSON output format", "CLI help inspection", "commandrun"]
timestamp: 2026-08-29T17:05:04.856088+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_120002
importance: 4
confidence: 1
---
# Summary

The agent queried the himalaya CLI's global help and the `envelope thread` subcommand help to learn available commands and threading options. This establishes that email threads can be retrieved per folder/account with an optional envelope ID filter and JSON output for programmatic parsing.

## Facts
- himalaya is located at /opt/homebrew/bin/himalaya and described as "CLI to manage emails"
- Top-level commands: account, folder (alias: mailbox), envelope, flag, message, attachment, template, manual, completion, help
- Global options: -c/--config <PATH> (env HIMALAYA_CONFIG=) with shell expansion, canonicalization, and path merging; -o/--output <FORMAT> with possible values plain (default) and json
- Config behavior: if the first path is not a valid file, a wizard proposes creating the configuration file; additional paths are merged with the first, allowing public/private config separation
- `himalaya envelope thread [OPTIONS] [QUERY]...` threads envelopes in a folder matching the query, sorted as a thread
- Thread options: -f/--folder <NAME> (default INBOX), -a/--account <NAME> (overrides default account, refers to root-level TOML config table entry), -i/--id <ID> (show only threads containing the given envelope identifier), -c/--config <PATH>
- Query syntax for `envelope thread` is documented via `envelope list --help`
- Exit code 0, no errors; output truncated by sed to 40 and 30 lines respectively

## Concepts
- himalaya CLI
- email threading
- envelope thread command
- TOML configuration
- JSON output format
- CLI help inspection

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
