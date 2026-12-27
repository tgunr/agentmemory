---
type: CommandRun
title: Himalaya envelope search CLI help
description: Inspected himalaya envelope search options and query syntax
resource: agentmemory://observation/obs_my1f7de1_fe1d93a61cff
tags: ["himalaya CLI", "email envelope search", "query DSL", "mailbox alias configuration", "terminal command", "commandrun"]
timestamp: 2026-12-24T10:30:13.897654+00:00
source: agentmemory
session_id: local-693508d7b92c95c874e956fb1a053e9fe1a907a902fe33277fc49a76f523e3a3
importance: 2
confidence: 1
---
# Summary

The agent checked himalaya's envelope search help to learn query syntax, mailbox resolution, and paging defaults. The command succeeded and provided details useful for later email envelope searches.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope search --help 2>&1 | head -40 via terminal; exit code 0 with no error.
- Help describes himalaya envelope search [OPTIONS] [QUERY]... as searching envelopes for the active account with a shared query DSL independent of the underlying backend.
- Query conditions include date yyyy-mm-dd, after yyyy-mm-dd, from pattern, to pattern, subject pattern, body pattern, and flag seen/answered/flagged/draft, combined with and/or/not and parentheses; text matching is case-insensitive substring.
- Date and sort clauses target the Date header (sent-at); sort syntax is order by date/from/to/subject with optional asc/desc.
- Options include -m/--mailbox NAME, looked up against mailbox.alias case-insensitively, with raw backend-native ids accepted and returned verbatim when no alias matches; omitting mailbox falls back to the id mapped to the inbox alias.
- Paging options are -p/--page N starting at 1 and -s/--page-size N, using merged envelope.list.page-size config or a hard fallback of 25; -w/--max-width COLUMNS sets table width and -r/--recipient renders To instead of From.

## Concepts
- himalaya CLI
- email envelope search
- query DSL
- mailbox alias configuration
- terminal command

_Importance: 2 · Confidence: 1_
