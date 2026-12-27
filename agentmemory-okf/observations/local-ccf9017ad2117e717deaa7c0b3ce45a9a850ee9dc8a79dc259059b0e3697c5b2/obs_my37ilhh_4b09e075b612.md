---
type: CommandRun
title: Explored himalaya email CLI help output
description: Ran himalaya --help and himalaya envelope list --help to discover capabilities
resource: agentmemory://observation/obs_my37ilhh_4b09e075b612
tags: ["himalaya email CLI", "envelope list", "TOML configuration", "电子邮件命令行工具", "commandrun"]
timestamp: 2026-12-25T16:30:33.029766+00:00
source: agentmemory
session_id: local-ccf9017ad2117e717deaa7c0b3ce45a9a850ee9dc8a79dc259059b0e3697c5b2
importance: 3
confidence: 1
---
# Summary

Ran help commands for the himalaya email CLI to understand its subcommands and the envelope list subcommand options. The output confirms himalaya supports multiple email backends (IMAP, JMAP, Gmail, Microsoft Graph, Maildir, SMTP) and TOML-based configuration. This was an exploratory discovery step with no errors.

## Facts
- himalaya is a CLI to manage emails, installed at /opt/homebrew/bin/himalaya
- Main commands include: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, help
- himalaya envelope list lists envelopes for the active account ordered by date descending; default page size fallback is 25
- envelope list options: -m/--mailbox, -p/--page, -s/--page-size, -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- Configuration uses a TOML file, overridable with -c/--config or HIMALAYA_CONFIG env var
- Command completed successfully with exit code 0, no errors

## Concepts
- himalaya email CLI
- envelope list
- TOML configuration
- 电子邮件命令行工具

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
