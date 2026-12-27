---
type: CommandRun
title: Himalaya email search failed due to query syntax error
description: Search query combined date and sender filters without proper operator
resource: agentmemory://observation/obs_mxz2l6tk_b014d0bd9846
tags: ["himalaya CLI", "email search query syntax", "commandrun"]
timestamp: 2026-12-22T19:01:31.208736+00:00
source: agentmemory
session_id: local-4a5cd934ecd1d14464e72f8d0a05608f76d11a2546a0f6f17ea6a1b818e9095d
importance: 3
confidence: 1
---
# Summary

A himalaya envelope search was attempted using a combined query string with date and sender filters. The query parser rejected it because filters must be separated by `and`/`or` operators or whitespace in the expected format. The command needs to be retried with corrected query syntax.

## Facts
- Command: himalaya envelope search --account default -s 80 --max-width 400 "after 2026-12-20 from carltontc"
- Error: cannot parse search emails query `after 2026-12-20 from carltontc`
- Parser expected space between filters, `and`, `or`, or end of input at position after the date filter
- Exit code reported 0 but output contained error message

## Concepts
- himalaya CLI
- email search query syntax

## Files
- `/tmp/triage`

_Importance: 3 · Confidence: 1_
