---
type: CommandRun
title: himalaya envelope list --help lookup
description: Inspected CLI help for listing email envelopes
resource: agentmemory://observation/obs_mxz2jyqh_b59b437ffaeb
tags: ["himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-22T19:00:34.073124+00:00
source: agentmemory
session_id: local-4a5cd934ecd1d14464e72f8d0a05608f76d11a2546a0f6f17ea6a1b818e9095d
importance: 2
confidence: 1
---
# Summary

Ran himalaya's envelope list help to discover available CLI options for listing mail. Confirmed pagination, mailbox selection, recipient rendering, attachment population, and backend/account overrides are supported.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help
- Exit code 0, no error
- Supports options: -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config, -a/--account, -b/--backend
- Envelopes ordered by date descending; use envelope search for filtering/sorting

## Concepts
- himalaya CLI
- email envelope listing

_Importance: 2 · Confidence: 1_
