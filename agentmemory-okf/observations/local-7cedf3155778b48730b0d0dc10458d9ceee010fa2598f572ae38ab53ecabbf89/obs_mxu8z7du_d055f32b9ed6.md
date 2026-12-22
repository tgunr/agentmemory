---
type: CommandRun
title: Ran himalaya --help to inspect email CLI capabilities
description: Terminal command executed with exit code 0
resource: agentmemory://observation/obs_mxu8z7du_d055f32b9ed6
tags: ["email CLI", "himalaya", "IMAP/JMAP", "command-line tool", "commandrun"]
timestamp: 2026-12-19T10:01:31.938377+00:00
source: agentmemory
session_id: local-7cedf3155778b48730b0d0dc10458d9ceee010fa2598f572ae38ab53ecabbf89
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to display the help output for himalaya, an email management CLI. The command succeeded, revealing supported protocols (IMAP, JMAP, Gmail, Microsoft Graph, Maildir, M2dir, SMTP) and subcommands for managing mailboxes, envelopes, flags, messages, attachments, and accounts. This information establishes himalaya as a multi-protocol email client suitable for scriptable email operations.

## Facts
- Command: /opt/homebrew/bin/himalaya --help 2&>1 | head -40
- Exit code: 0, status: ok, duration: 603ms
- himalaya is a CLI to manage emails with interactive account discovery and configuration
- Supported commands: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, help
- Global options include -c/--config and -a/--account with HIMALAYA_CONFIG environment variable

## Concepts
- email CLI
- himalaya
- IMAP/JMAP
- command-line tool

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
