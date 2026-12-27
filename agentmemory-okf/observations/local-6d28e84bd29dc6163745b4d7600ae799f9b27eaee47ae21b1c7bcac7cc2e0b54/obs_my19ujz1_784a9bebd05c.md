---
type: CommandRun
title: Inspected himalaya envelope list and search CLI help
description: Ran himalaya envelope list --help and envelope search --help to confirm CLI options and query syntax
resource: agentmemory://observation/obs_my19ujz1_784a9bebd05c
tags: ["himalaya CLI", "email envelope listing", "search query DSL", "mailbox aliases", "pagination", "commandrun"]
timestamp: 2026-12-24T08:00:17.821141+00:00
source: agentmemory
session_id: local-6d28e84bd29dc6163745b4d7600ae799f9b27eaee47ae21b1c7bcac7cc2e0b54
importance: 2
confidence: 1
---
# Summary

The agent ran help commands for himalaya envelope list and envelope search to learn the available options and query syntax. This information is useful for scripting email envelope listing and filtering without guessing CLI flags or DSL operators. The command completed successfully with exit code 0.

## Facts
- himalaya envelope list lists envelopes for the active account, ordered by date descending with most recent first.
- envelope list supports -m/--mailbox, -p/--page (default 1), -s/--page-size (falls back to envelope.list.page-size config or 25), -w/--max-width, -r/--recipient, --has-attachment, and -c/--config.
- himalaya envelope search uses a shared query DSL with conditions date, after, from, to, subject, body, and flag for seen, answered, flagged, or draft, combined with and/or/not and parentheses.
- envelope search supports sorting with order by date, from, to, or subject, optionally asc or desc, and accepts -m/--mailbox, -p/--page, and -s/--page-size.
- Both commands resolve mailbox names against a mailbox alias mapping case-insensitively and accept raw backend-native ids when no alias matches; omitting mailbox falls back to the inbox alias id.

## Concepts
- himalaya CLI
- email envelope listing
- search query DSL
- mailbox aliases
- pagination

_Importance: 2 · Confidence: 1_
