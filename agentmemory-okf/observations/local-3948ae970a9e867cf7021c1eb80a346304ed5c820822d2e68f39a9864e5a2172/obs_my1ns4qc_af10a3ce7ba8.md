---
type: CommandRun
title: Himalaya email search failed due query syntax
description: Search for emails after 2026-12-22 with limit 40
resource: agentmemory://observation/obs_my1ns4qc_af10a3ce7ba8
tags: ["Himalaya CLI", "email envelope search", "query syntax", "commandrun"]
timestamp: 2026-12-24T14:30:19.380533+00:00
source: agentmemory
session_id: local-3948ae970a9e867cf7021c1eb80a346304ed5c820822d2e68f39a9864e5a2172
importance: 4
confidence: 1
---
# Summary

The attempted Himalaya envelope search combined the query and `-s 40` argument incorrectly, causing a parse error. No email results were returned; the search query and option placement need correction.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-22" -s 40
- Himalaya could not parse query `after 2026-12-22 -s 40`
- Parser expected space between filters, `and`, `or`, or end of input at the dash before 40
- Exit code reported as 0, but output contains an error

## Concepts
- Himalaya CLI
- email envelope search
- query syntax

_Importance: 4 · Confidence: 1_
