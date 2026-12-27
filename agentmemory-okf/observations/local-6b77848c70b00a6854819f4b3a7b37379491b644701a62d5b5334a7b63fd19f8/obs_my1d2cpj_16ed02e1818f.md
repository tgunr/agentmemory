---
type: CommandRun
title: Himalaya email search query parse error
description: Shell quoting caused -s 50 to merge into himalaya search query
resource: agentmemory://observation/obs_my1d2cpj_16ed02e1818f
tags: ["Himalaya email client", "CLI query parsing", "Shell quoting and argument separation", "commandrun"]
timestamp: 2026-12-24T09:30:20.503040+00:00
source: agentmemory
session_id: local-6b77848c70b00a6854819f4b3a7b37379491b644701a62d5b5334a7b63fd19f8
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to search Gmail emails after 2026-12-22 using himalaya with a 50-result limit, but the query failed to parse. The `-s 50` argument was not properly separated from the quoted search string, so himalaya's query parser treated `-s` as part of the search expression and rejected it. The pipeline exited 0 because head succeeded, but no emails were actually searched.

## Facts
- Tool: terminal, command `/opt/homebrew/bin/himalaya envelope search --account gmail "after 2026-12-22" -s 50 2>&1 | head -60`, duration 473ms
- Exit code 0, status ok, but himalaya returned a query parse error
- Error: cannot parse search emails query `after 2026-12-22 -s 50`
- Parser error at position 1:18: found `-` expected space between filters, `and`, `or`, or end of input
- The `-s 50` limit flag was interpreted as part of the search query rather than a separate CLI option

## Concepts
- Himalaya email client
- CLI query parsing
- Shell quoting and argument separation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
