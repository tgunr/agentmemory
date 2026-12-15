---
type: CommandRun
title: himalaya envelope search help
description: Exploring the Himalaya CLI envelope search syntax
resource: agentmemory://observation/obs_mxnyytyl_c1d027c4cc94
tags: ["CLI tool", "Query DSL", "Email envelope", "Himalaya CLI", "commandrun"]
timestamp: 2026-12-15T00:34:41.325392+00:00
source: agentmemory
session_id: local-63ef0e08c64efce856783310363a6b6ed2855b0b4c19d5146dffdd0408066ed2
importance: 3
confidence: 1
---
# Summary

The user executed a help command for the Himalaya CLI's envelope search feature. This reveals the syntax for filtering, sorting, and querying email metadata using a unified DSL regardless of the backend.

## Facts
- Command: `himalaya envelope search` is used to query mail envelopes across different backends.
- Query DSL supports conditions: `date`, `after`, `from`, `to`, `subject`, `body`, and `flag` (seen|answered|flagged|draft).
- Supports logical operators: `and`, `or`, `not`, and parentheses for grouping.
- Supports sorting via `order by <date|from|to|subject> [asc|desc]`.
- Options include `--mailbox`, `--page`, `--page-size`, `--recipient`, and `--json`.
- Backend support includes: imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, and smtp.

## Concepts
- CLI tool
- Query DSL
- Email envelope
- Himalaya CLI

_Importance: 3 · Confidence: 1_
