---
type: CommandRun
title: Explore himalaya CLI help
description: Attempting to discover available subcommands for the himalaya email manager
resource: agentmemory://observation/obs_mx7h46x2_95ad8b5c8cd1
tags: ["CLI tool", "email management", "IMAP", "JMAP", "Gmail API", "TOML configuration", "commandrun"]
timestamp: 2026-12-03T11:30:39.494210+00:00
source: agentmemory
session_id: local-ca0adc6b774734b52aeb6cb72c85ba3fdace5e4f82b98e223025d9bc7a796252
importance: 2
confidence: 1
---
# Summary

The user attempted to inspect the help documentation for the `himalaya` CLI tool to understand its command structure. While the primary help command worked, the attempt to use `himalaya mail` failed as `mail` is not a registered subcommand, though related subcommands like `mailbox` and `maildir` were suggested.

## Facts
- himalaya is a CLI tool for managing emails via various protocols (IMAP, JMAP, Gmail, etc.)
- The command `himalaya mail --help` failed because `mail` is not a valid subcommand
- Key subcommands include: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, account, and configure
- Supports JSON output via the `--json` flag
- Configuration can be managed via a TOML file or overridden with `--config`

## Concepts
- CLI tool
- email management
- IMAP
- JMAP
- Gmail API
- TOML configuration

_Importance: 2 · Confidence: 1_
