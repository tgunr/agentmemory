---
type: CommandRun
title: Himalaya envelope list help inspected
description: Reviewed CLI options for listing email envelopes
resource: agentmemory://observation/obs_my1pxhjj_f940c909a1e9
tags: ["himalaya CLI", "email envelope listing", "pagination", "commandrun"]
timestamp: 2026-12-24T15:30:28.495291+00:00
source: agentmemory
session_id: local-8ff5275efd6afdd33f3c3aea068c4458902f2ee1f00694a88f70fc198f60589c
importance: 2
confidence: 1
---
# Summary

The himalaya CLI help for `envelope list` was inspected to confirm available options for retrieving emails. The command lists envelopes ordered by date descending with configurable pagination, mailbox selection, recipient display, attachment detection, and config override.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help
- Lists envelopes for active account, ordered by date descending (most recent first)
- Options include -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- Use `envelope search` to filter/sort with shared search query DSL
- Exit code 0, no errors

## Concepts
- himalaya CLI
- email envelope listing
- pagination

_Importance: 2 · Confidence: 1_
