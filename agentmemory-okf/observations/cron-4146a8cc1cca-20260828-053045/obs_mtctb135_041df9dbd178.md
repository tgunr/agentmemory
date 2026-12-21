---
type: CommandRun
title: himalaya envelope list CLI options documented
description: Read help output for himalaya email CLI envelope list subcommand
resource: agentmemory://observation/obs_mtctb135_041df9dbd178
tags: ["himalaya CLI", "email envelope listing", "CLI help documentation", "TOML configuration", "query filter and order by syntax", "commandrun"]
timestamp: 2026-08-28T10:31:55.454909+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_053045
importance: 3
confidence: 1
---
# Summary

Inspected the help output for `himalaya envelope list` to learn its filtering, sorting, paging, and account selection flags. This establishes the exact CLI syntax needed to list and query envelopes (emails) with folder, page, page size, max width, and config overrides.

## Facts
- himalaya is an email CLI; command run was `himalaya envelope list --help` (exit code 0)
- Filter syntax examples: `subject foo and body bar` filters envelopes containing "foo" in subject and "bar" in text bodies
- Sorting example: `order by date desc subject` sorts by descending date (most recent first), then ascending subject
- Filters and order-by can be combined in one query
- -f/--folder <NAME>: folder name, default INBOX
- -p/--page <NUMBER>: page number, 1-based, default 1; too-large page yields out of bound error
- -s/--page-size <NUMBER>: number of envelopes per page
- -a/--account <NAME>: override default account; maps to a table entry at root level of TOML config
- -w/--max-width <PIXELS>: cap table width; columns may shrink with ellipsis
- -c/--config <PATH>: override default configuration file path

## Concepts
- himalaya CLI
- email envelope listing
- CLI help documentation
- TOML configuration
- query filter and order by syntax

_Importance: 3 · Confidence: 1_
