---
type: CommandRun
title: himalaya search query parse error with -s flag inside query
description: Listing envelopes by date failed because -s 50 was parsed as part of the search query
resource: agentmemory://observation/obs_mty0alu7_4c9f4eef89ce
tags: ["himalaya CLI", "email search query syntax", "CLI flag parsing", "exit code handling", "commandrun"]
timestamp: 2026-09-12T06:30:42.698056+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260912_013015
importance: 3
confidence: 1
---
# Summary

The himalaya CLI rejected the envelope listing because the `-s 50` option after the query string was interpreted as part of the search query, and the query parser expected `and`, `or`, or end of input instead of a flag. Despite the failure, the command exited with code 0, so automated callers must inspect stderr/output rather than rely on exit codes. To fix, the limit flag must be placed before the query or separated so it is not swallowed into the search expression.

## Facts
- Command run: himalaya envelope list --account default date 2026-09-12 -s 50 2>&1
- Error: cannot parse search emails query `date 2026-09-12 -s 50`
- Parser pointed at the `-s` token: found - expected `and`, `or`, or end of input
- exit_code reported as 0 even though an error message was printed
- himalaya treats trailing tokens after the date as part of the query DSL, requiring `and`/`or` operators between expressions

## Concepts
- himalaya CLI
- email search query syntax
- CLI flag parsing
- exit code handling

_Importance: 3 · Confidence: 1_
