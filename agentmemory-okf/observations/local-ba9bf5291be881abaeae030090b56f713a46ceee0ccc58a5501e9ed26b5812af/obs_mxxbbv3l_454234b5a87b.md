---
type: CommandRun
title: Himalaya email CLI help displayed
description: Ran himalaya --help to inspect available commands
resource: agentmemory://observation/obs_mxxbbv3l_454234b5a87b
tags: ["Himalaya email CLI", "email management", "TOML configuration", "commandrun"]
timestamp: 2026-12-21T13:30:40.305459+00:00
source: agentmemory
session_id: local-ba9bf5291be881abaeae030090b56f713a46ceee0ccc58a5501e9ed26b5812af
importance: 3
confidence: 1
---
# Summary

The agent ran himalaya --help to discover the CLI's capabilities. The output shows himalaya is an email management CLI supporting multiple protocols (IMAP, JMAP, Gmail, Microsoft Graph, Maildir, M2dir, SMTP) and a TOML configuration file. This matters because it establishes himalaya as the email tool being investigated for the task.

## Facts
- Command executed: /opt/homebrew/bin/himalaya --help 2&>1 | head -30
- Tool: terminal, exit code 0, duration 250ms
- Tool call ID: call_df53dc6bcfc478b94b853985
- Task ID: cron:4146a8cc1cca:dd6ad87e06434ed7a086bd4fe5e5bce2
- Himalaya is a CLI to manage emails with commands for mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account
- Configuration file is TOML-based, interactive configure available via configure or wizard alias

## Concepts
- Himalaya email CLI
- email management
- TOML configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
