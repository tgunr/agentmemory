---
type: CommandRun
title: himalaya envelope search --help documents query DSL and options
description: Help output for the email CLI's envelope search command
resource: agentmemory://observation/obs_mx7h4avg_a010fb0acc45
tags: ["himalaya email CLI", "envelope search", "search query DSL", "mailbox aliases", "IMAP/JMAP/Gmail backends", "CLI help output", "commandrun"]
timestamp: 2026-12-03T11:30:44.620267+00:00
source: agentmemory
session_id: local-ca0adc6b774734b52aeb6cb72c85ba3fdace5e4f82b98e223025d9bc7a796252
importance: 2
confidence: 1
---
# Summary

Queried the himalaya CLI help for `envelope search` to confirm the available filter/sort query syntax and options. This documents how to search mail envelopes by date, sender, subject, body, or flag, plus pagination, mailbox selection, output format, and backend override behavior.

## Facts
- `himalaya envelope search` uses a shared search query DSL regardless of backend, targeting the `Date:` header for date clauses and case-insensitive substring matching for text clauses
- Query conditions: `date <yyyy-mm-dd>`, `after <yyyy-mm-dd>`, `from <pattern>`, `to <pattern>`, `subject <pattern>`, `body <pattern>`, `flag <seen|answered|flagged|draft>`
- Conditions combine with `and`, `or`, `not` and parentheses; sorting via `order by <date|from|to|subject> [asc|desc]`
- Options include `-m/--mailbox <NAME>` (case-insensitive alias lookup; defaults to `inbox` alias), `-p/--page <N>` (default 1), `-s/--page-size <N>` (falls back to `envelope.list.page-size`, then 25)
- Additional options: `-w/--max-width`, `-r/--recipient`, `--has-attachment`, `-c/--config <PATH>` (env `HIMALAYA_CONFIG`), `-a/--account <NAME>`, `--json`, `--log-level`
- `-b/--backend <BACKEND>` defaults to `auto`; possible values: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp; only consumed by shared commands (`mailboxes`, `envelopes`, `flags`, `messages`)
- Command exited with code 0

## Concepts
- himalaya email CLI
- envelope search
- search query DSL
- mailbox aliases
- IMAP/JMAP/Gmail backends
- CLI help output

_Importance: 2 · Confidence: 1_
