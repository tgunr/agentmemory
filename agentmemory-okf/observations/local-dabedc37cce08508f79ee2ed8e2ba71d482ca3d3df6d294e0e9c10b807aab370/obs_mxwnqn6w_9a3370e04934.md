---
type: CommandRun
title: Himalaya envelope list rejected 'unread' argument
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxwnqn6w_9a3370e04934
tags: ["himalaya email CLI", "command-line argument validation", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T02:30:19.112680+00:00
source: agentmemory
session_id: local-dabedc37cce08508f79ee2ed8e2ba71d482ca3d3df6d294e0e9c10b807aab370
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list unread emails using himalaya's envelope list subcommand for two accounts, but the 'unread' positional argument is not accepted by that subcommand. Both invocations printed usage errors while the shell reported exit code 0, indicating the argument syntax needs correction.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account default -- unread 2&>1 | head -40; echo ===; /opt/homebrew/bin/himalaya envelope list --account gmail -- unread 2&>1 | head -40
- Both accounts (default and gmail) returned: error: unexpected argument 'unread' found
- Command exit code was 0 despite the usage errors
- Tool call ID: call_8b089bbe416466ce8b02e63c; duration: 232ms

## Concepts
- himalaya email CLI
- command-line argument validation
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
