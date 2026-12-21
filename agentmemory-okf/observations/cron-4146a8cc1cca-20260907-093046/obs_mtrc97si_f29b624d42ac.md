---
type: CommandRun
title: himalaya envelope list help: query syntax for filtering and sorting
description: Read CLI help for the himalaya email client's envelope list command
resource: agentmemory://observation/obs_mtrc97si_f29b624d42ac
tags: ["himalaya CLI", "email envelope listing", "query filter syntax", "sort query order by", "CLI help documentation", "commandrun"]
timestamp: 2026-09-07T14:31:09.998299+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_093046
importance: 3
confidence: 1
---
# Summary

The agent ran the himalaya CLI help for the envelope list command to learn its query grammar. The output documents filter operators (not/and/or), eight filter conditions (date, before, after, from, to, subject, body, flag), and a sort query introduced by "order by" with at least a date kind. This references the query syntax needed for constructing email listing/filtering commands.

## Facts
- Usage: himalaya envelope list [OPTIONS] [QUERY]...
- QUERY accepts a filter query, a sort query, or both combined
- Filter operators: not <condition>, <condition> and <condition>, <condition> or <condition>
- Filter conditions: date <yyyy-mm-dd>, before <yyyy-mm-dd>, after <yyyy-mm-dd>, from <pattern>, to <pattern>, subject <pattern>, body <pattern>, flag <flag>
- Sort query starts with "order by" and supports 4 kinds and 2 orders; first kind documented is date [order] to sort envelopes by date
- Help output truncated by head -40; exit_code 0

## Concepts
- himalaya CLI
- email envelope listing
- query filter syntax
- sort query order by
- CLI help documentation

_Importance: 3 · Confidence: 1_
