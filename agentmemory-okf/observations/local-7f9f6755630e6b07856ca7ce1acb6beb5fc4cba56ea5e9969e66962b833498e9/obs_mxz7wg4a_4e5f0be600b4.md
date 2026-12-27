---
type: CommandRun
title: Himalaya CLI envelope list/search help inspected
description: Checked available flags and query DSL for email envelope operations
resource: agentmemory://observation/obs_mxz7wg4a_4e5f0be600b4
tags: ["Himalaya CLI", "email envelope search DSL", "command-line email client", "commandrun"]
timestamp: 2026-12-22T21:30:14.554957+00:00
source: agentmemory
session_id: local-7f9f6755630e6b07856ca7ce1acb6beb5fc4cba56ea5e9969e66962b833498e9
importance: 2
confidence: 1
---
# Summary

Inspected himalaya CLI help to learn envelope listing and searching options. The tool supports pagination, mailbox selection, recipient rendering, attachment flagging, and a rich query DSL for filtering/sorting emails.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help and envelope search --help
- Exit code 0, duration 305ms, no error
- envelope list supports -m mailbox, -p page, -s page-size, -w max-width, -r recipient, --has-attachment
- envelope search accepts positional QUERY with filter/sort DSL: date, after, from, to, subject, body, flag; combined with and/or/not/parentheses; sort via order by
- Envelopes ordered by date descending by default; search targets Date header (sent-at)

## Concepts
- Himalaya CLI
- email envelope search DSL
- command-line email client

_Importance: 2 · Confidence: 1_
