---
type: CommandRun
title: himalaya envelope list/search help output
description: Terminal command to view CLI help for himalaya email client envelope commands
resource: agentmemory://observation/obs_my45smon_d628b5bf8cfc
tags: ["CLI help documentation", "himalaya email client", "envelope list command", "TOML configuration", "commandrun"]
timestamp: 2026-12-26T08:30:08.087241+00:00
source: agentmemory
session_id: local-f9ea97e5184b3546600f442fe5219c51b06c8b9a7ae29c82d68b1ff2a980e8b7
importance: 2
confidence: 1
---
# Summary

The user ran help commands for the himalaya email CLI to inspect the envelope list and search subcommands. The output documents available flags, default page size of 25, TOML-based account configuration, and multi-backend support including IMAP, JMAP, Gmail, and others. This establishes the CLI interface for envelope operations.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --help; echo "=== SEARCH ==="; /opt/homebrew/bin/himalaya envelope search --help
- Tool call succeeded with status ok, duration 326ms
- himalaya envelope list options include: --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config, --account, --backend, --json, --log-level
- Supported backend values: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- Envelopes ordered by date descending; envelope search filters and sorts with shared query DSL
- Configuration file format is TOML with account table at root level

## Concepts
- CLI help documentation
- himalaya email client
- envelope list command
- TOML configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
