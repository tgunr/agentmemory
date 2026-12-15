---
type: CommandRun
title: Explore himalaya envelope CLI
description: Checking help and listing envelopes
resource: agentmemory://observation/obs_mxnzwjf2_584bc0be9acf
tags: ["CLI help documentation", "Query DSL", "Email envelope management", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T01:00:53.966645+00:00
source: agentmemory
session_id: local-2871946c0696b39f8d6e5c7391d3057f413020ae229089e3adf0eaf3ede51e82
importance: 3
confidence: 1
---
# Summary

The user investigated the capabilities of the `himalaya` CLI tool, specifically focusing on the `envelope` subcommand. This provides the syntax for searching and listing email envelopes, which is essential for future mailbox operations.

## Facts
- Command used: `himalaya envelope search --help` and `himalaya envelope list --account default --page-size 20 --json`
- The `himalaya envelope search` command supports a query DSL with conditions like `date`, `from`, `to`, `subject`, `body`, and `flag`.
- Query syntax supports boolean operators `and`, `or`, `not` and grouping with parentheses.
- Sorting can be performed using `order by <date|from|to|subject> [asc|desc]`.
- Account configuration is managed via TOML files, with the `default` account being queried.

## Concepts
- CLI help documentation
- Query DSL
- Email envelope management
- himalaya CLI

## Files
- `N/A`

_Importance: 3 · Confidence: 1_
