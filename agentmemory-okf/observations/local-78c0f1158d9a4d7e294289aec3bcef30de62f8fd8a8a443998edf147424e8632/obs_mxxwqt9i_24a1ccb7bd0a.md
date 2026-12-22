---
type: CommandRun
title: himalaya envelope list rejects date argument
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxxwqt9i_24a1ccb7bd0a
tags: ["himalaya email CLI", "command-line argument validation", "envelope list", "commandrun"]
timestamp: 2026-12-21T23:30:09.702256+00:00
source: agentmemory
session_id: local-78c0f1158d9a4d7e294289aec3bcef30de62f8fd8a8a443998edf147424e8632
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to check himalaya version and list envelopes for a specific date. The version check succeeded (v2.1.0), but the envelope list command failed because 'date' is not a valid argument for himalaya envelope list. The command exited with code 0 despite the error, likely due to piping through head.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Command attempted: himalaya envelope list --account default date 2026-12-21
- Error: unexpected argument 'date' found; himalaya envelope list does not accept positional date argument
- Exit code was 0 despite error output (piped through head -60)

## Concepts
- himalaya email CLI
- command-line argument validation
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
