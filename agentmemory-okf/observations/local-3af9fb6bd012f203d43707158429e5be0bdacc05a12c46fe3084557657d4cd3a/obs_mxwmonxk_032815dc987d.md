---
type: CommandRun
title: Explored himalaya email CLI help output
description: Ran /opt/homebrew/bin/himalaya --help to list available commands and options
resource: agentmemory://observation/obs_mxwmonxk_032815dc987d
tags: ["email CLI", "himalaya", "IMAP", "JMAP", "SMTP", "TOML configuration", "commandrun"]
timestamp: 2026-12-21T02:00:47.144228+00:00
source: agentmemory
session_id: local-3af9fb6bd012f203d43707158429e5be0bdacc05a12c46fe3084557657d4cd3a
importance: 3
confidence: 1
---
# Summary

Ran himalaya --help to inspect the email CLI's capabilities. The output shows it supports multiple protocols (IMAP, JMAP, Gmail, Microsoft Graph, Maildir, SMTP) and manages accounts through a TOML configuration file with interactive wizard setup. No errors occurred; the command completed successfully.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya --help 2>&1 | head -40, exit code: 0, status: ok
- Himalaya is a CLI to manage emails with first-time account discovery from email address
- Subcommands include: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, help
- Configuration stored in TOML file, overridable via -c/--config or HIMALAYA_CONFIG environment variable
- Account selection supported via -a/--account option

## Concepts
- email CLI
- himalaya
- IMAP
- JMAP
- SMTP
- TOML configuration

_Importance: 3 · Confidence: 1_
