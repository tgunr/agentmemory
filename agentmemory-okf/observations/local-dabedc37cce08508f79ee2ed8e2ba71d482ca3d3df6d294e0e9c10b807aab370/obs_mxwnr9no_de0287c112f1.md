---
type: CommandRun
title: Himalaya CLI help output inspected
description: Ran himalaya --help to discover email management capabilities
resource: agentmemory://observation/obs_mxwnr9no_de0287c112f1
tags: ["CLI email client", "IMAP", "JMAP", "TOML configuration", "commandrun"]
timestamp: 2026-12-21T02:30:48.228177+00:00
source: agentmemory
session_id: local-dabedc37cce08508f79ee2ed8e2ba71d482ca3d3df6d294e0e9c10b807aab370
importance: 3
confidence: 1
---
# Summary

Ran himalaya --help to inspect the CLI's available commands and options. The output confirms himalaya is an email management CLI supporting multiple protocols (IMAP, JMAP, Gmail, Microsoft Graph, Maildir, SMTP) plus account configuration and message/mailbox management. This establishes himalaya as a potential tool for email handling in the project.

## Facts
- Command executed: /opt/homebrew/bin/himalaya --help 2&>1 | head -40
- Exit code: 0, status: ok, no error
- Himalaya is a CLI to manage emails with subcommands: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account
- Configuration options include -c/--config and -a/--account, with HIMALAYA_CONFIG env var
- Task ID: cron:4146a8cc1cca:fd2ecefc69df499381ac0ac32541e95d

## Concepts
- CLI email client
- IMAP
- JMAP
- TOML configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
