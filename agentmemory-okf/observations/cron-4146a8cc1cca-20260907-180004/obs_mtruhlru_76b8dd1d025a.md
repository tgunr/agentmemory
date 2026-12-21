---
type: CommandRun
title: himalaya message --help output
description: Exploring himalaya email CLI message subcommand
resource: agentmemory://observation/obs_mtruhlru_76b8dd1d025a
tags: ["CLI help", "email client", "himalaya", "commandrun"]
timestamp: 2026-09-07T23:01:34.451740+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 2
confidence: 1
---
# Summary

The agent ran `himalaya message --help` to inspect the message management subcommand of the himalaya email CLI. The help output lists 14 subcommands for reading, writing, sending, copying, moving, and deleting email messages, plus global options for config, output format, debugging, tracing, and version. The command succeeded with exit code 0.

## Facts
- Command: himalaya message --help 2>&1 | sed -n '1,260p'
- Exit code: 0
- Subcommands: read, export, thread, write, reply, forward, edit, mailto, save, send, copy, move, delete, help
- Options: -c/--config, -o/--output (plain/json), --debug, --trace, -h/--help, -V/--version
- HIMALAYA_CONFIG environment variable supported for config path override

## Concepts
- CLI help
- email client
- himalaya

_Importance: 2 · Confidence: 1_
