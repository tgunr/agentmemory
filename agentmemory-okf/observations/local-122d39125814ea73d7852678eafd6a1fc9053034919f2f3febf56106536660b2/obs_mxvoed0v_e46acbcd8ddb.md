---
type: CommandRun
title: Explored himalaya email CLI help output
description: Ran himalaya --help and himalaya envelope --help to inspect available commands
resource: agentmemory://observation/obs_mxvoed0v_e46acbcd8ddb
tags: ["CLI email client", "himalaya", "envelope subcommand", "commandrun"]
timestamp: 2026-12-20T10:00:59.501385+00:00
source: agentmemory
session_id: local-122d39125814ea73d7852678eafd6a1fc9053034919f2f3febf56106536660b2
importance: 4
confidence: 1
---
# Summary

The user inspected the himalaya email CLI help text to understand its command structure. The output shows himalaya supports multiple email backends (IMAP, JMAP, Gmail, Microsoft Graph, Maildir, SMTP) and the envelope subcommand for listing and searching message headers. This establishes the tool's capabilities for potential email automation tasks.

## Facts
- Himalaya is a CLI to manage emails, installed at /opt/homebrew/bin/himalaya
- Main commands include: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, help
- Envelope subcommand manages message headers subsets and supports list and search commands
- Configuration uses a TOML file, overridable with -c/--config or HIMALAYA_CONFIG env var; account overridable with -a/--account
- First-time setup: run himalaya with no command to discover account from email address, or use himalaya configure

## Concepts
- CLI email client
- himalaya
- envelope subcommand

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
