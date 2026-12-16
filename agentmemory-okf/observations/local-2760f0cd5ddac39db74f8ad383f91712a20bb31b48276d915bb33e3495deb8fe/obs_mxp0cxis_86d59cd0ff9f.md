---
type: Error
title: Himalaya envelope search command failed
description: Syntax error in email search query
resource: agentmemory://observation/obs_mxp0cxis_86d59cd0ff9f
tags: ["CLI syntax error", "Query parsing", "himalaya envelope", "error"]
timestamp: 2026-12-15T18:01:24.916700+00:00
source: agentmemory
session_id: local-2760f0cd5ddac39db74f8ad383f91712a20bb31b48276d915bb33e3495deb8fe
importance: 3
confidence: 1
---
# Summary

An attempt to search Gmail emails using the Himalaya CLI failed because the search query parser misidentified the hyphens in the date string as part of a command flag. The parser requires explicit logical operators like 'and' or 'or' to separate filters.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail "date 2026-12-15" --page-size 50
- Error message: cannot parse search emails query `date 2026-12-15 --page-size 50`
- Parser expected space between filters, `and`, `or`, or end of input due to the hyphen in the date
- Exit code: 1

## Concepts
- CLI syntax error
- Query parsing
- himalaya envelope

_Importance: 3 · Confidence: 1_
