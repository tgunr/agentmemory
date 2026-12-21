---
type: CommandRun
title: himalaya CLI rejects --output flag in account and envelope list commands
description: Both himalaya invocations failed with exit code 2 due to CLI argument parsing error
resource: agentmemory://observation/obs_mw6h0mip_5bc60205a89c
tags: ["himalaya CLI", "email CLI", "CLI option parsing error", "命令行参数错误", "邮箱命令行工具", "commandrun"]
timestamp: 2026-11-07T14:00:24.574447+00:00
source: agentmemory
session_id: local-1b7166da4a86c4b067c2593ddd740dfc4816cd29cc53ac4dc5aaa95822caa66f
importance: 3
confidence: 1
---
# Summary

The himalaya email CLI rejected the --output json flag on both the account list and envelope list subcommands, indicating this installed version does not support that option in that position (or at all; it may need to be a global flag placed before the subcommand). Exit code 2 means the shell command failed entirely and no accounts or envelopes were retrieved, so the command must be adjusted (e.g., check himalaya --help or version) before retrying.

## Facts
- Command: himalaya account list --output json; himalaya envelope list --account default --output json --page-size 50 'after 2026-11-05'
- Error: "unexpected argument '--output' found" for both subcommands
- Usage shown: himalaya account list [OPTIONS] and himalaya envelope list --account <NAME>
- Exit code 2; timeout was 60s
- No account list or envelope data was returned

## Concepts
- himalaya CLI
- email CLI
- CLI option parsing error
- 命令行参数错误
- 邮箱命令行工具

_Importance: 3 · Confidence: 1_
