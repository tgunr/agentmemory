---
type: CommandRun
title: Himalaya envelope search CLI help
description: Inspected himalaya envelope search options and query syntax
resource: agentmemory://observation/obs_mxyru07y_b2f63eff11e7
tags: ["Himalaya CLI", "email envelope search", "query DSL", "mailbox pagination", "commandrun"]
timestamp: 2026-12-22T14:00:26.782717+00:00
source: agentmemory
session_id: local-d81694ee7644d51e20823d9ea1218ac2596f8d715fe3d4644d7ac249fbe785fc
importance: 2
confidence: 1
---
# Summary

Ran himalaya envelope search --help to inspect the command's options and query DSL. The output documents mailbox-aware envelope search with filtering, sorting, pagination, configuration, and account overrides, which is useful for scripting mail searches without backend-specific mailbox parsing.

## Facts
- Command /opt/homebrew/bin/himalaya envelope search --help 2>&1 | head -60 completed with exit code 0 in 204 ms.
- Usage is himalaya envelope search [OPTIONS] [QUERY]...; the trailing positional argument accepts a filter and/or sort clause.
- Query conditions include date <yyyy-mm-dd>, after <yyyy-mm-dd>, from <pattern>, to <pattern>, subject <pattern>, body <pattern>, and flag <seen|answered|flagged|draft>; conditions combine with and, or, not, and parentheses.
- Sorting uses order by <date|from|to|subject> [asc|desc].
- Options include -m/--mailbox NAME, -p/--page N (default 1), -s/--page-size N (hard fallback 25 when unset), -w/--max-width COLUMNS, -r/--recipient, --has-attachment, -c/--config PATH, and -a/--account NAME.
- Mailbox names are looked up case-insensitively against [mailbox.alias]; raw backend-native ids are accepted and returned verbatim when no alias matches, and omitting --mailbox falls back to the id mapped to the inbox alias.
- The trailing positional filter/sort targets the Date: header for date clauses and uses case-insensitive substring matching for text clauses.

## Concepts
- Himalaya CLI
- email envelope search
- query DSL
- mailbox pagination

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
