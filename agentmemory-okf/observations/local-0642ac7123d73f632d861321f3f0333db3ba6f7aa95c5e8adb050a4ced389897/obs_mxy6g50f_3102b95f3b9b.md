---
type: CommandRun
title: Himalaya CLI 'folder list' subcommand not recognized
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxy6g50f_3102b95f3b9b
tags: ["CLI tooling", "himalaya email client", "subcommand error", "commandrun"]
timestamp: 2026-12-22T04:01:47.871088+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list mail folders using the himalaya CLI, but the 'folder' subcommand is not recognized by the installed binary at /opt/homebrew/bin/himalaya. The process returned exit code 0 and printed usage information instead of a folder list, indicating a possible version mismatch, missing subcommand, or incorrect CLI syntax for this himalaya installation.

## Facts
- Executed command: cd ~ && /opt/homebrew/bin/himalaya folder list --account default 2&>1 | head -20
- Tool output: error: unrecognized subcommand 'folder' followed by usage help
- Exit code was 0 despite the error message being printed
- is_error: false, status: ok, duration_ms: 487
- Task ID: cron:4146a8cc1cca:c9979828e46547079e747539d456ca59

## Concepts
- CLI tooling
- himalaya email client
- subcommand error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
