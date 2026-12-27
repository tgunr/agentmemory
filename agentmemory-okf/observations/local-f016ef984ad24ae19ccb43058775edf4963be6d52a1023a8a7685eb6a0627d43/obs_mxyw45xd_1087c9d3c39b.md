---
type: CommandRun
title: Himalaya email search fails due to invalid query syntax
description: Terminal command searching emails by date with misplaced page-size flag
resource: agentmemory://observation/obs_mxyw45xd_1087c9d3c39b
tags: ["email CLI", "himalaya", "command-line argument parsing", "search query syntax", "commandrun"]
timestamp: 2026-12-22T16:00:19.201709+00:00
source: agentmemory
session_id: local-f016ef984ad24ae19ccb43058775edf4963be6d52a1023a8a7685eb6a0627d43
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to search emails dated 2026-12-22 using the himalaya CLI for two accounts (default and gmail). The command failed because `--page-size 60` was embedded directly in the search query string instead of being passed as a proper CLI flag, causing a query parser error. The wrapper reported success, but stderr shows both searches could not parse the query.

## Facts
- Command used himalaya envelope search with `date 2026-12-22 --page-size 60` for accounts default and gmail
- Error: cannot parse search emails query, found '-' expected space between filters, `and`, `or`, or end of input
- Both account searches produced identical parse errors
- Wrapper exit_code: 0, is_error: false, duration: 1567ms, but actual command output contains parse failures
- Himalaya binary located at /opt/homebrew/bin/himalaya

## Concepts
- email CLI
- himalaya
- command-line argument parsing
- search query syntax

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
