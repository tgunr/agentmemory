---
type: CommandRun
title: Explore himalaya envelope search CLI
description: Running help command for himalaya envelope search
resource: agentmemory://observation/obs_mxox736g_c4d1eb61df43
tags: ["CLI help", "Query DSL", "Email search", "himalaya envelope search", "commandrun"]
timestamp: 2026-12-15T16:32:53.464419+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 2
confidence: 1
---
# Summary

The user investigated the available options and syntax for the `himalaya envelope search` command. This provides the necessary understanding of how to filter and sort email envelopes using the tool's DSL.

## Facts
- The command `himalaya envelope search --help` was executed.
- The search tool uses a shared search query DSL regardless of the backend.
- Query conditions include date filters (date, after, to), text patterns (from, to, subject, body), and flags (seen, answered, flagged, draft).
- Supported backends include imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, and smtp.
- Options allow specifying mailbox, pagination, recipients instead of senders, and JSON output.

## Concepts
- CLI help
- Query DSL
- Email search
- himalaya envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
