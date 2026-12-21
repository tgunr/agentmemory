---
type: CommandRun
title: himalaya message --help lists email message subcommands
description: CLI help output for the `message` subcommand of the himalaya email client
resource: agentmemory://observation/obs_mtq5ekww_4b1bafd9e24f
tags: ["himalaya CLI", "email management", "CLI help", "command-line subcommands", "output format json/plain", "configuration file merging", "commandrun"]
timestamp: 2026-09-06T18:31:36.797538+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_133020
importance: 3
confidence: 1
---
# Summary

The agent queried the help for the himalaya `message` subcommand to learn available email operations and output format options. This documents the full set of message management commands (read, write, reply, forward, send, copy, move, delete, etc.) and config/output flags for later CLI usage.

## Facts
- Usage: `himalaya message [OPTIONS] <COMMAND>`
- Subcommands: read, export, thread, write, reply, forward, edit, mailto, save, send, copy, move, delete, help
- `read` displays human-friendly message for given envelope id(s); `export` outputs the raw message; `thread` reads the message's thread
- `write` composes new message; `reply`, `forward`, `edit` operate on given envelope id; `mailto` parses/edits from mailto URL string
- `save` saves raw message to a folder; `send` sends raw message; `copy`/`move` move message(s) to target folder; `delete` marks as deleted
- Global options: `-c, --config <PATH>` (env HIMALAYA_CONFIG, paths shell-expanded/canonicalized, multiple paths merged), `-o, --output <FORMAT>` with values plain (default) or json
- `--debug` enables logs with spantrace (equivalent to RUST_LOG=debug); `--trace` enables verbose logs with backtrace (RUST_LOG=trace and RUST_BACKTRACE=1)
- `-h/--help` prints help summary, `-V/--version` prints version
- Exit code 0, no error

## Concepts
- himalaya CLI
- email management
- CLI help
- command-line subcommands
- output format json/plain
- configuration file merging

_Importance: 3 · Confidence: 1_
