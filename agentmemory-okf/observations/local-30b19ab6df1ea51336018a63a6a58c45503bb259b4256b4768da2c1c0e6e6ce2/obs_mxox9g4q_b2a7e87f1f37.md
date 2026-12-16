---
type: Error
title: Himalaya search query syntax error
description: Terminal command failed during email envelope search
resource: agentmemory://observation/obs_mxox9g4q_b2a7e87f1f37
tags: ["CLI syntax error", "boolean query parsing", "Himalaya email client", "error"]
timestamp: 2026-12-15T16:34:43.562513+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 4
confidence: 1
---
# Summary

The attempt to search for emails using a complex boolean query in the Himalaya CLI failed due to a syntax error. The parser failed to correctly interpret the grouping or the final keyword in the filter string.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --page-size 100 --json "after 2026-12-13 and (from manager or from family or subject deadline or subject urgent or subject action required)"
- Error: cannot parse search emails query
- Parser error location: unexpected 'r' at the end of the query string
- Parser expected a space between filters, 'and', 'or', or a closing parenthesis

## Concepts
- CLI syntax error
- boolean query parsing
- Himalaya email client

_Importance: 4 · Confidence: 1_
