---
type: CommandRun
title: Help command for himalaya message read
description: Exploring the himalaya CLI documentation
resource: agentmemory://observation/obs_mxnmsdd1_34ec62615502
tags: ["CLI help", "MIME parts", "RFC 5322", "himalaya CLI", "commandrun"]
timestamp: 2026-12-14T18:53:44.485989+00:00
source: agentmemory
session_id: local-801d4e1bce935ff7a939b7ce77f53f78964d5a57045128e36eee812b444a64c4
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the `himalaya message read` tool to understand its usage, flags, and output formats. This provides information on how to parse and retrieve email content via the CLI.

## Facts
- Command: `himalaya message read --help`
- The tool reads messages from the active account, rendering headers and walking MIME parts.
- Supports `--raw` for RFC 5322 bytes and `--json` for full parsed message output.
- Supports `--seen` flag to mark messages as read.
- Allows specifying mailbox, config path, account, and backend (imap, jmap, gmail, etc.).

## Concepts
- CLI help
- MIME parts
- RFC 5322
- himalaya CLI

## Files
- `himalaya`

_Importance: 2 · Confidence: 1_
