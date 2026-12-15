---
type: CommandRun
title: Check himalaya message read help
description: Exploring terminal command usage for message reading
resource: agentmemory://observation/obs_mxnqau3l_a76d1a09f417
tags: ["CLI help", "MIME parts", "RFC 5322", "himalaya mail client", "commandrun"]
timestamp: 2026-12-14T20:32:04.833697+00:00
source: agentmemory
session_id: local-341aff1d2d3fa9bb6d53d9f4786330597757e8e8d5cc3b741912040262c0a942
importance: 2
confidence: 1
---
# Summary

The user executed the help command for `himalaya message read` to understand its arguments, options, and how it handles MIME parts and attachments. This provides the necessary syntax for interacting with email messages via the CLI.

## Facts
- himalaya message read command is used to read messages from the active account.
- Command outputs a header block (Date, From, To, Cc, Subject) and summarizes MIME parts.
- The [ID] shown for parts is the same ID used for `attachments download <ID>`.
- Supports `--raw` for RFC 5322 bytes and `--json` for parsed message output.
- Supports `--seen` flag to mark messages as read.

## Concepts
- CLI help
- MIME parts
- RFC 5322
- himalaya mail client

## Files
- `himalaya`

_Importance: 2 · Confidence: 1_
