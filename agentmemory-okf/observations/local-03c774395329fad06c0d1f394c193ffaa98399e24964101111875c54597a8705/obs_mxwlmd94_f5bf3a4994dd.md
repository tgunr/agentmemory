---
type: CommandRun
title: himalaya message export subcommand not recognized
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_mxwlmd94_f5bf3a4994dd
tags: ["himalaya CLI", "terminal command execution", "unrecognized subcommand", "commandrun"]
timestamp: 2026-12-21T01:31:00.376558+00:00
source: agentmemory
session_id: local-03c774395329fad06c0d1f394c193ffaa98399e24964101111875c54597a8705
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to export a himalaya email message using the 'export' subcommand, but himalaya does not recognize 'export' as a valid subcommand for 'message'. The command fell back to showing help output, exiting with code 0 despite the original subcommand being invalid.

## Facts
- Tool name: terminal
- Command attempted: cd /tmp && /opt/homebrew/bin/himalaya message export --account default 369800 -d 2>/dev/null || /opt/homebrew/bin/himalaya message export --help 2>&1 | head -30
- Error returned: unrecognized subcommand 'export'
- Usage shown: himalaya message [OPTIONS] <COMMAND>
- Exit code: 0 (fallback help command succeeded)
- Duration: 219 ms
- Task ID: cron:4146a8cc1cca:4b966ff24dd14d2babf3cdf27d7ff003
- Tool call ID: call_9824d96e785143cae80dd75f
- Status: ok, is_error: false

## Concepts
- himalaya CLI
- terminal command execution
- unrecognized subcommand

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
