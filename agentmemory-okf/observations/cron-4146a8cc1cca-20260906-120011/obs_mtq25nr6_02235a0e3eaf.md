---
type: CommandRun
title: himalaya envelope list --help output
description: Read CLI help for himalaya email listing with query syntax
resource: agentmemory://observation/obs_mtq25nr6_02235a0e3eaf
tags: ["himalaya CLI", "email envelope listing", "query filter syntax", "sorting and pagination", "commandrun"]
timestamp: 2026-09-06T17:00:41.726001+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_120011
importance: 3
confidence: 1
---
# Summary

The agent inspected the help text for `himalaya envelope list` to learn its query language and flags. This reveals how to filter envelopes by date, sender, recipient, subject, body, and flag, and how to sort and paginate results. The output was truncated at 80 lines so additional options may exist.

## Facts
- Usage: himalaya envelope list [OPTIONS] [QUERY]... — lists envelopes in a folder matching a query.
- Query can combine a filter query and a sort query: filter + "order by" sort clause.
- Filter operators: not <condition>, and, or.
- Filter conditions: date, before, after (yyyy-mm-dd); from, to, subject, body (pattern); flag.
- Sort kinds: date, from, to, subject; orders: asc, desc; default order when unspecified is asc (e.g., "order by date desc subject" = desc date then asc subject).
- Example: subject foo and body bar order by date desc subject.
- Options: -f/--folder (default INBOX), -p/--page (default 1, 1-based, out-of-bounds error if too big), -s/--page-size, -a/--account (override default account).
- Command exited 0; output piped through head -80, so remaining options may be truncated.

## Concepts
- himalaya CLI
- email envelope listing
- query filter syntax
- sorting and pagination

_Importance: 3 · Confidence: 1_
