---
type: Error
title: Himalaya envelope search command failed
description: Attempted to search emails via CLI with incorrect query syntax
resource: agentmemory://observation/obs_mxp1fmdq_bd7f4cf3b71f
tags: ["CLI argument parsing", "query syntax error", "himalaya envelope", "error"]
timestamp: 2026-12-15T18:31:30.062117+00:00
source: agentmemory
session_id: local-eb68aa9046af4c36029cbe4f36b403a28f10de83580417e40b554850a8171b1b
importance: 3
confidence: 1
---
# Summary

The attempt to search for emails using the Himalaya CLI failed because the search query string included command-line arguments that the parser interpreted as part of the email search filter. This caused a syntax error in the query parsing logic.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-14" --page-size 50 --json
- Error: cannot parse search emails query due to missing separator between filters
- The parser expected space, 'and', 'or', or end of input after the date string

## Concepts
- CLI argument parsing
- query syntax error
- himalaya envelope

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
