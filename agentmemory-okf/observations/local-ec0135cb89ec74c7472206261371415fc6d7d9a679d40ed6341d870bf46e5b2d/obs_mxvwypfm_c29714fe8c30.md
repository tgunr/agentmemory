---
type: CommandRun
title: himalaya message CLI help output inspected
description: Ran terminal command to view himalaya message read and message subcommand help
resource: agentmemory://observation/obs_mxvwypfm_c29714fe8c30
tags: ["himalaya CLI", "email message management", "IMAP JMAP backend", "CLI help documentation", "commandrun"]
timestamp: 2026-12-20T14:00:45.631702+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 3
confidence: 1
---
# Summary

Inspected the himalaya CLI help for message management to understand available subcommands and flags. The read subcommand has a --seen option to mark messages as read, and the message command provides add/compose/copy/delete/forward/move/read/reply/send operations with shared options for config, account, backend, and JSON output.

## Facts
- Command executed: himalaya message read --help | grep -E 'peek|seen|Usage'; himalaya message --help
- himalaya message read supports --seen flag to mark message as seen while reading
- himalaya message subcommands: add, compose, copy, delete, forward, move, read, reply, send, help
- Top-level options include --config, --account, --backend, --json, --log-level, --log-file, --help, --version
- Supported backend values: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp
- Messages composed of headers and MIME body parts; richer composition delegates to mml tool via shell pipelines

## Concepts
- himalaya CLI
- email message management
- IMAP JMAP backend
- CLI help documentation

_Importance: 3 · Confidence: 1_
