---
type: CommandRun
title: Himalaya CLI help discovery
description: Exploring envelope search syntax and options
resource: agentmemory://observation/obs_mxot6qnq_a9ec3c6ee528
tags: ["CLI help", "query DSL", "email search syntax", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T14:40:38.774137+00:00
source: agentmemory
session_id: local-4809ca9e5d3e2a7df49e6050e07d7f5c03882a417068cba356a3d2997e646e13
importance: 2
confidence: 1
---
# Summary

The user ran the help command for the Himalaya CLI envelope search tool to understand the query syntax and available flags. This provides the necessary context for performing filtered email searches via the terminal.

## Facts
- Command used: `/opt/homebrew/bin/himalaya envelope search --help`
- Supports a shared search query DSL regardless of backend.
- Query conditions include: `date`, `after`, `from`, `to`, `subject`, `body`, and `flag`.
- Supports boolean operators: `and`, `or`, `not` and parentheses.
- Sorting available via `order by <date|from|to|subject> [asc|desc]`.
- Backends supported: imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp.

## Concepts
- CLI help
- query DSL
- email search syntax
- himalaya CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
