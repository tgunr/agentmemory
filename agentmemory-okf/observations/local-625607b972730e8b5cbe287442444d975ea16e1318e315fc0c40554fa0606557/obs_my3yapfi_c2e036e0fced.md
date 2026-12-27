---
type: CommandRun
title: himalaya envelope list help displayed
description: Terminal command showing CLI options for listing email envelopes
resource: agentmemory://observation/obs_my3yapfi_c2e036e0fced
tags: ["himalaya CLI", "email envelope listing", "command-line help output", "commandrun"]
timestamp: 2026-12-26T05:00:14.526888+00:00
source: agentmemory
session_id: local-625607b972730e8b5cbe287442444d975ea16e1318e315fc0c40554fa0606557
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to print the help text for himalaya envelope list, confirming available CLI flags and defaults for listing email envelopes. The command completed successfully with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help 2>&1 | head -40
- Exit code: 0, duration: 272 ms, status: ok
- Lists envelopes for the active account ordered by date descending
- Options: -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- Envelope search supports shared search query DSL for filtering and sorting

## Concepts
- himalaya CLI
- email envelope listing
- command-line help output

_Importance: 3 · Confidence: 1_
