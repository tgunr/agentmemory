---
type: CommandRun
title: Inspect himalaya CLI help output
description: Verify himalaya email CLI availability and subcommands
resource: agentmemory://observation/obs_mtozm5ot_574e54e92866
tags: ["himalaya CLI", "CLI email management", "email management", "JSON output format", "HIMALAYA_CONFIG configuration", "commandrun"]
timestamp: 2026-09-05T23:01:46.441025+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_180050
importance: 2
confidence: 1
---
# Summary

The agent queried the help output of the himalaya email CLI to confirm it is installed and learn its command surface. Key takeaways are the account/folder/envelope/flag/message/attachment/template subcommands and the JSON output option, which is useful for scripted parsing.

## Facts
- himalaya is a CLI to manage emails; exit code 0.
- Subcommands: account, folder (alias: mailbox), envelope, flag, message, attachment, template, manual, completion, help.
- Global options: -c/--config <PATH> (env HIMALAYA_CONFIG; paths shell-expanded and canonicalized; multiple paths merged, first is primary; wizard offered if first path invalid), -o/--output <plain|json> (default plain), --debug (RUST_LOG=debug), --trace (RUST_LOG=trace and RUST_BACKTRACE=1), -h/--help, -V/--version.

## Concepts
- himalaya CLI
- CLI email management
- email management
- JSON output format
- HIMALAYA_CONFIG configuration

_Importance: 2 · Confidence: 1_
