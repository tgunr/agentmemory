---
type: CommandRun
title: himalaya envelope list --help output
description: Inspecting CLI options for listing email envelopes
resource: agentmemory://observation/obs_mxvut1rn_8bbe38ee7615
tags: ["himalaya email CLI", "envelope list command", "command-line email client", "commandrun"]
timestamp: 2026-12-20T13:00:22.449129+00:00
source: agentmemory
session_id: local-5885d6c4c156375d12905f09440756c8fa3cab2cc0e6d973a35cb55368b0f168
importance: 3
confidence: 1
---
# Summary

Ran `himalaya envelope list --help` to inspect the CLI options for listing email envelopes. The command lists envelopes for the active account in date-descending order and supports pagination, mailbox selection, recipient/sender rendering, attachment flagging, and config override.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help
- Lists envelopes for the active account, ordered by date descending (most recent first)
- Usage: himalaya envelope list [OPTIONS]
- Options: -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient, --has-attachment (opt-in, may cost extra lookup per envelope), -c/--config
- --recipient renders To: instead of From:, useful for sent folders
- Use `envelope search` to filter/sort with shared search query DSL
- Exit code: 0

## Concepts
- himalaya email CLI
- envelope list command
- command-line email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
