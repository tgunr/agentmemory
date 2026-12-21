---
type: CommandRun
title: Himalaya envelope list fails with unexpected argument 'date'
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mxwjg9bv_97060b80213d
tags: ["CLI command syntax", "himalaya email client", "argument parsing error", "commandrun"]
timestamp: 2026-12-21T00:30:16.123073+00:00
source: agentmemory
session_id: local-2814a9d36deaa12237bb17b6c1cad46c90cc32fead3ac63a5a1d9b062aca1f14
importance: 3
confidence: 1
---
# Summary

A terminal command using the himalaya CLI to list gmail envelopes for 2026-12-20 failed because 'date' is not a recognized argument for the 'envelope list' subcommand. The command exited with code 0 despite printing a usage error, indicating the argument parsing rejected the positional date argument before execution.

## Facts
- Tool name: terminal
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-20 2>&1 | head -50
- Error message: error: unexpected argument 'date' found
- Exit code: 0
- Status: ok, duration: 189ms
- Target account: gmail
- Target date: 2026-12-20
- Task ID: cron:4146a8cc1cca:af54b76aff3a49b6aaeff88ee9026a71

## Concepts
- CLI command syntax
- himalaya email client
- argument parsing error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
