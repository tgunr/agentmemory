---
type: CommandRun
title: Checked himalaya CLI help and message read usage
description: Verified installed email CLI capabilities and message read options
resource: agentmemory://observation/obs_mxzhk8ho_beca229984c1
tags: ["email CLI", "himalaya", "MIME message reading", "commandrun"]
timestamp: 2026-12-23T02:00:40.956536+00:00
source: agentmemory
session_id: local-91b725d1e7de1092d9941cde3dea7db9f3d107319fefa5a0c379ea4d0de537ae
importance: 3
confidence: 1
---
# Summary

The command inspected himalaya's help output and the message read subcommand help. It confirmed the CLI is available and documented how to read a message by ID, including raw and JSON output modes.

## Facts
- Binary path is /opt/homebrew/bin/himalaya
- Top-level commands include mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, and help
- `himalaya message read [OPTIONS] <ID>` reads a message by identifier
- Message read renders Date, From, To, Cc, Subject, MIME part summaries, and decoded plain-text contents
- Supports `--raw` for RFC 5322 bytes and `--json` for full parsed message JSON

## Concepts
- email CLI
- himalaya
- MIME message reading

_Importance: 3 · Confidence: 1_
