---
type: Error
title: Himalaya envelope search command failed
description: Terminal command error during email search
resource: agentmemory://observation/obs_mxp2icq7_498fdf868d61
tags: ["CLI syntax error", "himalaya envelope", "query parsing", "error"]
timestamp: 2026-12-15T19:01:37.135721+00:00
source: agentmemory
session_id: local-e0252139d301a32fe77e1c5bf4c1ff1f736101c102680ea1f1c7ba00924cbaf6
importance: 3
confidence: 1
---
# Summary

The attempt to search for emails using the Himalaya CLI failed because the query string syntax was invalid. The parser misidentified the command-line flags as part of the search query because of how the arguments were structured.

## Facts
- Command run: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-14" --json --page-size 50
- Error: cannot parse search emails query due to missing logical operator
- The parser expected space, 'and', 'or', or end of input between filters
- Exit code: 1

## Concepts
- CLI syntax error
- himalaya envelope
- query parsing

_Importance: 3 · Confidence: 1_
