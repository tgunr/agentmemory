---
type: CommandRun
title: himalaya envelope search CLI help inspected
description: Ran himalaya envelope search --help to document search DSL and options
resource: agentmemory://observation/obs_my2fn0wt_e1d16dd70685
tags: ["himalaya CLI", "email search DSL", "envelope search", "command-line help", "commandrun"]
timestamp: 2026-12-25T03:30:10.397506+00:00
source: agentmemory
session_id: local-0f3ce969269ef78c6f2fb8ba1da721a8b651d7f73f7924d97a895420ed2c8abc
importance: 4
confidence: 1
---
# Summary

The terminal successfully executed `himalaya envelope search --help`, returning the CLI reference for envelope searching. The output details the shared search query DSL, including filter conditions, boolean logic, sorting, and pagination options. This information is relevant for understanding how to query email envelopes in Himalaya programmatically or via scripts.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --help 2>&1 | head -60
- Exit code: 0, status: ok, no error
- Search DSL supports conditions: date, after, from, to, subject, body, flag (seen|answered|flagged|draft)
- Boolean operators: and, or, not; grouping with parentheses; sort with order by date|from|to|subject [asc|desc]
- Options include --mailbox, --page (default 1), --page-size (default 25), --max-width, --recipient, --has-attachment, --config, --account
- Mailbox aliases matched case-insensitively; raw backend IDs accepted
- Config path overridable via -c/--config or HIMALAYA_CONFIG environment variable

## Concepts
- himalaya CLI
- email search DSL
- envelope search
- command-line help

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
