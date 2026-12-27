---
type: CommandRun
title: Himalaya envelope search query parse error
description: Terminal command failed to parse date and page-size arguments
resource: agentmemory://observation/obs_my1kl7lv_fa85b984d871
tags: ["Himalaya CLI", "email search query syntax", "CLI argument parsing", "terminal command failure", "commandrun"]
timestamp: 2026-12-24T13:00:57.667643+00:00
source: agentmemory
session_id: local-02e8c57b72bc915f60d711f17c8d003e3ad171c3df3cd35c6382d4041fef12c5
importance: 2
confidence: 1
---
# Summary

A terminal command invoked Himalaya's envelope search for 2026-12-24 with page size 200. The CLI rejected the combined query string because `--page-size` was placed inside the search query after the date filter. This prevented retrieving messages, so the command needs corrected argument or query syntax.

## Facts
- Terminal ran `/opt/homebrew/bin/himalaya envelope search --account default date 2026-12-24 --page-size 200`.
- Output contained `Error: Error: cannot parse search emails query `date 2026-12-24 --page-size 200``.
- Parser found `-` at `--page-size` and expected a space between filters, `and`, `or`, or end of input.
- Tool reported status ok and exit_code 0, but the output shows a query parsing failure rather than a successful email listing.
- Error output suggested running with `--log-level` to enable more verbose logs.

## Concepts
- Himalaya CLI
- email search query syntax
- CLI argument parsing
- terminal command failure

_Importance: 2 · Confidence: 1_
