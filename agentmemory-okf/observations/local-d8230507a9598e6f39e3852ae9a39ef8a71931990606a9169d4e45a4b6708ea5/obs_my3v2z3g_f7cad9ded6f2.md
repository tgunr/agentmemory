---
type: CommandRun
title: Listed cron directory and himalaya envelope list help
description: Terminal command run to inspect ~/.hermes/cron/ and himalaya envelope list options
resource: agentmemory://observation/obs_my3v2z3g_f7cad9ded6f2
tags: ["cron lock files", "himalaya CLI email client", "envelope list command", "commandrun"]
timestamp: 2026-12-26T03:30:14.956719+00:00
source: agentmemory
session_id: local-d8230507a9598e6f39e3852ae9a39ef8a71931990606a9169d4e45a4b6708ea5
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the ~/.hermes/cron/ directory, revealing numerous empty .fire-*.lock files, and retrieved the help text for the himalaya envelope list subcommand. The command completed successfully, providing context about cron lock files and email envelope listing options for the himalaya CLI mail client.

## Facts
- Command executed: ls -la ~/.hermes/cron/ 2>/dev/null | head -20 followed by himalaya envelope list --account default --help
- ~/.hermes/cron/ contains multiple empty .fire-*.lock files dated from Aug through Dec 2025
- himalaya envelope list lists envelopes for the active account ordered by date descending
- himalaya envelope list options include --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config
- Command exit code was 0 with no error

## Concepts
- cron lock files
- himalaya CLI email client
- envelope list command

## Files
- `~/.hermes/cron/`

_Importance: 3 · Confidence: 1_
