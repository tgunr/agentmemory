---
type: CommandRun
title: Explored himalaya email CLI help output
description: Ran himalaya --help and envelope search --help to learn available commands and query DSL
resource: agentmemory://observation/obs_mxzypsb6_90b1712af392
tags: ["himalaya email CLI", "query DSL", "IMAP", "JMAP", "command-line help exploration", "commandrun"]
timestamp: 2026-12-23T10:00:53.394639+00:00
source: agentmemory
session_id: local-b41be683459808cc55cd0f695f3c11bd83ee35217d833439e0fbf98dd83c9592
importance: 2
confidence: 1
---
# Summary

The agent ran himalaya --help and himalaya envelope search --help to understand the email CLI's capabilities. The output revealed a comprehensive set of email management commands across IMAP, JMAP, Gmail, Microsoft Graph, Maildir, and SMTP backends, plus a query DSL for searching envelopes. This information matters for understanding how email operations can be scripted or automated via this tool.

## Facts
- himalaya is a CLI to manage emails, installed at /opt/homebrew/bin/himalaya
- Available commands include: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual
- envelope search supports a shared query DSL with conditions: date, after, from, to, subject, body, flag; combinable with and/or/not and parentheses; supports order by date/from/to/subject [asc|desc]
- envelope search options include -m/--mailbox, -p/--page (default 1), -s/--page-size
- Command completed successfully with exit code 0 in 438ms; no errors
- Task ID: cron:4146a8cc1cca:5ac5a74a37b749beb5371351662a8868

## Concepts
- himalaya email CLI
- query DSL
- IMAP
- JMAP
- command-line help exploration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
