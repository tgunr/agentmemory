---
type: CommandRun
title: himalaya envelope list help: query filter/sort syntax
description: CLI help output documenting envelope list filters and sorting
resource: agentmemory://observation/obs_mtr6vvho_92478ce89a29
tags: ["himalaya CLI", "email envelope listing", "query filter syntax", "sort query syntax", "CLI help documentation", "commandrun"]
timestamp: 2026-09-07T12:00:49.449257+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_070027
importance: 3
confidence: 1
---
# Summary

Ran the CLI help for himalaya's envelope list to learn its query language. The output documents the full filter grammar (not/and/or combined with date, before, after, from, to, subject, body, flag conditions) and the sort grammar (order by date|from|to|subject [asc|desc]). This reference is needed to construct correct himalaya envelope list queries later.

## Facts
- Usage: himalaya envelope list [OPTIONS] [QUERY]...; command lists envelopes in a folder matching the query
- Filter query has 3 operators: not <condition>, <condition> and <condition>, <condition> or <condition>
- Filter conditions (8): date <yyyy-mm-dd>, before <yyyy-mm-dd>, after <yyyy-mm-dd>, from <pattern>, to <pattern>, subject <pattern>, body <pattern>, flag <flag>
- Sort query starts with "order by" and supports kinds date, from, to, subject with orders asc/desc
- Default sort order for kind without explicit order is ascending (e.g. "order by date desc subject")
- Filter and sort queries can be combined: e.g. "subject foo and body bar order by date desc subject"
- Option -f, --folder <NAME> selects the folder (output truncated at head -60)
- Command exited with code 0

## Concepts
- himalaya CLI
- email envelope listing
- query filter syntax
- sort query syntax
- CLI help documentation

_Importance: 3 · Confidence: 1_
