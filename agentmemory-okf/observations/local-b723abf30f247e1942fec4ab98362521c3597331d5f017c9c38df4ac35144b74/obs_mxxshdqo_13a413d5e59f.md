---
type: CommandRun
title: Himalaya email CLI help output
description: Terminal command inspecting himalaya CLI commands and envelope search options
resource: agentmemory://observation/obs_mxxshdqo_13a413d5e59f
tags: ["email CLI", "himalaya", "IMAP/JMAP", "TOML configuration", "envelope search DSL", "commandrun"]
timestamp: 2026-12-21T21:30:51.216948+00:00
source: agentmemory
session_id: local-b723abf30f247e1942fec4ab98362521c3597331d5f017c9c38df4ac35144b74
importance: 2
confidence: 1
---
# Summary

The terminal command retrieved help output for the himalaya email CLI and its envelope/search subcommands. This documents the CLI's multi-backend email management capabilities including IMAP, JMAP, Gmail, Microsoft Graph, Maildir, M2dir, and SMTP, along with TOML-based account configuration. The information was gathered to understand available commands and the search DSL syntax for future email operations.

## Facts
- Tool: terminal command ran /opt/homebrew/bin/himalaya --help, envelope --help, and envelope search --help
- Himalaya is a CLI to manage emails with first-time account discovery from email address
- Main commands include: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, help
- Envelope subcommands: list (alias ls), search (alias sr), help
- Configuration uses a TOML file with account entries at root level; HIMALAYA_CONFIG env var overrides config path
- Envelope search supports a shared search query DSL targeting Date header for date clauses and case-insensitive substring matching for text clauses

## Concepts
- email CLI
- himalaya
- IMAP/JMAP
- TOML configuration
- envelope search DSL

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
