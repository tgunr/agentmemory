---
type: CommandRun
title: himalaya message read --help displayed
description: Terminal command executed to view email reader command help
resource: agentmemory://observation/obs_mxy49gts_b166635ae1c6
tags: ["himalaya email client", "MIME message parsing", "RFC 5322", "command-line help", "commandrun"]
timestamp: 2026-12-22T03:00:37.360183+00:00
source: agentmemory
session_id: local-e911e505570835a5788f0e2505c08176e244c8d75080271f48a9fd51287bbd47
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to display the help text for himalaya message read, an email client command. The output documents how the command reads messages from the active account, renders headers and MIME parts, and supports raw RFC 5322 output or JSON parsing. The command completed successfully with exit code 0.

## Facts
- Command: cd ~; /opt/homebrew/bin/himalaya message read --help 2&1 | head -40
- Exit code: 0, status: ok, duration: 210ms
- himalaya message read renders a minimal header block then walks MIME parts printing one-line summary per part
- Supports --raw to dump RFC 5322 bytes and --json to emit full parsed message as JSON
- Options include --mailbox, --seen, --config
- Part ID shown corresponds to attachments list ID for attachments download <ID>

## Concepts
- himalaya email client
- MIME message parsing
- RFC 5322
- command-line help

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
