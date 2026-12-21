---
type: CommandRun
title: himalaya message --help
description: Displayed help for the himalaya message subcommand
resource: agentmemory://observation/obs_mtoxhsgu_8b0d9291c85b
tags: ["CLI help output", "himalaya email CLI message subcommands", "email message management", "commandrun"]
timestamp: 2026-09-05T22:02:23.443509+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_170041
importance: 2
confidence: 1
---
# Summary

Ran `himalaya message --help` to inspect the message management interface of the himalaya email CLI. The help output lists all message subcommands for reading, composing, sending, and manipulating email messages, plus global options for config, output format, and debug logging. No files were modified.

## Facts
- Command: himalaya message --help, exit code 0
- himalaya message manages email messages composed of headers and a body separated by two newlines
- Subcommands: read, export, thread, write, reply, forward, edit, mailto, save, send, copy, move, delete, help
- Options: --config (-c), --output (-o plain|json, default plain), --debug, --trace, --help (-h), --version (-V)
- Env vars referenced: HIMALAYA_CONFIG, RUST_LOG=debug/trace, RUST_BACKTRACE=1

## Concepts
- CLI help output
- himalaya email CLI message subcommands
- email message management

_Importance: 2 · Confidence: 1_
