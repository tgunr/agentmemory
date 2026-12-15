---
type: CommandRun
title: himalaya envelope search help documentation
description: Inspecting the CLI syntax for the himalaya email client
resource: agentmemory://observation/obs_mxoh2n2t_0cf9af989fa6
tags: ["CLI help documentation", "search query DSL", "email envelope search", "himalaya email client", "commandrun"]
timestamp: 2026-12-15T09:01:32.117578+00:00
source: agentmemory
session_id: local-7c9f0b7400590b31951410549592ffef9cbf3965caa14dca300743f66eadc3ea
importance: 3
confidence: 1
---
# Summary

The user ran the help command for 'himalaya envelope search' to understand the query syntax and available filters. This information is necessary for performing targeted searches for email envelopes.

## Facts
- himalaya envelope search uses a shared search query DSL regardless of backend.
- Query conditions include: date, after, from, to, subject, body, and flag (seen, answered, flagged, draft).
- Supports logical operators: and, or, not, and parentheses grouping.
- Supports sorting via 'order by <date|from|to|subject> [asc|desc]'.
- Options include mailbox selection (-m), pagination (-p, -s), and account override (-a).

## Concepts
- CLI help documentation
- search query DSL
- email envelope search
- himalaya email client

## Files
- `himalaya`

_Importance: 3 · Confidence: 1_
