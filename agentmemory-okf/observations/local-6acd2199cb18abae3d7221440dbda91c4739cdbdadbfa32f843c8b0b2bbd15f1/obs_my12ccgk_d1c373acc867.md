---
type: discovery
title: Himalaya envelope list and search CLI options
description: Explored himalaya CLI envelope commands help output
resource: agentmemory://observation/obs_my12ccgk_d1c373acc867
tags: ["himalaya CLI", "email envelope search DSL", "discovery"]
timestamp: 2026-12-24T04:30:10.964573+00:00
source: agentmemory
session_id: local-6acd2199cb18abae3d7221440dbda91c4739cdbdadbfa32f843c8b0b2bbd15f1
importance: 3
confidence: 1
---
# Summary

Inspected help output for himalaya envelope list and search subcommands to understand available filtering, pagination, and mailbox selection options for the email tooling workflow.

## Facts
- himalaya envelope list lists envelopes for active account, ordered by date descending (most recent first)
- list options: -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config, -a/--account, -b/--backend
- himalaya envelope search uses a query DSL with conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- search queries support and/or/not combinators, parentheses grouping, and sorting via "order by date|from|to|subject [asc|desc]"
- mailbox names are matched case-insensitively against mailbox.alias config; raw backend ids accepted

## Concepts
- himalaya CLI
- email envelope search DSL

_Importance: 3 · Confidence: 1_
