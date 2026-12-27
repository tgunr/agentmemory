---
type: CommandRun
title: Himalaya envelope search help output
description: Terminal command ran successfully and printed himalaya envelope search usage and options.
resource: agentmemory://observation/obs_my1lmwaq_35de4c9c9363
tags: ["Himalaya CLI", "email envelope search", "query DSL", "mailbox aliases", "pagination", "commandrun"]
timestamp: 2026-12-24T13:30:15.938860+00:00
source: agentmemory
session_id: local-fab192e613ee4aae70104c0acd224cbd0b3139cb7ca8494d11afec7e74fb5394
importance: 2
confidence: 1
---
# Summary

A terminal command successfully retrieved help for himalaya envelope search. The output documents how to query email envelopes by fields, flags, sorting, mailbox aliases, and pagination, which is useful for subsequent email search operations.

## Facts
- Command was /opt/homebrew/bin/himalaya envelope search --help 2>&1 | head -40 and exited with code 0 with no error.
- himalaya envelope search searches envelopes for the active account using a shared search query DSL independent of the underlying backend.
- Query conditions include date with yyyy-mm-dd, after with yyyy-mm-dd, from pattern, to pattern, subject pattern, body pattern, and flag values seen, answered, flagged, or draft; conditions combine with and, or, not and can be grouped with parentheses.
- Sorting uses order by date, from, to, or subject with optional asc or desc.
- Options include -m/--mailbox NAME, which matches mailbox names against [mailbox.alias] case-insensitively, accepts raw backend-native ids, returns them verbatim when no alias matches, and defaults to the inbox alias when omitted; -p/--page N starts at page 1 with default 1; -s/--page-size N uses envelope.list.page-size config when omitted with hard fallback 25; -w/--max-width COLUMNS controls rendered table width; -r/--recipient renders To recipients instead of From senders.

## Concepts
- Himalaya CLI
- email envelope search
- query DSL
- mailbox aliases
- pagination

_Importance: 2 · Confidence: 1_
