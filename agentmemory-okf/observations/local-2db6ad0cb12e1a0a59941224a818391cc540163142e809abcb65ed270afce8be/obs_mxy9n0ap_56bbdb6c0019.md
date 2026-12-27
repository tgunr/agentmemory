---
type: CommandRun
title: Himalaya email search fails to parse query with page-size flag
description: Terminal command run to search emails via Himalaya CLI
resource: agentmemory://observation/obs_mxy9n0ap_56bbdb6c0019
tags: ["Himalaya CLI", "command line flag parsing", "email search query", "commandrun"]
timestamp: 2026-12-22T05:31:07.201476+00:00
source: agentmemory
session_id: local-2db6ad0cb12e1a0a59941224a818391cc540163142e809abcb65ed270afce8be
importance: 5
confidence: 1
---
# Summary

A terminal command searched the INBOX using Himalaya CLI with a date filter "after 2026-12-18" and --page-size 80. The CLI rejected the query because --page-size was parsed as part of the search query string rather than a separate flag, producing a parse error at the hyphen. Despite the CLI error output, the terminal tool reported success with exit code 0.

## Facts
- Command executed: cd ~; /opt/homebrew/bin/himalaya envelope search --account default --mailbox INBOX "after 2026-12-18" --page-size 80 2>&1 | tail -70
- Himalaya CLI error: cannot parse search emails query `after 2026-12-18 --page-size 80`
- Parse error at query:1:18: found '-' expected space between filters, `and`, `or`, or end of input
- Shell exit_code: 0, tool status: ok, is_error: false, duration: 1209ms
- CLI suggests running with --log-level for verbose logs

## Concepts
- Himalaya CLI
- command line flag parsing
- email search query

_Importance: 5 · Confidence: 1_
