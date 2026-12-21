---
type: CommandRun
title: Himalaya CLI help output
description: Explored command structure of the himalaya email CLI
resource: agentmemory://observation/obs_mts57da5_c0b9b770262b
tags: ["himalaya email CLI", "CLI help/usage inspection", "email folder management", "email envelope and flag management", "JSON output format", "configuration file override", "commandrun"]
timestamp: 2026-09-08T04:01:32.662115+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_230052
importance: 3
confidence: 1
---
# Summary

Ran himalaya --help to discover the email CLI's commands and options. The tool offers account, folder, envelope, flag, message, attachment, and template management, plus config path override, JSON/plain output modes, and debug/trace logging.

## Facts
- himalaya is a CLI to manage emails
- Subcommands: account, folder (alias: mailbox), envelope, flag, message, attachment, template, manual, completion, help
- Options: -c/--config <PATH> (env HIMALAYA_CONFIG, supports multiple merged paths), -o/--output <FORMAT> (plain default, json), --debug, --trace, -h/--help, -V/--version
- Output format controls terminal display: json gives JSON-compatible object, plain gives text or table
- --debug sets RUST_LOG=debug; --trace sets RUST_LOG=trace and RUST_BACKTRACE=1
- Config wizard proposes creating configuration file if first path does not exist

## Concepts
- himalaya email CLI
- CLI help/usage inspection
- email folder management
- email envelope and flag management
- JSON output format
- configuration file override

_Importance: 3 · Confidence: 1_
