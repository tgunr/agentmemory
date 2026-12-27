---
type: CommandRun
title: himalaya envelope list --help output
description: Inspected CLI options for listing email envelopes
resource: agentmemory://observation/obs_my1wckiw_b96252b07646
tags: ["himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-24T18:30:09.896598+00:00
source: agentmemory
session_id: local-e379f14d4ddd031abf5a350cd30842f8e6780c4e7d73dc8ac0ac91379f3a66d6
importance: 2
confidence: 1
---
# Summary

Ran himalaya envelope list --help to discover available flags for listing emails. Confirmed pagination, mailbox selection, recipient display, and attachment detection options; no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help
- Exit code: 0, no error
- Options: -m/--mailbox (mailbox name/alias), -p/--page (default 1), -s/--page-size (default 25), -w/--max-width (terminal columns), -r/--recipient (show To instead of From), --has-attachment (opt-in attachment column)
- Envelopes ordered by date descending; use envelope search for filtering/sorting
- Mailbox defaults to alias mapped to inbox when omitted

## Concepts
- himalaya CLI
- email envelope listing

_Importance: 2 · Confidence: 1_
