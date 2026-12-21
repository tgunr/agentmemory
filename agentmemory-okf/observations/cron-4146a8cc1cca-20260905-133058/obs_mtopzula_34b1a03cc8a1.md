---
type: CommandRun
title: Displayed himalaya email CLI top-level help
description: Enumerated available commands and global options for the himalaya CLI
resource: agentmemory://observation/obs_mtopzula_34b1a03cc8a1
tags: ["himalaya CLI", "email management CLI", "CLI help output", "JSON output format", "configuration file override", "commandrun"]
timestamp: 2026-09-05T18:32:29.079150+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_133058
importance: 2
confidence: 1
---
# Summary

The agent inspected the top-level help of the himalaya email CLI to learn its command surface and global flags. This establishes that mail operations are available via account, folder, envelope, flag, message, attachment, and template subcommands, with JSON or plain output and configurable config paths.

## Facts
- himalaya is a CLI to manage emails with commands: account, folder (alias: mailbox), envelope, flag, message, attachment, template, manual, completion, help
- Global options: -c/--config <PATH> (overrides default config, env HIMALAYA_CONFIG, supports merging multiple config paths), -o/--output <FORMAT> with possible values plain (default) and json
- --debug enables logs with spantrace (same as RUST_LOG=debug); --trace enables verbose logs with backtrace (RUST_LOG=trace and RUST_BACKTRACE=1)
- -h/--help prints help, -V/--version prints version
- Config wizard is offered if the first config path does not point to a valid file

## Concepts
- himalaya CLI
- email management CLI
- CLI help output
- JSON output format
- configuration file override

## Files
- `HIMALAYA_CONFIG`

_Importance: 2 · Confidence: 1_
