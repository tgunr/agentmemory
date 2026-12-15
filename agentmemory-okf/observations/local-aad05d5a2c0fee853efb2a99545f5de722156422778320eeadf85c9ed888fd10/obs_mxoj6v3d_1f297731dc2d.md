---
type: CommandRun
title: Himalaya CLI help documentation
description: Exploring himalaya message read usage
resource: agentmemory://observation/obs_mxoj6v3d_1f297731dc2d
tags: ["CLI help", "MIME parts", "RFC 5322", "himalaya CLI", "commandrun"]
timestamp: 2026-12-15T10:00:48.361662+00:00
source: agentmemory
session_id: local-aad05d5a2c0fee853efb2a99545f5de722156422778320eeadf85c9ed888fd10
importance: 2
confidence: 1
---
# Summary

The user ran the help command for the `himalaya message read` tool to understand its syntax and available flags. This provides the necessary context for interacting with email messages via the CLI.

## Facts
- The `himalaya message read` command reads messages from an active account.
- It renders a header block (Date, From, To, Cc, Subject) and walks MIME parts.
- The `--raw` flag emits RFC 5322 bytes, and `--json` emits the parsed message as JSON.
- Message IDs displayed during reading can be used with `attachments download <ID>`.
- The `--seen` flag allows marking a message as seen during the read operation.

## Concepts
- CLI help
- MIME parts
- RFC 5322
- himalaya CLI

_Importance: 2 · Confidence: 1_
