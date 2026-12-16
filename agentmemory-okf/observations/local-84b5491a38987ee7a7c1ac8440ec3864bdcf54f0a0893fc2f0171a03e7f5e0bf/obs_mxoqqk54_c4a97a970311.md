---
type: CommandRun
title: Himalaya CLI help discovery
description: Investigating himalaya envelope list command options
resource: agentmemory://observation/obs_mxoqqk54_c4a97a970311
tags: ["CLI help documentation", "email envelope management", "multi-backend mail client", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T13:32:04.600204+00:00
source: agentmemory
session_id: local-84b5491a38987ee7a7c1ac8440ec3864bdcf54f0a0893fc2f0171a03e7f5e0bf
importance: 2
confidence: 1
---
# Summary

The user ran the help command for the 'himalaya envelope list' tool to understand its parameters and capabilities. This provides insight into how to programmatically or via CLI list, filter, and paginate email envelopes across different backends.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help
- Envelopes are ordered by date descending by default.
- Supports filtering via 'envelope search' using a shared query DSL.
- Options include mailbox selection (-m), pagination (-p, -s), and backend forcing (-b).
- Backend options: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp.
- JSON output can be enabled with the --json flag.

## Concepts
- CLI help documentation
- email envelope management
- multi-backend mail client
- himalaya CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
