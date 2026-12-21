---
type: CommandRun
title: Himalaya message CLI help output
description: Ran himalaya message --help and filtered timestamped log lines
resource: agentmemory://observation/obs_mtrhn5zi_211d8aa788e4
tags: ["Himalaya CLI", "email message management", "command-line interface", "output format configuration", "commandrun"]
timestamp: 2026-09-07T17:01:58.920123+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_120006
importance: 2
confidence: 1
---
# Summary

The terminal command ran himalaya message --help, combined stderr with stdout, and removed lines beginning with a timestamp. The output documented the command structure, subcommands, and options for managing email messages.

## Facts
- The command exited with code 0 and returned the help text for the himalaya message subcommand.
- Available subcommands are read, export, thread, write, reply, forward, edit, mailto, save, send, copy, move, delete, and help.
- A message consists of headers and a body separated by two new lines.
- Global options include -c/--config PATH, -o/--output FORMAT, --debug, --trace, -h/--help, and -V/--version.
- Output format supports plain (default) or json; config can be overridden via HIMALAYA_CONFIG.

## Concepts
- Himalaya CLI
- email message management
- command-line interface
- output format configuration

_Importance: 2 · Confidence: 1_
