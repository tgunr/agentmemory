---
type: CommandRun
title: Explore himalaya envelope search CLI
description: Investigating envelope search syntax and listing capabilities
resource: agentmemory://observation/obs_mxnsmacq_225f28e7a2e0
tags: ["CLI search DSL", "email envelope pagination", "himalaya CLI", "commandrun"]
timestamp: 2026-12-14T21:36:58.346714+00:00
source: agentmemory
session_id: local-0d04c60c94b5c70764dffe2738a53f81a9d351c32fa565704cc85d7957837812
importance: 3
confidence: 1
---
# Summary

The user investigated the `himalaya` CLI tool to understand how to search and list email envelopes. This provides the necessary syntax for filtering and paginating mail data in subsequent tasks.

## Facts
- Command `himalaya envelope search --help` was run to inspect the search DSL.
- The search DSL supports date clauses (date, after, to), patterns (from, to, subject, body), and flags (seen, answered, flagged, draft).
- Sorting is supported via `order by <date|from|to|subject> [asc|desc]`.
- Command `himalaya envelope list` was executed with `--account default`, `-m INBOX`, `-p 1`, and `-s 30` to retrieve the first page of inbox envelopes.

## Concepts
- CLI search DSL
- email envelope pagination
- himalaya CLI

_Importance: 3 · Confidence: 1_
