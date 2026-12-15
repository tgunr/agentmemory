---
type: discovery
title: Explore Himalaya CLI help
description: Investigating himalaya email management tool capabilities
resource: agentmemory://observation/obs_mx7fvyk5_1c92ec45e685
tags: ["CLI", "email management", "IMAP", "JMAP", "TOML configuration", "discovery"]
timestamp: 2026-12-03T10:56:15.797281+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 2
confidence: 1
---
# Summary

The user executed help commands for both the main himalaya CLI and the account subcommand. This provided an overview of the available email management commands and how accounts are configured using TOML.

## Facts
- himalaya is a CLI tool for managing emails.
- Supports various protocols/APIs: IMAP, JMAP, Gmail, Microsoft Graph, Maildir, M2dir, SMTP.
- Account management is handled via the `account` subcommand and uses a TOML configuration file.
- The `account` subcommand includes `list` (alias: ls) and `check` commands.
- Configuration can be overridden via `--config` or the `HIMALAYA_CONFIG` environment variable.

## Concepts
- CLI
- email management
- IMAP
- JMAP
- TOML configuration

## Files
- `himalaya`

_Importance: 2 · Confidence: 1_
