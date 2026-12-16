---
type: Error
title: Himalaya envelope search command failed
description: Terminal command error during email search
resource: agentmemory://observation/obs_mxox6lfa_82b0d0916bbb
tags: ["CLI syntax error", "himalaya CLI", "email search query parsing", "error"]
timestamp: 2026-12-15T16:32:30.454249+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 4
confidence: 1
---
# Summary

The attempt to search gmail emails using the himalaya CLI failed because the arguments were misinterpreted as the query string itself. The tool's parser is expecting query syntax rather than standard CLI flags for the search term.

## Facts
- Command run: /opt/homebrew/bin/himalaya envelope search --account gmail --date 2026-12-14 --limit 50
- Error: cannot parse search emails query due to invalid syntax
- The parser expected 'not', 'date', 'after', 'from', 'to', 'subject', 'body', or 'flag' but found '-'

## Concepts
- CLI syntax error
- himalaya CLI
- email search query parsing

_Importance: 4 · Confidence: 1_
