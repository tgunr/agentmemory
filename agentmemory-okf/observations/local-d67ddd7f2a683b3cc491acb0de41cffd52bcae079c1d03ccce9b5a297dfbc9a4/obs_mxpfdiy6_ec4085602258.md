---
type: Error
title: Himalaya envelope search command failed
description: Terminal command error during email query
resource: agentmemory://observation/obs_mxpfdiy6_ec4085602258
tags: ["CLI syntax error", "query parsing", "himalaya envelope", "error"]
timestamp: 2026-12-16T01:01:46.926819+00:00
source: agentmemory
session_id: local-d67ddd7f2a683b3cc491acb0de41cffd52bcae079c1d03ccce9b5a297dfbc9a4
importance: 3
confidence: 1
---
# Summary

The attempt to search emails using the Himalaya CLI failed because the parser misidentified the '--json' flag as part of the search query string. The syntax error suggests the query filter requires proper delimitation from CLI arguments.

## Facts
- Command run: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-14" --json
- Exit code: 1
- Error message: cannot parse search emails query `after 2026-12-14 --json`
- Parser error: found '-' expected space between filters, `and`, `or`, or end of input

## Concepts
- CLI syntax error
- query parsing
- himalaya envelope

_Importance: 3 · Confidence: 1_
