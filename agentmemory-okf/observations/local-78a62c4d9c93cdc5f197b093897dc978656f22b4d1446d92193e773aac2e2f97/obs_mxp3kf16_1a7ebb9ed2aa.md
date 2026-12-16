---
type: CommandRun
title: Himalaya CLI: envelope search help
description: Exploring himalaya envelope search command syntax
resource: agentmemory://observation/obs_mxp3kf16_1a7ebb9ed2aa
tags: ["CLI help", "search DSL", "email backend", "himalaya envelope search", "commandrun"]
timestamp: 2026-12-15T19:31:13.050965+00:00
source: agentmemory
session_id: local-78a62c4d9c93cdc5f197b093897dc978656f22b4d1446d92193e773aac2e2f97
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the 'himalaya envelope search' tool to understand its syntax and query capabilities. This provides the necessary context for performing advanced mailbox searches using the DSL.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help
- Supports a shared search query DSL for envelopes regardless of backend.
- Query conditions include: date, after, from, to, subject, body, and flag (seen, answered, flagged, draft).
- Sorting is supported via 'order by' with date, from, to, or subject.
- Available backends: imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp.
- Supports JSON output via --json flag.

## Concepts
- CLI help
- search DSL
- email backend
- himalaya envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
