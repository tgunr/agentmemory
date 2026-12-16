---
type: Error
title: Himalaya search query syntax error
description: Terminal command failed due to malformed email search query
resource: agentmemory://observation/obs_mxoqr6i8_b609b781f75f
tags: ["CLI syntax error", "query parsing", "himalaya envelope", "error"]
timestamp: 2026-12-15T13:32:33.584832+00:00
source: agentmemory
session_id: local-84b5491a38987ee7a7c1ac8440ec3864bdcf54f0a0893fc2f0171a03e7f5e0bf
importance: 3
confidence: 1
---
# Summary

The attempt to search for emails using the Himalaya CLI failed because the search query syntax was invalid. The parser failed at the hyphen in the date, indicating a requirement for explicit logical operators or different quoting.

## Facts
- Command attempted: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-13" --page-size 50 --json
- Parser error: found '-' expected space between filters, 'and', 'or', or end of input
- The error suggests the query string `"after 2026-12-13"` is being misinterpreted or improperly concatenated with subsequent flags

## Concepts
- CLI syntax error
- query parsing
- himalaya envelope

_Importance: 3 · Confidence: 1_
