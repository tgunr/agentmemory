---
type: CommandRun
title: Inspected himalaya CLI help output
description: Executed himalaya --help to enumerate available email management commands
resource: agentmemory://observation/obs_my3jb50g_6b54fdaa3448
tags: ["email CLI", "himalaya", "IMAP", "JMAP", "TOML configuration", "commandrun"]
timestamp: 2026-12-25T22:00:40.480014+00:00
source: agentmemory
session_id: local-231caf26d57259cc567a5389afddb309356298a42ef6148c8b11962e6682ba46
importance: 3
confidence: 1
---
# Summary

Ran himalaya --help to inspect the email management CLI's capabilities. The output shows support for IMAP, JMAP, Gmail, Microsoft Graph, Maildir, M2dir, and SMTP protocols, plus interactive account configuration and TOML-based multi-account management. The command completed successfully without errors.

## Facts
- himalaya is a CLI to manage emails
- Supported commands: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, help
- Options include --config (-c) with env var HIMALAYA_CONFIG and --account (-a)
- Config supports merging multiple TOML paths delimited by colon
- First-time use: run himalaya with no command to discover and configure an account from email address
- Executed: /opt/homebrew/bin/himalaya --help 2>&1 | head -40
- Exit code: 0, duration: 225ms, no errors

## Concepts
- email CLI
- himalaya
- IMAP
- JMAP
- TOML configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
