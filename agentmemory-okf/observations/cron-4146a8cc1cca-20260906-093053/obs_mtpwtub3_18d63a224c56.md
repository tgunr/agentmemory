---
type: CommandRun
title: himalaya email CLI located and help displayed
description: Verified himalaya installation at /opt/homebrew/bin/himalaya
resource: agentmemory://observation/obs_mtpwtub3_18d63a224c56
tags: ["himalaya", "email CLI", "IMAP client", "Rust CLI", "commandrun"]
timestamp: 2026-09-06T14:31:32.263224+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_093053
importance: 3
confidence: 1
---
# Summary

The terminal command confirmed himalaya is installed at /opt/homebrew/bin/himalaya and printed its help output. It is a Rust-based email CLI with subcommands for accounts, folders, envelopes, flags, messages, attachments, templates, manual pages, and shell completion, supporting plain and JSON output plus configurable config and debug/trace logging.

## Facts
- himalaya binary is at /opt/homebrew/bin/himalaya
- It is a CLI to manage emails
- Subcommands: account, folder, envelope, flag, message, attachment, template, manual, completion, help
- Output formats supported: plain (default) and json via -o/--output
- Config path overridable with -c/--config or HIMALAYA_CONFIG env var
- Debug logging via --debug (RUST_LOG=debug); trace via --trace (RUST_LOG=trace, RUST_BACKTRACE=1)
- Exit code was 0

## Concepts
- himalaya
- email CLI
- IMAP client
- Rust CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
