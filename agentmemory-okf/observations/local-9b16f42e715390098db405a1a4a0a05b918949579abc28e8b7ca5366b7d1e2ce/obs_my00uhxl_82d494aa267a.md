---
type: CommandRun
title: Himalaya CLI help for envelope search and top-level commands
description: Terminal inspection of local email CLI help
resource: agentmemory://observation/obs_my00uhxl_82d494aa267a
tags: ["Himalaya CLI", "email management", "envelope search", "search query DSL", "mailbox alias", "commandrun"]
timestamp: 2026-12-23T11:00:32.457753+00:00
source: agentmemory
session_id: local-9b16f42e715390098db405a1a4a0a05b918949579abc28e8b7ca5366b7d1e2ce
importance: 2
confidence: 1
---
# Summary

A terminal command retrieved help for himalaya envelope search and the top-level himalaya CLI. The output documents email management commands and a reusable envelope query syntax for filtering and sorting. The command succeeded with exit code 0.

## Facts
- Executed terminal help commands for /opt/homebrew/bin/himalaya; both commands exited 0 and returned help text.
- himalaya envelope search searches envelopes for the active account using a shared backend-independent query DSL; the trailing positional [QUERY]... accepts filter and/or sort clauses that target the Date/sent-at header and use case-insensitive substring matching for text clauses.
- Search conditions include date <yyyy-mm-dd>, after <yyyy-mm-dd>, from <pattern>, to <pattern>, subject <pattern>, body <pattern>, and flag <seen|answered|flagged|draft>; conditions combine with and, or, not and can be grouped with parentheses; sorting uses order by <date|from|to|subject> [asc|desc].
- envelope search options include -m/--mailbox <NAME> (looked up against [mailbox.alias] case-insensitively; raw backend-native ids are accepted and returned verbatim when no alias matches; omitting it falls back to the inbox alias), -p/--page default 1, and -s/--page-size.
- Top-level himalaya commands include mailbox (alias mbox), envelope, flag, message (alias msg), attachment, imap, jmap, gmail, msgraph, maildir, and m2dir; running himalaya with no command offers account discovery/setup and himalaya configure can repeat it later.

## Concepts
- Himalaya CLI
- email management
- envelope search
- search query DSL
- mailbox alias

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
