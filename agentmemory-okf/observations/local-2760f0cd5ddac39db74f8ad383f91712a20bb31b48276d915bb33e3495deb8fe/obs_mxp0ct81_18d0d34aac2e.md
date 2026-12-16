---
type: CommandRun
title: Explore himalaya envelope search CLI
description: Checking help documentation for the himalaya email client
resource: agentmemory://observation/obs_mxp0ct81_18d0d34aac2e
tags: ["CLI help documentation", "Query DSL", "Email envelope search", "himalaya client", "commandrun"]
timestamp: 2026-12-15T18:01:19.345207+00:00
source: agentmemory
session_id: local-2760f0cd5ddac39db74f8ad383f91712a20bb31b48276d915bb33e3495deb8fe
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the 'himalaya' email client's envelope search functionality. This reveals the syntax and available options for querying email envelopes using a unified DSL.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --help
- The search command uses a shared query DSL for filtering envelopes across different backends.
- Supported query conditions include: date, after, from, to, subject, body, and flag.
- Query syntax supports logical operators (and, or, not) and grouping with parentheses.
- Sorting is supported via 'order by' for date, from, to, or subject.
- The --backend flag allows forcing specific protocols like imap, jmap, gmail, msgraph, etc.

## Concepts
- CLI help documentation
- Query DSL
- Email envelope search
- himalaya client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
