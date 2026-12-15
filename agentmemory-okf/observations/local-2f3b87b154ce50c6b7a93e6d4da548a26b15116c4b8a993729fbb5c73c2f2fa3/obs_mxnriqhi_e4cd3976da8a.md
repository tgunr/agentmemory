---
type: CommandRun
title: Himalaya CLI Help Discovery
description: Exploring himalaya envelope search command syntax
resource: agentmemory://observation/obs_mxnriqhi_e4cd3976da8a
tags: ["CLI help", "search DSL", "email envelope search", "himalaya CLI", "commandrun"]
timestamp: 2026-12-14T21:06:13.014318+00:00
source: agentmemory
session_id: local-2f3b87b154ce50c6b7a93e6d4da548a26b15116c4b8a993729fbb5c73c2f2fa3
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to inspect the help documentation for the `himalaya envelope search` tool. This reveals the available filtering, sorting, and configuration options for searching email envelopes across different protocols.

## Facts
- Command used: `himalaya envelope search --help`
- Supports a shared search query DSL for multiple backends (imap, jmap, gmail, etc.)
- Query conditions include: date, after, from, to, subject, body, and flag (seen, answered, flagged, draft)
- Supports logical operators: and, or, not, and parentheses
- Supports sorting via `order by <date|from|to|subject> [asc|desc]`
- Options include mailbox selection, pagination, JSON output, and backend forcing

## Concepts
- CLI help
- search DSL
- email envelope search
- himalaya CLI

_Importance: 2 · Confidence: 1_
