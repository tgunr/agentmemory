---
type: CommandRun
title: Checked himalaya CLI help output
description: Routine discovery of available email CLI commands
resource: agentmemory://observation/obs_my0k78xr_7f8ed08818bf
tags: ["himalaya CLI", "email management", "commandrun"]
timestamp: 2026-12-23T20:02:20.031968+00:00
source: agentmemory
session_id: local-6d50f76be3b88373212cf80d20656d9aff9321b3296fde8251908d5fc32967fa
importance: 2
confidence: 1
---
# Summary

Ran himalaya --help to inspect available subcommands and options. Confirmed the CLI is installed and exposes mailbox, envelope, message, and account management commands plus protocol-specific APIs (IMAP, JMAP, Gmail, Microsoft Graph).

## Facts
- Binary located at /opt/homebrew/bin/himalaya
- Exit code 0, no errors
- Supported commands: mailbox/mbox, envelope, flag, message/msg, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure/wizard, account, completion, manual, json-schema, help
- Options include -c/--config (path override, env HIMALAYA_CONFIG) and -a/--account (account selection)

## Concepts
- himalaya CLI
- email management

_Importance: 2 · Confidence: 1_
