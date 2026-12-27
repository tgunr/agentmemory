---
type: CommandRun
title: Himalaya envelope list/search CLI help inspected
description: Cron task checked himalaya email CLI usage in terminal
resource: agentmemory://observation/obs_my4a3bec_dd0bca828e73
tags: ["Himalaya CLI", "envelope list", "envelope search", "mail search query DSL", "terminal CLI help", "commandrun"]
timestamp: 2026-12-26T10:30:25.140959+00:00
source: agentmemory
session_id: local-dc74069cc863521ac902c9b6103ad5c11ebe89921f356a9c56ab6a03a567532f
importance: 2
confidence: 1
---
# Summary

The agent inspected himalaya CLI help for envelope listing and searching to learn available flags and query syntax. This is useful for later email workflow commands and avoids guessing CLI options. The command completed successfully.

## Facts
- Terminal command inspected help for himalaya envelope list and himalaya envelope search, showing the first 40 lines of each help output; exit code was 0.
- himalaya envelope list lists envelopes for the active account ordered by date descending with most recent first; it supports mailbox aliases via mailbox.alias case-insensitively, raw backend ids when no alias matches, page starting at 1, page size from envelope.list.page-size or fallback 25, max-width table columns, recipient rendering of To instead of From, and optional attachment column that may require extra lookups.
- himalaya envelope search supports a trailing positional filter/sort query using the shared search DSL; text clauses are case-insensitive substring matches and date clauses target the Date sent-at header.
- Search conditions include date and after with yyyy-mm-dd values, from, to, subject, body, and flag with seen, answered, flagged, or draft; conditions can be combined with and, or, not and grouped with parentheses, with sorting by date, from, to, or subject in asc or desc order.

## Concepts
- Himalaya CLI
- envelope list
- envelope search
- mail search query DSL
- terminal CLI help

_Importance: 2 · Confidence: 1_
