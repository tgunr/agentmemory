---
type: CommandRun
title: Explore himalaya envelope search CLI
description: Checking help documentation for the himalaya envelope search command
resource: agentmemory://observation/obs_mxop1y2w_963bfae5cefc
tags: ["CLI help documentation", "Domain Specific Language (DSL)", "Email envelope search", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T12:44:56.648872+00:00
source: agentmemory
session_id: local-e46bedce477bbf6a37593543ed851b2850ace0d94fd6e12858f5564ae44213d5
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the Himalaya CLI to understand the syntax and options for searching email envelopes. This provides the necessary context for constructing complex search queries across different mail protocols.

## Facts
- The command `himalaya envelope search` uses a shared search query DSL.
- Supported query conditions include `date`, `after`, `from`, `to`, `subject`, `body`, and `flag`.
- Logical operators `and`, `or`, `not`, and parentheses are supported.
- Sorting is available via `order by <date|from|to|subject> [asc|desc]`.
- Backends supported include imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, and smtp.
- The `--json` flag enables JSON output for machine readability.

## Concepts
- CLI help documentation
- Domain Specific Language (DSL)
- Email envelope search
- himalaya CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
