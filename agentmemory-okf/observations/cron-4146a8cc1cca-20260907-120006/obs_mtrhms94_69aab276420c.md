---
type: CommandRun
title: Explored himalaya email CLI help output
description: Ran `himalaya --help` to inspect available commands and options
resource: agentmemory://observation/obs_mtrhms94_69aab276420c
tags: ["CLI email management", "himalaya", "command-line interface", "电子邮件客户端", "commandrun"]
timestamp: 2026-09-07T17:01:41.122957+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_120006
importance: 3
confidence: 1
---
# Summary

Ran `himalaya --help` to understand the capabilities of the himalaya email management CLI. The help output revealed ten subcommands covering account configuration, folder/mailbox operations, envelope listing and searching, flag management, message handling, attachment downloads, templates, manual page generation, shell completion, and help. Key options include config file override via -c/--config or HIMALAYA_CONFIG env var, output format selection (-o plain|json), and debug/trace logging.

## Facts
- himalaya is a CLI to manage emails
- Commands include: account, folder (alias: mailbox), envelope, flag, message, attachment, template, manual, completion, help
- Options include: -c/--config (env: HIMALAYA_CONFIG), -o/--output (plain/json), --debug, --trace, -h/--help, -V/--version
- Output format supports plain (default) and json; debug uses RUST_LOG=debug, trace uses RUST_LOG=trace and RUST_BACKTRACE=1
- Command exit code was 0 with no error

## Concepts
- CLI email management
- himalaya
- command-line interface
- 电子邮件客户端

_Importance: 3 · Confidence: 1_
