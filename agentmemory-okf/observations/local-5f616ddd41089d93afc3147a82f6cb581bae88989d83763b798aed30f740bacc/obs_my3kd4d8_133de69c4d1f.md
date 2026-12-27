---
type: CommandRun
title: Himalaya envelope list failed with unexpected argument
description: Terminal command execution for Gmail envelope listing
resource: agentmemory://observation/obs_my3kd4d8_133de69c4d1f
tags: ["CLI command syntax", "himalaya email client", "terminal command execution", "commandrun"]
timestamp: 2026-12-25T22:30:12.572476+00:00
source: agentmemory
session_id: local-5f616ddd41089d93afc3147a82f6cb581bae88989d83763b798aed30f740bacc
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using the himalaya CLI for a Gmail account on 2026-12-25, but the date value was passed as a positional argument and rejected by the CLI. The usage output confirms that `himalaya envelope list` does not accept a positional date argument, indicating a syntax error in the command invocation.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-25 2&>1 | tail -50
- Error: unexpected argument 'date' found
- Exit code: 0
- Duration: 212ms
- Tool call ID: call_8914981bd6aeb23051618001
- Task ID: cron:4146a8cc1cca:570ca393b6034214a6ae5f7fe619693e

## Concepts
- CLI command syntax
- himalaya email client
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
