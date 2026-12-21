---
type: Error
title: Himalaya query parse error for date filter with -o json
description: himalaya envelope list rejected flags mixed into search query
resource: agentmemory://observation/obs_mtw0hvr3_24f8a1b505ff
tags: ["himalaya email CLI", "email search query syntax", "CLI flag parsing", "JSON output formatting", "error"]
timestamp: 2026-09-10T21:00:49.785520+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_160025
importance: 3
confidence: 1
---
# Summary

The user attempted to list emails for 2026-09-10 using himalaya but the CLI's search query parser treated `-o json` as part of the query and failed. To fix, move `-o json` out of the query string (e.g., use `--output json` before the query filter) and use the proper date syntax supported by himalaya's search grammar.

## Facts
- Command: himalaya envelope list --account default date 2026-09-10 -o json 2>&1 | head -c 8000
- Error: cannot parse search emails query `date 2026-09-10 -o json`
- Parser reported "found - expected `and`, `or`, or end of input" at query position 1:17
- `date 2026-09-10` likely needs a comparison operator (e.g. `on 2026-09-10`) and `-o json` should be a CLI option outside the query, e.g. before the query or as `--output json`
- exit_code shown as 0 because the pipe to head masked the failure

## Concepts
- himalaya email CLI
- email search query syntax
- CLI flag parsing
- JSON output formatting

_Importance: 3 · Confidence: 1_
