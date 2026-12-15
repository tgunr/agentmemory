---
type: FileRead
title: Read triage help file
description: Inspecting command documentation for himalaya
resource: agentmemory://observation/obs_mxoaxh81_0276f2c2750a
tags: ["CLI documentation", "mail protocol backends", "envelope management", "himalaya CLI", "fileread"]
timestamp: 2026-12-15T06:09:33.553244+00:00
source: agentmemory
session_id: local-5615c9313c94093657fed4f8219abe2fe6bd3af1ca3de2f1c4b560f69810e22c
importance: 2
confidence: 1
---
# Summary

The agent read a triage help file to understand the usage and available options for the 'himalaya envelope list' CLI command. This information provides context on how to interact with mail envelopes and backends through the tool.

## Facts
- The file /tmp/triage-help.txt contains documentation for the `himalaya envelope list` command.
- Command options include --mailbox, --page, --page-size, --recipient, --has-attachment, --config, --account, and --backend.
- Supported backends: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp.
- The --backend option is consumed by shared commands like mailboxes, envelopes, flags, and messages.

## Concepts
- CLI documentation
- mail protocol backends
- envelope management
- himalaya CLI

## Files
- `/tmp/triage-help.txt`

_Importance: 2 · Confidence: 1_
