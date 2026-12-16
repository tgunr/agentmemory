---
type: CommandRun
title: Explore himalaya CLI envelope list command
description: Checking help documentation for himalaya envelope list
resource: agentmemory://observation/obs_mxop1ujq_2ee18a23a659
tags: ["CLI help documentation", "email envelope management", "himalaya CLI", "backend abstraction", "commandrun"]
timestamp: 2026-12-15T12:44:52.070180+00:00
source: agentmemory
session_id: local-e46bedce477bbf6a37593543ed851b2850ace0d94fd6e12858f5564ae44213d5
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the 'himalaya envelope list' tool to understand its CLI arguments and capabilities. This provides information on how to list and filter email envelopes across different backends.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --help
- Envelopes are ordered by date descending by default
- Supports filtering via `envelope search` using a shared DSL
- Allows specifying mailbox via -m/--mailbox, page via -p/--page, and account via -a/--account
- Supports multiple backends: imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- JSON output can be enabled via --json flag

## Concepts
- CLI help documentation
- email envelope management
- himalaya CLI
- backend abstraction

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
