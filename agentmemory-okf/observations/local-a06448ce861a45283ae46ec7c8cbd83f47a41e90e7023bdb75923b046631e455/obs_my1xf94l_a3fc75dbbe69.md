---
type: CommandRun
title: Viewed himalaya envelope search help
description: CLI help for email search command syntax and options
resource: agentmemory://observation/obs_my1xf94l_a3fc75dbbe69
tags: ["himalaya CLI", "email search query DSL", "commandrun"]
timestamp: 2026-12-24T19:00:14.709206+00:00
source: agentmemory
session_id: local-a06448ce861a45283ae46ec7c8cbd83f47a41e90e7023bdb75923b046631e455
importance: 2
confidence: 1
---
# Summary

Ran the himalaya envelope search help to learn the query syntax and available options. The command succeeded and documented filter/sort clauses plus pagination and mailbox/account overrides.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help (exit code 0)
- Searches envelopes via query DSL: date, after, from, to, subject, body, flag filters; combinable with and/or/not and parentheses
- Sorting supported via "order by date|from|to|subject [asc|desc]"
- Options include --mailbox, --page (default 1), --page-size (default config or 25), --max-width, --recipient, --has-attachment, --config, --account

## Concepts
- himalaya CLI
- email search query DSL

_Importance: 2 · Confidence: 1_
