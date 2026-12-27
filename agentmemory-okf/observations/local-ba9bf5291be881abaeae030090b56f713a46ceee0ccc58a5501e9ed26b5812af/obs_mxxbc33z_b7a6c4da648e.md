---
type: CommandRun
title: himalaya envelope list --help output
description: Terminal command executed successfully
resource: agentmemory://observation/obs_mxxbc33z_b7a6c4da648e
tags: ["himalaya email CLI", "envelope list command", "command-line help output", "commandrun"]
timestamp: 2026-12-21T13:30:50.687868+00:00
source: agentmemory
session_id: local-ba9bf5291be881abaeae030090b56f713a46ceee0ccc58a5501e9ed26b5812af
importance: 2
confidence: 1
---
# Summary

The agent ran `himalaya envelope list --help` to inspect the CLI options for listing email envelopes in the himalaya email client. The command succeeded with exit code 0 in 233ms, revealing options for mailbox selection, pagination, width, recipient rendering, attachment detection, and config path override.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help 2&>1 | head -40
- Exit code: 0, status: ok, duration: 233ms
- Envelopes ordered by date descending; use `envelope search` to filter/sort with shared DSL
- Options include --mailbox, --page (default 1), --page-size (fallback 25), --max-width, --recipient, --has-attachment, --config
- Task ID: cron:4146a8cc1cca:dd6ad87e06434ed7a086bd4fe5e5bce2

## Concepts
- himalaya email CLI
- envelope list command
- command-line help output

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
