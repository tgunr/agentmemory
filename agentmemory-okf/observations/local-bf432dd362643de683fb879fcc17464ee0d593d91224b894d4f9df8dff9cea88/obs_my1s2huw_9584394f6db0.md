---
type: CommandRun
title: Checked Himalaya envelope search help
description: Read CLI options and query DSL for mailbox search
resource: agentmemory://observation/obs_my1s2huw_9584394f6db0
tags: ["Himalaya CLI", "email search query DSL", "mailbox pagination", "commandrun"]
timestamp: 2026-12-24T16:30:21.416897+00:00
source: agentmemory
session_id: local-bf432dd362643de683fb879fcc17464ee0d593d91224b894d4f9df8dff9cea88
importance: 2
confidence: 1
---
# Summary

The help output confirms how to query and paginate Himalaya envelopes. It exposes the supported filter clauses, logical operators, sorting syntax, and mailbox/page options needed for later searches.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help
- Searches envelopes using a shared query DSL with date, text, flag, and sort clauses.
- Supported conditions include date, after, from, to, subject, body, and flag; combine with and, or, not, and parentheses.
- Sort syntax: order by date, from, to, or subject with asc or desc.
- Options include --mailbox, --page, --page-size, --max-width, and --recipient.
- Default page is 1 and fallback page size is 25 when unset.

## Concepts
- Himalaya CLI
- email search query DSL
- mailbox pagination

_Importance: 2 · Confidence: 1_
