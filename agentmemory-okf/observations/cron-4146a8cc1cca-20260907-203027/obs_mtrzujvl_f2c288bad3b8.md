---
type: CommandRun
title: himalaya message read failed: --id flag not supported
description: CLI requires positional ID, not --id option
resource: agentmemory://observation/obs_mtrzujvl_f2c288bad3b8
tags: ["himalaya CLI", "email client command line", "CLI argument parsing", "positional arguments", "命令行参数", "commandrun"]
timestamp: 2026-09-08T01:31:36.602946+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_203027
importance: 2
confidence: 1
---
# Summary

Attempted to read email message ID 112099 using a nonexistent --id flag in himalaya. The command failed immediately, revealing that message IDs are positional arguments, not options. The correct invocation is himalaya message read --account default 112099.

## Facts
- Ran: himalaya message read --account default --id 112099 2>&1
- Error: unexpected argument '--id' found
- Correct usage: himalaya message read <--account <NAME>> <ID>...
- IDs must be passed positionally after the account flag
- Tip from CLI: to pass '--id' as a value, use '-- --id'

## Concepts
- himalaya CLI
- email client command line
- CLI argument parsing
- positional arguments
- 命令行参数

_Importance: 2 · Confidence: 1_
