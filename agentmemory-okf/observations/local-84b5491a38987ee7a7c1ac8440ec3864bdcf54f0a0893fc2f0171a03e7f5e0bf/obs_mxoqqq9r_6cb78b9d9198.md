---
type: CommandRun
title: Check himalaya envelope search help
description: Running terminal command to inspect CLI documentation
resource: agentmemory://observation/obs_mxoqqq9r_6cb78b9d9198
tags: ["CLI help", "Query DSL", "himalaya CLI", "email search syntax", "commandrun"]
timestamp: 2026-12-15T13:32:12.543824+00:00
source: agentmemory
session_id: local-84b5491a38987ee7a7c1ac8440ec3864bdcf54f0a0893fc2f0171a03e7f5e0bf
importance: 3
confidence: 1
---
# Summary

The user executed the help command for the 'himalaya envelope search' tool to understand its syntax and available arguments. This provides the necessary context for constructing complex email search queries using the tool's DSL.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope search --help
- The 'envelope search' command uses a shared search query DSL across different backends
- Query syntax supports conditions like date, from, to, subject, body, and flag
- Supports logical operators: and, or, not, and parentheses
- Sorting is possible via 'order by' with date, from, to, or subject
- Options include --mailbox, --page, --page-size, --account, and --backend (imap, jmap, gmail, etc.)
- Output can be formatted as JSON using the --json flag

## Concepts
- CLI help
- Query DSL
- himalaya CLI
- email search syntax

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
