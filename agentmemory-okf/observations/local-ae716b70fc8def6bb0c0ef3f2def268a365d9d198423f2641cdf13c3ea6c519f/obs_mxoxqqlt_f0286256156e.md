---
type: CommandRun
title: Explore himalaya CLI help
description: Investigating email management capabilities via himalaya tool
resource: agentmemory://observation/obs_mxoxqqlt_f0286256156e
tags: ["CLI email management", "IMAP", "JMAP", "Gmail API", "Microsoft Graph", "Maildir", "commandrun"]
timestamp: 2026-12-15T16:48:10.289956+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 3
confidence: 1
---
# Summary

The user executed `himalaya --help` and `himalaya mailbox --help` to understand the command structure and available functionalities. This discovery step identifies the tool's scope for email management and configuration workflows.

## Facts
- himalaya is a CLI for managing emails via various APIs (IMAP, JMAP, Gmail, MS Graph, Maildir, etc.)
- Main subcommands include mailbox, envelope, flag, message, attachment, account, and configure
- Configuration can be managed via a TOML file or the `configure` command
- The `mailbox` subcommand supports `list` to view mailboxes for the active account
- Environment variable `HIMALAYA_CONFIG` can be used to override default config path

## Concepts
- CLI email management
- IMAP
- JMAP
- Gmail API
- Microsoft Graph
- Maildir

_Importance: 3 · Confidence: 1_
