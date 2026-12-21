---
type: CommandRun
title: himalaya envelope list CLI help output
description: Explored himalaya email CLI envelope listing syntax and options
resource: agentmemory://observation/obs_mtq9o9ox_b48d3ebdab07
tags: ["himalaya CLI", "email envelope listing", "query filters", "sort query", "commandrun"]
timestamp: 2026-09-06T20:31:07.276894+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_153037
importance: 2
confidence: 1
---
# Summary

A terminal command fetched the help output for himalaya's envelope list subcommand. This documents how to query and sort email envelopes, useful for subsequent mail operations.

## Facts
- Command syntax: himalaya envelope list [OPTIONS] [QUERY]...
- Filter conditions include date, before, after, from, to, subject, body, and flag, combinable with not, and, or.
- Sort queries start with "order by" and use kinds date, from, to, subject with asc or desc orders.
- Example query: "subject foo and body bar order by date desc subject".
- Options: -f/--folder (default INBOX), -p/--page (default 1), -s/--page-size, -a/--account.

## Concepts
- himalaya CLI
- email envelope listing
- query filters
- sort query

_Importance: 2 · Confidence: 1_
