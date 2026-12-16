---
type: CommandRun
title: Explore himalaya envelope list CLI
description: Checking help documentation for the himalaya CLI tool
resource: agentmemory://observation/obs_mxp1f9hv_48c0da02bfc0
tags: ["CLI help documentation", "himalaya CLI", "email envelope management", "search query DSL", "commandrun"]
timestamp: 2026-12-15T18:31:13.363764+00:00
source: agentmemory
session_id: local-eb68aa9046af4c36029cbe4f36b403a28f10de83580417e40b554850a8171b1b
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the 'himalaya envelope list' subcommand to understand how to list and filter mail envelopes. This provides insight into the available CLI arguments for mailbox, account, and backend management.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --help
- Envelopes are ordered by date descending (most recent first)
- Supports filtering/sorting via 'envelope search' using a shared search query DSL
- Provides options for mailbox selection, pagination, recipient rendering, and backend forcing (imap, jmap, gmail, etc.)
- Supports JSON output via the --json flag

## Concepts
- CLI help documentation
- himalaya CLI
- email envelope management
- search query DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
