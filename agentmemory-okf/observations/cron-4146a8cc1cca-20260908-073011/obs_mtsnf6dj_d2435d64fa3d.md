---
type: CommandRun
title: himalaya envelope list help syntax and options
description: CLI help output for himalaya email envelope listing and query syntax
resource: agentmemory://observation/obs_mtsnf6dj_d2435d64fa3d
tags: ["himalaya CLI", "email envelope listing", "query filter syntax", "sort query", "CLI pagination", "TOML configuration", "HIMALAYA_CONFIG", "commandrun"]
timestamp: 2026-09-08T12:31:30.045914+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_073011
importance: 2
confidence: 1
---
# Summary

The terminal command himalaya envelope list --help was run to learn how to list email envelopes with himalaya. The help documents query filters, sorting, pagination, account and config options, and table width behavior for envelope listing. This is useful for scripting mailbox searches and understanding the CLI query grammar.

## Facts
- The command himalaya envelope list --help prints help for listing mail envelopes in a folder with optional query filters and sorting.
- Usage is himalaya envelope list [OPTIONS] [QUERY]...; the QUERY argument can combine filter and sort expressions.
- Filter operators are not, and, and or. Filter conditions include date yyyy-mm-dd, before yyyy-mm-dd, after yyyy-mm-dd, from pattern, to pattern, subject pattern, body pattern, and flag flag.
- A sort query starts with order by and uses kinds date, from, to, or subject with asc or desc; example: subject foo and body bar order by date desc subject.
- Options include -f/--folder defaulting to INBOX, -p/--page defaulting to 1, -s/--page-size for envelopes per page, -a/--account to override the default account, -w/--max-width for table width in pixels, and -c/--config for configuration path.
- Page numbers start at 1, and out-of-range pages cause an error; page size controls the number of envelopes per page.
- The max-width option forces the table not to exceed the given width in pixels, with columns shrinking and using ellipsis to fit.
- Configuration paths are shell-expanded and canonicalized; the first valid file is used and later paths are merged, with a wizard offered if the first path is invalid. The HIMALAYA_CONFIG environment variable can set the config path.
- Accounts correspond to entries in the root-level TOML configuration table.
- The help output was truncated after the -o option description.

## Concepts
- himalaya CLI
- email envelope listing
- query filter syntax
- sort query
- CLI pagination
- TOML configuration
- HIMALAYA_CONFIG

_Importance: 2 · Confidence: 1_
