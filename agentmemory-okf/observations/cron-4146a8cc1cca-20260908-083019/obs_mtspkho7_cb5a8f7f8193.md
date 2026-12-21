---
type: CommandRun
title: himalaya envelope list help output
description: Terminal help for listing and sorting email envelopes
resource: agentmemory://observation/obs_mtspkho7_cb5a8f7f8193
tags: ["himalaya CLI", "email envelope listing", "filter query syntax", "sort query syntax", "TOML configuration", "commandrun"]
timestamp: 2026-09-08T13:31:37.193080+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_083019
importance: 2
confidence: 1
---
# Summary

The agent inspected the himalaya CLI envelope-list command help to learn its query syntax and paging/account options. This is useful for scripting or interacting with mail folders without guessing CLI flags. The output contains only help text and no mailbox data.

## Facts
- Ran `himalaya envelope list --help`; the command lists and sorts envelopes in a mail folder using a filter/sort query.
- Usage: himalaya envelope list [OPTIONS] [QUERY]...; QUERY can combine filter and sort clauses.
- Filter operators are not, and, or; conditions include date yyyy-mm-dd, before yyyy-mm-dd, after yyyy-mm-dd, from pattern, to pattern, subject pattern, body pattern, and flag flag.
- Sort syntax starts with order by and supports date, from, to, or subject with asc or desc; e.g. order by date desc subject sorts by newest date then ascending subject.
- Options include -f/--folder (default INBOX), -p/--page (default 1; out-of-range errors), -s/--page-size, -a/--account, -w/--max-width, and -c/--config; -c supports HIMALAYA_CONFIG env override and merges multiple config paths.
- The help output was truncated after the beginning of an -o/--option entry.

## Concepts
- himalaya CLI
- email envelope listing
- filter query syntax
- sort query syntax
- TOML configuration

_Importance: 2 · Confidence: 1_
