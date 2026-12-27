---
type: CommandRun
title: Check himalaya email CLI help output
description: Ran himalaya --help to inspect available commands and options
resource: agentmemory://observation/obs_mxy9mp37_ad258e498ab7
tags: ["himalaya CLI", "email management", "terminal command", "commandrun"]
timestamp: 2026-12-22T05:30:52.675947+00:00
source: agentmemory
session_id: local-2db6ad0cb12e1a0a59941224a818391cc540163142e809abcb65ed270afce8be
importance: 2
confidence: 1
---
# Summary

Ran himalaya --help to discover the CLI's capabilities for email management. The tool is installed at /opt/homebrew/bin/himalaya and offers subcommands for IMAP, JMAP, Gmail, Microsoft Graph, Maildir, and SMTP, plus account configuration and completion generation. Execution completed successfully with exit code 0 in 404ms.

## Facts
- Executed command: cd ~; /opt/homebrew/bin/himalaya --help 2&1 | head -40
- Tool: terminal, exit code: 0, duration: 404ms, status: ok, no error
- himalaya is a CLI to manage emails with commands for mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, and help
- Supports config override via -c/--config and account selection via -a/--account, with HIMALAYA_CONFIG env var

## Concepts
- himalaya CLI
- email management
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
