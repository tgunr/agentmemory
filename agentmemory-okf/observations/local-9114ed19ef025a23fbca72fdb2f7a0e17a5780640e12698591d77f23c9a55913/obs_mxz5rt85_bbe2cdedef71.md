---
type: CommandRun
title: Checked himalaya envelope list help
description: Routine help lookup for email envelope listing CLI
resource: agentmemory://observation/obs_mxz5rt85_bbe2cdedef71
tags: ["himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-22T20:30:39.029510+00:00
source: agentmemory
session_id: local-9114ed19ef025a23fbca72fdb2f7a0e17a5780640e12698591d77f23c9a55913
importance: 2
confidence: 1
---
# Summary

Ran the himalaya envelope list help command to discover available options for listing email envelopes. The output documents mailbox selection, pagination, width control, recipient rendering, attachment flag, and config override options.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help
- Exit code 0, no error
- Options: -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- Envelopes ordered by date descending (most recent first)
- Default page size 25; page numbering starts at 1

## Concepts
- himalaya CLI
- email envelope listing

_Importance: 2 · Confidence: 1_
