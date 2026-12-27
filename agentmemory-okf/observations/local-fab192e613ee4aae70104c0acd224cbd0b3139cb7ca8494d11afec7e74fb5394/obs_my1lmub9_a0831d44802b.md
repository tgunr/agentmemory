---
type: CommandRun
title: Himalaya inbox search failed on query syntax
description: Terminal command tried to search INBOX for messages after 2026-12-20
resource: agentmemory://observation/obs_my1lmub9_a0831d44802b
tags: ["Himalaya CLI", "email search syntax", "terminal command troubleshooting", "commandrun"]
timestamp: 2026-12-24T13:30:13.365796+00:00
source: agentmemory
session_id: local-fab192e613ee4aae70104c0acd224cbd0b3139cb7ca8494d11afec7e74fb5394
importance: 3
confidence: 1
---
# Summary

The command attempted to filter the default account's INBOX for emails after 2026-12-20, but Himalaya did not accept the combined --folder and date expression in that form. The pipeline reported a zero exit status while surfacing a parsing error, so the search likely produced no usable results.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope search --account default --folder INBOX "after 2026-12-20" 2>&1 | head -60
- Tool status was ok with is_error false and exit_code 0, duration_ms 900, but output contained a Himalaya error.
- Error: cannot parse search emails query `--folder INBOX after 2026-12-20` at query:1:1; found '-' expected not, date, after, from, to, subject, body, flag, or nested filter.
- Himalaya suggested running with --log-level to enable more verbose logs.

## Concepts
- Himalaya CLI
- email search syntax
- terminal command troubleshooting

_Importance: 3 · Confidence: 1_
