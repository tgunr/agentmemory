---
type: CommandRun
title: himalaya envelope search --help
description: Discovering command syntax for searching mail envelopes
resource: agentmemory://observation/obs_mxofzcgv_8ed5c0b1a9f7
tags: ["CLI help documentation", "search DSL", "mail envelope search", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T08:30:58.783973+00:00
source: agentmemory
session_id: local-1aea634bef6d505f9a6600cfa40b67eca30afa11bf28c863e9ae162d558cf0f0
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the `himalaya envelope search` tool to understand the available query syntax and options. This is part of exploring the CLI capabilities for interacting with mail envelopes across different backends.

## Facts
- Command: `himalaya envelope search`
- Supports a shared search query DSL for cross-backend envelope searching
- Query conditions include: `date`, `after`, `from`, `to`, `subject`, `body`, and `flag`
- Supports logical operators: `and`, `or`, `not`, and parentheses
- Sort options: `order by <date|from|to|subject> [asc|desc]`
- Common options: `--mailbox`, `--page`, `--page-size`, `--account`, and `--backend`
- Output can be enabled via `--json` flag

## Concepts
- CLI help documentation
- search DSL
- mail envelope search
- himalaya CLI

_Importance: 2 · Confidence: 1_
