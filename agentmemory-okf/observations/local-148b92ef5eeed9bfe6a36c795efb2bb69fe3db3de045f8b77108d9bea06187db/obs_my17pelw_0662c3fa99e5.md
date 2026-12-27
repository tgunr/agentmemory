---
type: CommandRun
title: Ran himalaya --help to inspect email CLI capabilities
description: Terminal command executed with exit code 0 in 267ms
resource: agentmemory://observation/obs_my17pelw_0662c3fa99e5
tags: ["email CLI", "himalaya", "IMAP", "JMAP", "Gmail API", "Microsoft Graph", "SMTP", "TOML configuration", "commandrun"]
timestamp: 2026-12-24T07:00:18.356405+00:00
source: agentmemory
session_id: local-148b92ef5eeed9bfe6a36c795efb2bb69fe3db3de045f8b77108d9bea06187db
importance: 4
confidence: 1
---
# Summary

The agent ran himalaya --help to discover the email management CLI's features. The output shows himalaya supports multiple protocols (IMAP, JMAP, Gmail, Microsoft Graph, Maildir, SMTP) and can be configured interactively or via TOML config files with multiple config path merging.

## Facts
- Command: /opt/homebrew/bin/himalaya --help 2>&1 | head -40
- Tool: terminal, exit_code: 0, duration_ms: 267, is_error: false
- himalaya is a CLI to manage emails with interactive account discovery from email address
- Supported commands: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, help
- Options include -c/--config (HIMALAYA_CONFIG env) and -a/--account for TOML configuration

## Concepts
- email CLI
- himalaya
- IMAP
- JMAP
- Gmail API
- Microsoft Graph
- SMTP
- TOML configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
