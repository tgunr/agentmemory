---
type: CommandRun
title: Fetch email envelopes for default and gmail accounts via himalaya CLI
description: Cron email triage: list pages 1-2 for both accounts, inspect search syntax
resource: agentmemory://observation/obs_mxz2kc5m_a1380c66d717
tags: ["himalaya CLI", "email triage", "envelope search DSL", "commandrun"]
timestamp: 2026-12-22T19:00:51.466927+00:00
source: agentmemory
session_id: local-4a5cd934ecd1d14464e72f8d0a05608f76d11a2546a0f6f17ea6a1b818e9095d
importance: 5
confidence: 1
---
# Summary

As part of a cron-driven email triage, the agent listed up to 100 envelopes per account (pages 1-2, size 50) for both the default and gmail accounts using himalaya, yielding 102 and 79 envelope rows respectively. It also retrieved the envelope search help to understand the available query DSL for subsequent filtering.

## Facts
- default account: 102 envelope rows returned across pages 1-2
- gmail account: 79 envelope rows returned across pages 1-2
- Command saved output to /tmp/triage/env-default.txt and /tmp/triage/env-gmail.txt
- himalaya envelope search supports DSL: date/after/from/to/subject/body/flag conditions combined with and/or/not/parentheses, plus order by date|from|to|subject asc|desc
- Search options include -m mailbox, -p page, -s page-size, -w max-width, -r recipient

## Concepts
- himalaya CLI
- email triage
- envelope search DSL

## Files
- `/tmp/triage/env-default.txt`
- `/tmp/triage/env-gmail.txt`

_Importance: 5 · Confidence: 1_
