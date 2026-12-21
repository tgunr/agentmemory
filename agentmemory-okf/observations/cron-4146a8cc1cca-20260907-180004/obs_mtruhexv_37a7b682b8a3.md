---
type: CommandRun
title: himalaya CLI help output — top-level commands and options
description: Ran `himalaya --help` to inspect available email management subcommands and global flags
resource: agentmemory://observation/obs_mtruhexv_37a7b682b8a3
tags: ["himalaya CLI", "email management CLI", "CLI configuration merging", "subcommand help", "JSON output format", "RUST_LOG debugging", "commandrun"]
timestamp: 2026-09-07T23:01:25.600034+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 2
confidence: 1
---
# Summary

User inspected the himalaya email CLI's top-level help to learn its subcommand surface and global options. Key takeaways are the subcommand set (account, folder, envelope, flag, message, attachment, template, manual, completion) and configuration mechanics: HIMALAYA_CONFIG env var, multi-file config merging, and plain/json output formats.

## Facts
- himalaya is a Rust CLI for managing emails with subcommands: account, folder (alias: mailbox), envelope, flag, message, attachment, template, manual, completion, help
- account: configure, list and diagnose accounts; folder: create/list/purge folders (mailboxes); envelope: list, search and sort envelopes
- flag: add/change/remove envelope flags; message: read, write, send, copy, move and delete messages; attachment: download message attachments; template: generate, save, send templates
- -c/--config <PATH> overrides default config path; paths are shell-expanded then canonicalized; if first path invalid, a wizard proposes creating the config file; additional paths are merged with the first (separates public config from private ones); env var HIMALAYA_CONFIG
- -o/--output <FORMAT> supports plain (default) and json; -h/--help and -V/--version
- --debug enables logs with spantrace (equivalent to RUST_LOG=debug); --trace enables verbose logs with backtrace (RUST_LOG=trace and RUST_BACKTRACE=1)
- Exit code 0, no error

## Concepts
- himalaya CLI
- email management CLI
- CLI configuration merging
- subcommand help
- JSON output format
- RUST_LOG debugging

_Importance: 2 · Confidence: 1_
