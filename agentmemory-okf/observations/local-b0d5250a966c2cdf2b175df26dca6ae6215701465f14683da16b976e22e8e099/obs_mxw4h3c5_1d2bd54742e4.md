---
type: CommandRun
title: Himalaya email CLI help inspected via terminal
description: Ran himalaya --help to list available email management commands
resource: agentmemory://observation/obs_mxw4h3c5_1d2bd54742e4
tags: ["email CLI", "himalaya", "IMAP", "JMAP", "Gmail API", "Microsoft Graph", "Maildir", "SMTP", "commandrun"]
timestamp: 2026-12-20T17:31:00.773270+00:00
source: agentmemory
session_id: local-b0d5250a966c2cdf2b175df26dca6ae6215701465f14683da16b976e22e8e099
importance: 3
confidence: 1
---
# Summary

The agent invoked the himalaya email CLI through the terminal to discover its command set. The help output shows support for multiple protocols (IMAP, JMAP, Gmail, Microsoft Graph, Maildir, SMTP) and interactive TOML-based account configuration, which is relevant for scripting email automation.

## Facts
- Executed: cd ~; /opt/homebrew/bin/himalaya --help 2>& | head -30
- Exit code 0, status ok, duration 425 ms, no error
- Himalaya is a CLI to manage emails; first-time setup via `himalaya` or `himalaya configure`
- Subcommands include: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, help
- Global option: -c, --config <PATH> for TOML configuration file

## Concepts
- email CLI
- himalaya
- IMAP
- JMAP
- Gmail API
- Microsoft Graph
- Maildir
- SMTP
- TOML configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
