---
type: Error
title: Himalaya CLI Search Query Failure
description: Terminal command failed due to syntax error in email search query
resource: agentmemory://observation/obs_mxoy7jyr_80f2f615beff
tags: ["CLI syntax error", "Query parsing", "himalaya envelope search", "error"]
timestamp: 2026-12-15T17:01:14.835665+00:00
source: agentmemory
session_id: local-28bb0776abd25da26cd03d390ee293ed37003f9c5ef6f50b3e5cba3a178b5757
importance: 3
confidence: 1
---
# Summary

An attempt to search for emails via the Himalaya CLI failed because the search query string was improperly formatted. The parser expected a logical operator or a delimiter between the date filter and subsequent parameters/filters.

## Facts
- Command run: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-14" --page-size 50 --json
- Error: cannot parse search emails query `after 2026-12-14 --page-size 50 --json`
- Parsing error indicates a missing space, 'and', or 'or' between filters after the date
- The CLI tool used is 'himalaya'

## Concepts
- CLI syntax error
- Query parsing
- himalaya envelope search

_Importance: 3 · Confidence: 1_
