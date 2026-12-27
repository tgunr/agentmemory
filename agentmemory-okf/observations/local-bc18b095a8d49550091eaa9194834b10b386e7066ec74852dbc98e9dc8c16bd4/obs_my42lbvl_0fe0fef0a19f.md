---
type: Error
title: Himalaya email search query parse failure
description: Search for emails after 2026-12-25 failed due to malformed query
resource: agentmemory://observation/obs_my42lbvl_0fe0fef0a19f
tags: ["Himalaya CLI", "email search query parsing", "CLI argument ordering", "error"]
timestamp: 2026-12-26T07:00:28.641690+00:00
source: agentmemory
session_id: local-bc18b095a8d49550091eaa9194834b10b386e7066ec74852dbc98e9dc8c16bd4
importance: 3
confidence: 1
---
# Summary

A cron-task email search using himalaya failed because the query parser included the --page-size option inside the quoted query. The filter string needs restructuring so options are not consumed as part of the query.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail 'after 2026-12-25' --page-size 60
- Error: cannot parse search emails query `after 2026-12-25 --page-size 60`
- Parser reported: found '-' expected space between filters, `and`, `or`, or end of input at position 18
- The --page-size flag was absorbed into the query string instead of being treated as an option
- Suggestion: run with --log-level for verbose logs

## Concepts
- Himalaya CLI
- email search query parsing
- CLI argument ordering

_Importance: 3 · Confidence: 1_
