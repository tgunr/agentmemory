---
type: CommandRun
title: himalaya envelope list fails with unexpected argument 'date'
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_my19uhwa_8bd08e258b0d
tags: ["himalaya CLI", "command-line argument validation", "terminal command execution", "commandrun"]
timestamp: 2026-12-24T08:00:15.130960+00:00
source: agentmemory
session_id: local-6d28e84bd29dc6163745b4d7600ae799f9b27eaee47ae21b1c7bcac7cc2e0b54
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list himalaya email envelopes for account default on date 2026-12-23, but failed because 'date' is not a valid argument for the `himalaya envelope list` subcommand. The usage error was returned in the tool output, though the wrapper reported status ok and is_error false.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-23
- Error output: "error: unexpected argument 'date' found"
- Tool: terminal, duration: 286ms, status: ok, is_error: false
- Exit code in output: 0

## Concepts
- himalaya CLI
- command-line argument validation
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
