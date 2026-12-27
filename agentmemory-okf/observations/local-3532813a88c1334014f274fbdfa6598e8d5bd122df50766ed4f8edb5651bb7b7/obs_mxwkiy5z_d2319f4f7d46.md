---
type: CommandRun
title: himalaya envelope list help output
description: Explored Himalaya CLI email client envelope list command options
resource: agentmemory://observation/obs_mxwkiy5z_d2319f4f7d46
tags: ["himalaya CLI", "email client", "command-line interface", "Himalaya", "commandrun"]
timestamp: 2026-12-21T01:00:21.239376+00:00
source: agentmemory
session_id: local-3532813a88c1334014f274fbdfa6598e8d5bd122df50766ed4f8edb5651bb7b7
importance: 3
confidence: 1
---
# Summary

The agent ran the help command for `himalaya envelope list` to understand the CLI options for listing email envelopes in the Himalaya terminal mail client. The output documents available flags, default page size of 25, and guidance to use `envelope search` for filtering/sorting. This establishes the command surface for email envelope listing operations.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account default --help
- Exit code 0, no error; help text retrieved successfully
- Envelopes are ordered by date descending, most recent first
- Options include: -m/--mailbox, -p/--page (default 1), -s/--page-size (hard fallback 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- Use `envelope search` to filter and/or sort with shared search query DSL

## Concepts
- himalaya CLI
- email client
- command-line interface
- Himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
