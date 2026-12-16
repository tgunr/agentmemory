---
type: CommandRun
title: Himalaya search command failed
description: Attempted to search for emails by date using the terminal
resource: agentmemory://observation/obs_mxozaj89_93f5430361be
tags: ["CLI syntax error", "query parsing", "himalaya cli", "commandrun"]
timestamp: 2026-12-15T17:31:33.465590+00:00
source: agentmemory
session_id: local-09d6c0e21f217f7800c57657ae100a477782b24084a7cace3b855a17287d4055
importance: 3
confidence: 1
---
# Summary

The user attempted to search for emails via the Himalaya CLI using a date string, but the command failed due to a syntax error in the query parser. The parser could not handle the transition between the date and subsequent arguments correctly.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --account default "date 2026-12-15" --page-size 50 --json
- Error: cannot parse search emails query
- Parser expected space, "and", "or", or end of input after the date filter
- The error indicates the query syntax for the date filter is invalid within the Himalaya CLI

## Concepts
- CLI syntax error
- query parsing
- himalaya cli

_Importance: 3 · Confidence: 1_
