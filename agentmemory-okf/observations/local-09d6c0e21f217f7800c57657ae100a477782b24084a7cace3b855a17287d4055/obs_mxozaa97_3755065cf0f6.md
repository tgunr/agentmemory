---
type: CommandRun
title: Explore himalaya envelope search CLI
description: Checking help documentation for the himalaya mail client
resource: agentmemory://observation/obs_mxozaa97_3755065cf0f6
tags: ["CLI help documentation", "search query DSL", "email protocols", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T17:31:21.835737+00:00
source: agentmemory
session_id: local-09d6c0e21f217f7800c57657ae100a477782b24084a7cace3b855a17287d4055
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the `himalaya` CLI tool to understand the syntax for searching email envelopes. This reveals the capabilities of the search DSL and available filtering/sorting options.

## Facts
- The command `himalaya envelope search` uses a shared search query DSL.
- Supported query conditions include `date`, `after`, `from`, `to`, `subject`, `body`, and `flag`.
- Logical operators `and`, `or`, `not` and parentheses are supported for grouping.
- Sorting is available via `order by <date|from|to|subject> [asc|desc]`.
- The tool supports multiple backends including imap, jmap, gmail, msgraph, maildir, and smtp.
- JSON output can be enabled with the `--json` flag.

## Concepts
- CLI help documentation
- search query DSL
- email protocols
- himalaya CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
