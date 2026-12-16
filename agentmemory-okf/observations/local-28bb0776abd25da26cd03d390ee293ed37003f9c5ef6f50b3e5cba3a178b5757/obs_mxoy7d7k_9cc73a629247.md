---
type: CommandRun
title: Explore himalaya envelope search CLI
description: Running help command for himalaya envelope search
resource: agentmemory://observation/obs_mxoy7d7k_9cc73a629247
tags: ["CLI help documentation", "search query DSL", "himalaya email client", "email envelope search", "commandrun"]
timestamp: 2026-12-15T17:01:06.080676+00:00
source: agentmemory
session_id: local-28bb0776abd25da26cd03d390ee293ed37003f9c5ef6f50b3e5cba3a178b5757
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the `himalaya envelope search` tool to understand its syntax and available filters. This provides the necessary context for querying email envelopes using the himalaya CLI.

## Facts
- The command used was `himalaya envelope search --help`
- Supports a shared search query DSL regardless of backend
- Query conditions include: `date`, `after`, `from`, `to`, `subject`, `body`, and `flag`
- Supports sorting via `order by <date|from|to|subject> [asc|desc]`
- Key options: `--mailbox`, `--page`, `--page-size`, `--recipient`, `--has-attachment`, `--account`, and `--backend`
- Backends include: imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp

## Concepts
- CLI help documentation
- search query DSL
- himalaya email client
- email envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
