---
type: Error
title: himalaya envelope thread rejected numeric ID as invalid query
description: himalaya CLI thread subcommand requires a search query, not a bare envelope ID
resource: agentmemory://observation/obs_mtemsbyg_cc8af4019a0f
tags: ["himalaya CLI", "email thread retrieval", "search query grammar", "envelope ID vs search filter", "命令行参数解析错误", "error"]
timestamp: 2026-08-29T17:04:57.730996+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_120002
importance: 4
confidence: 1
---
# Summary

Attempting to fetch the message thread for envelope 111628 with himalaya failed because the thread subcommand parses its argument with the search-email query grammar rather than accepting a raw envelope ID. To retrieve that thread, the ID must be expressed as a valid filter (for example an `id`-based search or a filter like `subject`, `from`, or `date` range) or the message must be read through a subcommand that accepts an envelope ID positionally. This reveals a CLI argument-grammar constraint that affects how mail threads are looked up.

## Facts
- Command run: /opt/homebrew/bin/himalaya envelope thread --account default 111628 2>&1 | head -120
- Error: "cannot parse search emails query `111628`"
- Parser expected one of: `not`, `date`, `before`, `after`, `from`, `to`, `subject`, `body`, `flag`, or a nested filter
- Error span points to query:1:1 (the numeric literal 111628)
- Pipeline exit_code reported as 0, but himalaya itself emitted the parse error
- --account default was accepted without complaint; only the positional query argument failed

## Concepts
- himalaya CLI
- email thread retrieval
- search query grammar
- envelope ID vs search filter
- 命令行参数解析错误

_Importance: 4 · Confidence: 1_
