---
type: CommandRun
title: himalaya envelope search command help
description: Terminal output from running himalaya envelope search --help
resource: agentmemory://observation/obs_mxvut4ao_e900edf50e55
tags: ["himalaya CLI", "email envelope search", "query DSL", "himalaya envelope search", "commandrun"]
timestamp: 2026-12-20T13:00:25.726104+00:00
source: agentmemory
session_id: local-5885d6c4c156375d12905f09440756c8fa3cab2cc0e6d973a35cb55368b0f168
importance: 3
confidence: 1
---
# Summary

The user requested help text for the himalaya envelope search command to learn its CLI syntax. The output documents a query DSL for filtering and sorting email envelopes by headers such as Date, From, To, Subject, Body, and flags, with boolean logic and pagination support. This is reference information for using the himalaya email client's search functionality.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --help 2&gt;1 | head -25
- Usage: himalaya envelope search [OPTIONS] [QUERY]...
- Query conditions support: date, after, from, to, subject, body, flag (seen|answered|flagged|draft), combined with and/or/not and parentheses; sorting via order by date|from|to|subject [asc|desc]
- Options include -m/--mailbox <NAME> (case-insensitive alias lookup, falls back to inbox alias) and -p/--page <N>
- Exit code was 0

## Concepts
- himalaya CLI
- email envelope search
- query DSL
- himalaya envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
