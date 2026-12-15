---
type: CommandRun
title: Discover himalaya envelope search syntax
description: Running help command for himalaya CLI
resource: agentmemory://observation/obs_mxobsy62_29aa3364911e
tags: ["CLI help documentation", "Query DSL", "Email envelope search", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T06:34:01.850175+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 3
confidence: 1
---
# Summary

The user executed the help command for the `himalaya envelope search` tool to understand its query language and available flags. This provides the necessary syntax for filtering, sorting, and paginating through email envelopes via the CLI.

## Facts
- Command: `himalaya envelope search`
- Query DSL supports conditions: `date`, `after`, `from`, `to`, `subject`, `body`, and `flag`
- Logical operators supported: `and`, `or`, `not`, and parentheses
- Sorting supported via `order by [date|from|to|subject] [asc|desc]`
- Options include `--mailbox`, `--page`, `--page-size`, `--recipient`, `--has-attachment`, and `--json`
- Backends supported: `auto`, `imap`, `jmap`, `gmail`, `msgraph`, `maildir`, `m2dir`, `pimdir`, `smtp`

## Concepts
- CLI help documentation
- Query DSL
- Email envelope search
- himalaya CLI

## Files
- `himalaya`

_Importance: 3 · Confidence: 1_
