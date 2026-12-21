---
type: CommandRun
title: himalaya envelope list help output
description: CLI reference for searching/sorting mail envelopes in Himalaya
resource: agentmemory://observation/obs_mtowdm62_659808c018ce
tags: ["Himalaya CLI", "envelope listing", "mail query filters", "sort queries", "pagination", "commandrun"]
timestamp: 2026-09-05T21:31:09.041904+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_163037
importance: 2
confidence: 1
---
# Summary

The agent ran himalaya envelope list --help to learn the mail CLI's envelope filtering and sorting syntax and pagination/account options. This is useful for constructing subsequent commands that query specific mail folders and criteria.

## Facts
- Usage: himalaya envelope list [OPTIONS] [QUERY]...
- Filters use operators not, and, or with conditions date, before, after, from, to, subject, body, flag; dates use yyyy-mm-dd and patterns match senders/recipients/subjects/bodies.
- Sort queries start with "order by" and support date, from, to, subject with asc or desc; example: order by date desc subject sorts by descending date then ascending subject.
- Options include -f/--folder (default INBOX), -p/--page (starts at 1), -s/--page-size, and -a/--account to override the default account.
- Command exited with code 0.

## Concepts
- Himalaya CLI
- envelope listing
- mail query filters
- sort queries
- pagination

_Importance: 2 · Confidence: 1_
