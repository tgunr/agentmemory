---
type: CommandRun
title: himalaya envelope search help
description: Exploring the himalaya CLI for envelope searching
resource: agentmemory://observation/obs_mxoi4nt9_5875dedf8c3d
tags: ["CLI help", "Query DSL", "Email envelope search", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T09:31:05.997341+00:00
source: agentmemory
session_id: local-19f276f14c7daf28f9aaa6ed833c2e8e391aef98c6469c733d6f749d059ad13f
importance: 2
confidence: 1
---
# Summary

The user executed the help command for `himalaya envelope search` to understand the syntax and available filters for searching email envelopes. This provides the necessary knowledge to construct complex queries for mail retrieval.

## Facts
- Command `himalaya envelope search` uses a shared query DSL to search envelopes across backends.
- Supported query conditions include: `date`, `after`, `from`, `to`, `subject`, `body`, and `flag`.
- Supports logical operators `and`, `or`, `not`, and grouping with parentheses.
- Supports sorting with `order by <date|from|to|subject> [asc|desc]`.
- Options include `--mailbox`, `--page`, `--page-size`, `--recipient`, `--has-attachment`, and `--json`.
- Backends supported via `--backend`: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp.

## Concepts
- CLI help
- Query DSL
- Email envelope search
- himalaya CLI

_Importance: 2 · Confidence: 1_
