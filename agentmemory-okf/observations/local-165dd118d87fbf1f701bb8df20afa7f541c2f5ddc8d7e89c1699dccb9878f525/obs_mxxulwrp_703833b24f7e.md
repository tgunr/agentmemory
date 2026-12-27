---
type: CommandRun
title: Inspected himalaya envelope list/search CLI help
description: Ran terminal command to view help output for himalaya envelope list and envelope search
resource: agentmemory://observation/obs_mxxulwrp_703833b24f7e
tags: ["himalaya CLI email client", "envelope list/search", "search query DSL", "commandrun"]
timestamp: 2026-12-21T22:30:21.733423+00:00
source: agentmemory
session_id: local-165dd118d87fbf1f701bb8df20afa7f541c2f5ddc8d7e89c1699dccb9878f525
importance: 3
confidence: 1
---
# Summary

An agent ran a terminal command to inspect the help output for himalaya's envelope list and envelope search subcommands, likely to understand available flags and the search query DSL before using them. The command succeeded, revealing pagination, mailbox aliasing, rendering options, and the supported filter/sort syntax for envelope queries.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --help and /opt/homebrew/bin/himalaya envelope search --help
- Exit code 0, no error; output captured both help texts
- himalaya is a CLI email client; envelopes are ordered by date descending
- envelope list options: -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- envelope search uses shared query DSL with conditions: date, after, from, to, subject, body, flag; operators and/or/not, parentheses, order by date|from|to|subject [asc|desc]
- Task ID: cron:4146a8cc1cca:232bb1b87ce745c9ba2da1cb8b3b6cb2; duration 360 ms

## Concepts
- himalaya CLI email client
- envelope list/search
- search query DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
