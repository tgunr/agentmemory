---
type: CommandRun
title: Inspected himalaya envelope list CLI help
description: Ran /opt/homebrew/bin/himalaya envelope list --help via terminal
resource: agentmemory://observation/obs_my39nmzk_1bef30476fc0
tags: ["himalaya email client CLI", "envelope list command", "command-line help inspection", "commandrun"]
timestamp: 2026-12-25T17:30:27.488731+00:00
source: agentmemory
session_id: local-1e36cc02679216d8454b30a6dc688a90d78a7e3ec989fbba286098def1a96695
importance: 3
confidence: 1
---
# Summary

The agent executed himalaya envelope list --help to discover the CLI options for listing email envelopes. The command succeeded, confirming pagination, mailbox filtering, width control, recipient rendering, and attachment flag options for the himalaya email client.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya envelope list --help 2>&1 | head -40
- Exit code: 0; status: ok; no error
- himalaya envelope list lists envelopes for the active account regardless of backend, ordered by date descending
- Options include --mailbox/-m, --page/-p (default 1), --page-size/-s (default 25), --max-width/-w, --recipient/-r, --has-attachment, --config/-c
- --has-attachment is opt-in and may cost an extra lookup per envelope depending on backend

## Concepts
- himalaya email client CLI
- envelope list command
- command-line help inspection

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
