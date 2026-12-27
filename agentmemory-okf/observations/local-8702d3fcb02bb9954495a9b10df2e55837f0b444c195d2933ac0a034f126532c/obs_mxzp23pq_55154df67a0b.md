---
type: CommandRun
title: Himalaya envelope search CLI help retrieved
description: Terminal output from himalaya envelope search --help limited to the first 40 lines
resource: agentmemory://observation/obs_mxzp23pq_55154df67a0b
tags: ["Himalaya CLI", "envelope search", "email query DSL", "mailbox aliases", "pagination", "terminal CLI help", "commandrun"]
timestamp: 2026-12-23T05:30:31.886512+00:00
source: agentmemory
session_id: local-8702d3fcb02bb9954495a9b10df2e55837f0b444c195d2933ac0a034f126532c
importance: 2
confidence: 1
---
# Summary

The terminal command returned help text for Himalaya's envelope search subcommand. This documents how to search mail envelopes by date, sender, recipient, subject, body, and flags, along with mailbox alias resolution, pagination defaults, and table display options.

## Facts
- The terminal command used /opt/homebrew/bin/himalaya envelope search --help, piped through head -40, and exited with code 0 in about 237 ms.
- Usage is himalaya envelope search [OPTIONS] [QUERY]...; the trailing positional argument can contain filters and/or sort clauses.
- Date clauses target the Date header (sent-at), while text clauses use case-insensitive substring matching.
- Supported conditions include date with yyyy-mm-dd, after with yyyy-mm-dd, from pattern, to pattern, subject pattern, body pattern, and flag values seen, answered, flagged, or draft; conditions can be combined with and, or, not and grouped with parentheses.
- Sorting uses order by with date, from, to, or subject and optional asc or desc.
- The -m or --mailbox NAME option resolves mailbox names against the mailbox.alias configuration case-insensitively; raw backend-native ids are accepted and returned verbatim when no alias matches, and omitting the mailbox falls back to the id mapped to the inbox alias.
- Pagination options are -p or --page N starting at 1 by default, and -s or --page-size N for envelopes per page; when page size is omitted it uses the merged envelope.list.page-size config value, with a hard fallback of 25 if neither is set.
- Display options include -w or --max-width COLUMNS for the maximum rendered table width and -r or --recipient to render To recipients instead of From senders.
- The output was truncated by head -40, so only the first portion of the help text was captured.

## Concepts
- Himalaya CLI
- envelope search
- email query DSL
- mailbox aliases
- pagination
- terminal CLI help

_Importance: 2 · Confidence: 1_
