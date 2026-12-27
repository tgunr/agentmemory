---
type: CommandRun
title: himalaya CLI help output
description: Ran himalaya --help to inspect available commands and options
resource: agentmemory://observation/obs_mxzufqfw_4966d5076f0a
tags: ["CLI", "email management", "himalaya", "commandrun"]
timestamp: 2026-12-23T08:01:05.948952+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 3
confidence: 1
---
# Summary

The himalaya email CLI was invoked with --help and returned its full command listing successfully. It exposes mailbox/envelope/message/attachment management plus protocol-specific APIs and account configuration. No errors occurred.

## Facts
- Command: /opt/homebrew/bin/himalaya --help (exit code 0, status ok)
- CLI manages emails via IMAP/JMAP/Gmail/MSGraph/Maildir/SMTP backends
- Available commands: mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, help
- Config path overridable via -c/--config or HIMALAYA_CONFIG env var; account selectable via -a/--account

## Concepts
- CLI
- email management
- himalaya

_Importance: 3 · Confidence: 1_
