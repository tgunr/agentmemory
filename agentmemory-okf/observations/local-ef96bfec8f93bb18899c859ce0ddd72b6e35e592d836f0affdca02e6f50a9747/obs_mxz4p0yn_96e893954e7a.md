---
type: Error
title: Himalaya email search query parse error
description: CLI flag placed inside query string instead of as argument
resource: agentmemory://observation/obs_mxz4p0yn_96e893954e7a
tags: ["himalaya CLI syntax", "email search query parsing", "error"]
timestamp: 2026-12-22T20:00:29.471097+00:00
source: agentmemory
session_id: local-ef96bfec8f93bb18899c859ce0ddd72b6e35e592d836f0affdca02e6f50a9747
importance: 4
confidence: 1
---
# Summary

The himalaya envelope search command failed because the --page-size flag was passed inside the query string rather than as a separate CLI argument. The query parser interpreted `--page-size 100` as part of the search filter, causing a parse error. The --page-size flag must be placed before or outside the query arguments.

## Facts
- Command: himalaya envelope search --account default after 2026-12-20 --page-size 100
- Error: cannot parse search emails query `after 2026-12-20 --page-size 100`
- Parser expects space between filters, `and`, `or`, or end of input at position 18 (the `-`)
- Exit code 0 despite error output

## Concepts
- himalaya CLI syntax
- email search query parsing

_Importance: 4 · Confidence: 1_
