---
type: CommandRun
title: himalaya envelope search --help
description: Discovered CLI usage for searching mail envelopes
resource: agentmemory://observation/obs_mxouznus_5ca5faf64936
tags: ["CLI help", "query DSL", "mail envelope search", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T15:31:07.780195+00:00
source: agentmemory
session_id: local-597d98abdc7005242c82ccc21efe030e7911633e6eb0880b2c21d09426525a90
importance: 3
confidence: 1
---
# Summary

The user executed the help command for the `himalaya` CLI tool to understand the syntax for searching mail envelopes. This reveals the capabilities of the underlying search DSL and available filtering/sorting options.

## Facts
- The command `himalaya envelope search` uses a shared search query DSL.
- Supported filters include `date`, `after`, `from`, `to`, `subject`, `body`, and `flag`.
- Boolean logic (`and`, `or`, `not`) and grouping with parentheses are supported.
- Sorting is available via `order by <date|from|to|subject> [asc|desc]`.
- Flags like `--json`, `--mailbox`, `--account`, and `--backend` are available for customization.

## Concepts
- CLI help
- query DSL
- mail envelope search
- himalaya CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
