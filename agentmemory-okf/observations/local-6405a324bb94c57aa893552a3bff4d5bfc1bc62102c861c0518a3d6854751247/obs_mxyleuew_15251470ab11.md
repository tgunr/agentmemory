---
type: CommandRun
title: Himalaya email search: 26 envelopes after 2026-12-19
description: Cron task checked inbox via himalaya CLI
resource: agentmemory://observation/obs_mxyleuew_15251470ab11
tags: ["himalaya CLI", "email search", "commandrun"]
timestamp: 2026-12-22T11:00:41.720074+00:00
source: agentmemory
session_id: local-6405a324bb94c57aa893552a3bff4d5bfc1bc62102c861c0518a3d6854751247
importance: 2
confidence: 1
---
# Summary

A cron task ran himalaya to count emails received after 2026-12-19, finding 26 envelopes. The help output documents the search query DSL and pagination options available in the CLI.

## Facts
- Command: himalaya envelope search --account default after 2026-12-19 returned 26 envelope rows
- Himalaya search DSL supports date/after/from/to/subject/body/flag conditions with and/or/not and order by clauses
- Default page size is 25, mailbox defaults to inbox alias, --recipient renders To instead of From

## Concepts
- himalaya CLI
- email search

_Importance: 2 · Confidence: 1_
