---
type: CommandRun
title: himalaya folder list rejected as unrecognized subcommand
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mxzhk5w2_e92b6f53a76f
tags: ["himalaya CLI", "unrecognized subcommand", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T02:00:37.586742+00:00
source: agentmemory
session_id: local-91b725d1e7de1092d9941cde3dea7db9f3d107319fefa5a0c379ea4d0de537ae
importance: 4
confidence: 1
---
# Summary

A post_tool_call observation recorded a terminal invocation of the himalaya CLI to list mail folders for the default and gmail accounts. The himalaya binary at /opt/homebrew/bin/himalaya does not recognize the 'folder' subcommand, printing usage info for both accounts. The command completed with exit code 0, so the failure was only visible in the command output text.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya folder list --account default 2>&1 | head -20; echo ---; /opt/homebrew/bin/himalaya folder list --account gmail 2>&1 | head -25
- Both attempts returned: error: unrecognized subcommand 'folder' followed by usage hint
- Exit code was 0 and is_error false despite the error output; duration 197 ms

## Concepts
- himalaya CLI
- unrecognized subcommand
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
