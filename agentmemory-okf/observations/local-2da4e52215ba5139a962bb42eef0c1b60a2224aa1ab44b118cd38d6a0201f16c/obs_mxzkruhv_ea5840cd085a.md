---
type: CommandRun
title: himalaya envelope list failed with unexpected argument 'Junk'
description: Terminal command run via tool_call
resource: agentmemory://observation/obs_mxzkruhv_ea5840cd085a
tags: ["CLI argument parsing", "himalaya email client", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T03:30:34.915048+00:00
source: agentmemory
session_id: local-2da4e52215ba5139a962bb42eef0c1b60a2224aa1ab44b118cd38d6a0201f16c
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list envelopes in the "Junk" mailbox using the himalaya CLI, but the CLI rejected 'Junk' as an unexpected positional argument. The command completed with exit code 0 and status ok, but printed a usage error instead of the intended output, indicating the envelope list subcommand does not accept a bare mailbox name in this position.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default Junk --page-size 10 2>&1 | head -30
- Error: error: unexpected argument 'Junk' found
- Exit code: 0, status: ok, is_error: false
- Tool name: terminal, tool_call_id: call_40ccf48139ec3a1ede11a269
- Task ID: cron:4146a8cc1cca:41e1741f5aa54a09833835770ddfee6a

## Concepts
- CLI argument parsing
- himalaya email client
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
