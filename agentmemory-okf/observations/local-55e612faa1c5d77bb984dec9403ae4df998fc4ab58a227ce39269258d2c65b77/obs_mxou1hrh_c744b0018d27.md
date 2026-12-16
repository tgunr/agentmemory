---
type: Error
title: Himalaya envelope search command failed
description: Terminal command error due to incorrect query syntax
resource: agentmemory://observation/obs_mxou1hrh_c744b0018d27
tags: ["CLI syntax error", "query parsing", "himalaya envelope", "error"]
timestamp: 2026-12-15T15:04:33.581434+00:00
source: agentmemory
session_id: local-55e612faa1c5d77bb984dec9403ae4df998fc4ab58a227ce39269258d2c65b77
importance: 3
confidence: 1
---
# Summary

The attempt to search for emails using the Himalaya CLI failed because the date range syntax was invalid. The parser expected a space after the 'date' keyword or a different date format, preventing the retrieval of email data for the specified period.

## Facts
- Command attempted: /opt/homebrew/bin/himalaya envelope search --account default date 2026-12-14..2026-12-15
- Error: cannot parse search emails query
- Parsing error indicates a missing space after 'date' or an invalid date format

## Concepts
- CLI syntax error
- query parsing
- himalaya envelope

_Importance: 3 · Confidence: 1_
