---
type: CommandRun
title: Read himalaya envelope list --help for query syntax
description: Documents the filter/sort query language for listing mail envelopes
resource: agentmemory://observation/obs_mtctawr0_2c08efd9114e
tags: ["himalaya CLI", "envelope list", "email search query syntax", "filter and sort query language", "命令行帮助信息", "commandrun"]
timestamp: 2026-08-28T10:31:49.832354+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_053045
importance: 3
confidence: 1
---
# Summary

The agent inspected the himalaya CLI help for `envelope list` to learn the supported filter and sort query grammar before constructing queries. This establishes the available operators (not/and/or), conditions (date, before, after, from, to, subject, body, flag), and ordering syntax (order by kind asc/desc) needed for mail searching.

## Facts
- Usage: himalaya envelope list [OPTIONS] [QUERY]...
- QUERY can be a filter query, a sort query, or both combined
- 3 filter operators: not <condition>, <condition> and <condition>, <condition> or <condition>
- 8 filter conditions: date <yyyy-mm-dd>, before <yyyy-mm-dd>, after <yyyy-mm-dd>, from <pattern>, to <pattern>, subject <pattern>, body <pattern>, flag <flag>
- before/after use strictly-before / strictly-after date comparison
- Sort query starts with "order by" (followed by kinds and orders)
- 4 sort kinds: date, from, to, subject; 2 orders: asc, desc (e.g. "date desc")
- Command exited 0; help output truncated at line 50 via sed

## Concepts
- himalaya CLI
- envelope list
- email search query syntax
- filter and sort query language
- 命令行帮助信息

_Importance: 3 · Confidence: 1_
