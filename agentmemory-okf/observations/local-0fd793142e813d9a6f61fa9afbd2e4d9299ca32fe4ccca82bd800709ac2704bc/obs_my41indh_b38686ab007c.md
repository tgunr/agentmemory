---
type: CommandRun
title: himalaya message read fails with invalid --no-headers flag
description: Terminal command attempted to read emails across default and gmail accounts
resource: agentmemory://observation/obs_my41indh_b38686ab007c
tags: ["CLI command error", "himalaya email client", "command line argument validation", "commandrun"]
timestamp: 2026-12-26T06:30:23.957431+00:00
source: agentmemory
session_id: local-0fd793142e813d9a6f61fa9afbd2e4d9299ca32fe4ccca82bd800709ac2704bc
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read five email messages using himalaya with the --no-headers flag across two accounts (default and gmail). All invocations failed because himalaya message read does not accept --no-headers; the correct syntax is himalaya message read --account <NAME> <ID>. The tool execution itself reported success (exit_code 0) even though the underlying commands errored.

## Facts
- Tool: terminal, command invoked himalaya at /opt/homebrew/bin/himalaya
- Attempted to read messages 370274, 370275, 370276 from account 'default' and 115082, 115083 from account 'gmail'
- All 5 commands failed with error: unexpected argument '--no-headers' found
- Correct usage per error output: himalaya message read --account <NAME> <ID> (--no-headers is not supported)
- Command duration: 164ms, exit_code: 0, tool-level is_error: false

## Concepts
- CLI command error
- himalaya email client
- command line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
