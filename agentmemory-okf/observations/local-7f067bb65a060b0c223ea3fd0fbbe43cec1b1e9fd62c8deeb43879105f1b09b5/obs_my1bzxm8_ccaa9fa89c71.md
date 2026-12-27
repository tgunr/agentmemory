---
type: CommandRun
title: himalaya envelope search fails due to flag placement
description: Terminal command attempted to search Gmail INBOX with JSON output
resource: agentmemory://observation/obs_my1bzxm8_ccaa9fa89c71
tags: ["himalaya CLI", "email search", "CLI flag parsing", "JSON output", "commandrun"]
timestamp: 2026-12-24T09:00:28.016871+00:00
source: agentmemory
session_id: local-7f067bb65a060b0c223ea3fd0fbbe43cec1b1e9fd62c8deeb43879105f1b09b5
importance: 4
confidence: 1
---
# Summary

A terminal command was run to inspect himalaya's help for JSON output options and then search Gmail INBOX emails after 2026-12-23 in JSON format. The search failed because the -o json flag and -- separator were placed after the subcommand arguments, causing the query parser to treat them as search query tokens instead of CLI options. This matters because it reveals the correct flag ordering needed for himalaya envelope search to emit JSON output.

## Facts
- Tool: terminal, duration: 652ms, exit_code: 0, is_error: false
- Binary: /opt/homebrew/bin/himalaya
- --help output confirms --json flag enables JSON output for commands
- Failing command: himalaya envelope search --account gmail -m INBOX -s 3 -o json -- after 2026-12-23
- Error: cannot parse search emails query `-o json -- after 2026-12-23`
- Query parser expected: not, date, after, from, to, subject, body, flag, or nested filter; found '-'
- -o json and -- were interpreted as part of the search query rather than CLI options

## Concepts
- himalaya CLI
- email search
- CLI flag parsing
- JSON output

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
