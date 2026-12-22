---
type: CommandRun
title: himalaya envelope list/search CLI help
description: Inspected himalaya mail envelope command usage for listing and filtering mail
resource: agentmemory://observation/obs_mxxdgia4_230312fcbc7a
tags: ["himalaya CLI", "envelope command", "mail query DSL", "pagination", "terminal help", "commandrun"]
timestamp: 2026-12-21T14:30:16.204787+00:00
source: agentmemory
session_id: local-12829d32f6cbb87474c57715014ab923ffedd6514da111790c40c255ece1f607
importance: 2
confidence: 1
---
# Summary

The help output defines envelope listing and searching for himalaya mail envelopes. It shows backend-independent behavior, pagination defaults, and a shared query DSL for date, sender/recipient, subject, body, and flag conditions with sorting. This is useful for scripting reliable mail queries without guessing CLI syntax.

## Facts
- Executed terminal commands to inspect help for /opt/homebrew/bin/himalaya envelope list and envelope search, combining stdout/stderr and limiting output to the first 40 lines per help; both succeeded with exit code 0.
- envelope list reports envelopes for the active account regardless of backend, ordered by date descending with most recent first; -m/--mailbox looks up aliases case-insensitively or accepts backend-native ids; -p/--page starts at 1; -s/--page-size uses the envelope.list.page-size config or falls back to 25; -w/--max-width overrides terminal width; -r/--recipient renders To instead of From; --has-attachment is opt-in and may cost an extra lookup; -c/--config overrides the config path.
- envelope search takes a trailing QUERY positional and uses the shared search DSL; date clauses target the Date header sent-at and text clauses use case-insensitive substring matching.
- Supported search conditions are date <yyyy-mm-dd>, after <yyyy-mm-dd>, from pattern, to pattern, subject pattern, body pattern, and flag seen|answered|flagged|draft; combine with and, or, not and group with parentheses; sort with order by <date|from|to|subject> [asc|desc].
- envelope search shares -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, and -r/--recipient with envelope list; omitted mailbox falls back to the inbox alias, page defaults to 1, and page-size uses config or fallback 25.

## Concepts
- himalaya CLI
- envelope command
- mail query DSL
- pagination
- terminal help

_Importance: 2 · Confidence: 1_
