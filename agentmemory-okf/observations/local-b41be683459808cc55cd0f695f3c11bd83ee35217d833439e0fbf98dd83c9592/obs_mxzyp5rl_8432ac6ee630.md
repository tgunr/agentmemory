---
type: CommandRun
title: Himalaya envelope list help inspected
description: Retrieved CLI options for listing email envelopes
resource: agentmemory://observation/obs_mxzyp5rl_8432ac6ee630
tags: ["himalaya CLI", "email envelope listing", "CLI help inspection", "commandrun"]
timestamp: 2026-12-23T10:00:24.177994+00:00
source: agentmemory
session_id: local-b41be683459808cc55cd0f695f3c11bd83ee35217d833439e0fbf98dd83c9592
importance: 2
confidence: 1
---
# Summary

Ran the himalaya CLI help for envelope list to understand available filtering and pagination options. The command succeeded and documented mailbox selection, paging, width, recipient rendering, attachment flag, and config override options.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help
- Exit code 0, no error
- Lists envelopes for active account, ordered by date descending
- Options: --mailbox/-m (mailbox name or raw id), --page/-p (default 1), --page-size/-s (default 25), --max-width/-w (terminal columns), --recipient/-r (render To instead of From), --has-attachment (opt-in ATT column), --config/-c (config path override)

## Concepts
- himalaya CLI
- email envelope listing
- CLI help inspection

_Importance: 2 · Confidence: 1_
