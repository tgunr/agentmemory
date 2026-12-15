---
type: CommandRun
title: Check himalaya message read help
description: Investigating CLI usage for reading email messages
resource: agentmemory://observation/obs_mxnrdokq_94cc2a7a732b
tags: ["CLI help documentation", "RFC 5322", "MIME parsing", "himalaya CLI", "commandrun"]
timestamp: 2026-12-14T21:02:17.258786+00:00
source: agentmemory
session_id: local-04bd2001e7ee5e33fd8e61eeaf3c8fce292b642455825e6a51161f8bf1439fb8
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the himalaya CLI to understand how to read specific messages and handle attachments. This provides the necessary syntax for subsequent email retrieval tasks.

## Facts
- The `himalaya message read` command requires a message ID.
- The `--raw` flag outputs RFC 5322 bytes; `--json` outputs the parsed message as JSON.
- The `--seen` flag marks the message as read.
- The `--mailbox` option allows specifying a mailbox alias or native ID.
- The ID shown in the message summary is the same ID used for `attachments download <ID>`.

## Concepts
- CLI help documentation
- RFC 5322
- MIME parsing
- himalaya CLI

_Importance: 2 · Confidence: 1_
