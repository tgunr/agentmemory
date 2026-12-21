---
type: CommandRun
title: Himalaya envelope list --help output
description: Terminal command executed successfully in 201ms
resource: agentmemory://observation/obs_mxw6l9wk_99c3eb1cb6a7
tags: ["Himalaya CLI", "envelope list command", "email client", "commandrun"]
timestamp: 2026-12-20T18:30:15.140070+00:00
source: agentmemory
session_id: local-a8d9c7052460ce709afc2ee9d479c2c32677043fc5d8b73bde5eb92b0487eb0b
importance: 3
confidence: 1
---
# Summary

The terminal ran himalaya envelope list --help followed by the start of envelope search --help. The output documents CLI options for listing email envelopes, including mailbox filtering, pagination, width control, recipient rendering, attachment flag, config/account/backend overrides, JSON output, and log level filtering. Envelopes default to page 1 with page-size 25 and are ordered most recent first.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help 2&>1; echo ---; /opt/homebrew/bin/himalaya envelope search --help 2&>1 | head -40
- Status: ok, duration_ms: 201, tool_call_id: call_f3a05194e5bc4f2ece746b32
- Envelopes are ordered by date descending; use envelope search to filter/sort with shared query DSL
- Options include --mailbox <NAME>, --page <N> (default 1), --page-size <N> (default 25), --max-width <COLUMNS>, --recipient, --has-attachment
- Config/account/backend overrides: --config <PATH>, --account <NAME>, --backend <BACKEND>
- Backend possible values: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- Supports --json output and --log-level <LEVEL> with values off/error/warn/info/debug

## Concepts
- Himalaya CLI
- envelope list command
- email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
