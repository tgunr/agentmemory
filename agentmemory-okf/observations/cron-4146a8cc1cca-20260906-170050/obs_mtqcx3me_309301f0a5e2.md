---
type: CommandRun
title: Himalaya envelope list CLI help and query syntax
description: Explored himalaya envelope list --help to learn filtering/sorting and options
resource: agentmemory://observation/obs_mtqcx3me_309301f0a5e2
tags: ["himalaya CLI", "email envelope listing", "query filter and sort syntax", "TOML configuration", "commandrun"]
timestamp: 2026-09-06T22:01:58.163431+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_170050
importance: 3
confidence: 1
---
# Summary

Ran the himalaya envelope list help to learn how to filter and sort email envelopes via the CLI. The documented query syntax and options are useful for scripting mailbox queries and listing email metadata.

## Facts
- Usage: himalaya envelope list [OPTIONS] [QUERY]... where QUERY combines filter and/or sort conditions.
- Filter operators: not, and, or; 8 conditions: date, before, after (yyyy-mm-dd), from, to, subject, body (patterns), and flag.
- Sort syntax starts with "order by" using kinds date/from/to/subject and orders asc/desc; e.g. "order by date desc subject".
- Example query: "subject foo and body bar order by date desc subject" filters subject/body matches then sorts by date desc then subject asc.
- Options include -f/--folder (default INBOX), -p/--page (default 1, out-of-bounds error), -s/--page-size, -a/--account, -w/--max-width, and -c/--config with env HIMALAYA_CONFIG; remaining options were truncated in output.

## Concepts
- himalaya CLI
- email envelope listing
- query filter and sort syntax
- TOML configuration

_Importance: 3 · Confidence: 1_
