---
type: Error
title: Himalaya email search query parse error
description: Flag -s placed inside query string instead of as CLI option
resource: agentmemory://observation/obs_my0z4qfb_2c14fb813fb9
tags: ["himalaya CLI", "email search query syntax", "error"]
timestamp: 2026-12-24T03:00:16.967008+00:00
source: agentmemory
session_id: local-b3131be7675fdd47ae9f9303df6e82ccc79685c9971012085e697baf5a95facf
importance: 3
confidence: 1
---
# Summary

The himalaya envelope search command failed because the -s 40 size limit flag was passed inside the quoted query string rather than as a separate CLI option. The query parser interpreted "-s 40" as part of the search query and rejected it. Fix by moving -s 40 outside the quotes.

## Facts
- Command searched both default and gmail accounts for emails after 2026-12-21
- Error: cannot parse search emails query `after 2026-12-21 -s 40`
- The -s 40 limit flag was appended to the query string, parsed as part of the query
- Parser expected space, and, or, or end of input after date filter
- Both accounts failed with identical error

## Concepts
- himalaya CLI
- email search query syntax

_Importance: 3 · Confidence: 1_
