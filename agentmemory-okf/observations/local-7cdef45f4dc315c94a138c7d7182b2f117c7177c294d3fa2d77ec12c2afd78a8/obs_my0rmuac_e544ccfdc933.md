---
type: CommandRun
title: Himalaya email search fails with invalid query syntax
description: post_tool_call hook observing terminal command execution
resource: agentmemory://observation/obs_my0rmuac_e544ccfdc933
tags: ["himalaya CLI", "email search query syntax", "command line argument parsing error", "commandrun"]
timestamp: 2026-12-23T23:30:24.852257+00:00
source: agentmemory
session_id: local-7cdef45f4dc315c94a138c7d7182b2f117c7177c294d3fa2d77ec12c2afd78a8
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to search for unseen emails using the himalaya CLI across two accounts (default and gmail), but failed because himalaya does not accept "unseen" as a standalone search query. The tool parsed the entire string "unseen --page-size 20" as the query and rejected it, suggesting valid operators instead. Despite the visible errors, the command exited with code 0 and the hook reported status ok.

## Facts
- Command ran himalaya envelope search with "unseen --page-size 20" for accounts default and gmail
- Himalaya rejected "unseen" as a search term; expected not, date, after, from, to, subject, body, flag, or nested filter
- Both account searches returned identical parse errors but exit code was 0
- Command duration was 1636 ms, tool status ok, no error_message

## Concepts
- himalaya CLI
- email search query syntax
- command line argument parsing error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
