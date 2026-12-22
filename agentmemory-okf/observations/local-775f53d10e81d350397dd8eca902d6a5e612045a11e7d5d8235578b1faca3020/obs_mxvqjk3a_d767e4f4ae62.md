---
type: CommandRun
title: himalaya --help reveals multi-protocol email CLI
description: Ran /opt/homebrew/bin/himalaya --help to inspect available commands and options
resource: agentmemory://observation/obs_mxvqjk3a_d767e4f4ae62
tags: ["himalaya", "email CLI", "IMAP", "JMAP", "TOML configuration", "commandrun"]
timestamp: 2026-12-20T11:01:01.173646+00:00
source: agentmemory
session_id: local-775f53d10e81d350397dd8eca902d6a5e612045a11e7d5d8235578b1faca3020
importance: 3
confidence: 1
---
# Summary

The user invoked himalaya --help to discover the tool's interface. The output shows himalaya is a multi-protocol email CLI with subcommands for managing mailboxes, messages, flags, attachments, and accounts, backed by TOML configuration. This matters because it establishes the email tooling available for any subsequent automation or integration work.

## Facts
- himalaya is a CLI to manage emails, installed at /opt/homebrew/bin/himalaya
- Supported protocols/APIs: IMAP, JMAP, Gmail, Microsoft Graph, Maildir, M2dir, SMTP
- Top-level commands: mailbox, envelope, flag, message, attachment, configure, account, completion, manual, json-schema, help
- Configuration file path overridable via -c/--config or HIMALAYA_CONFIG env var; account via -a/--account
- First-time use offers to generate an account discovered from the email address

## Concepts
- himalaya
- email CLI
- IMAP
- JMAP
- TOML configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
