---
type: CommandRun
title: himalaya folder list command failed: unrecognized subcommand
description: Terminal command run via tool call
resource: agentmemory://observation/obs_mxxbbt3k_b3f7ee8511fe
tags: ["himalaya email CLI", "folder subcommand", "unrecognized subcommand error", "commandrun"]
timestamp: 2026-12-21T13:30:37.712097+00:00
source: agentmemory
session_id: local-ba9bf5291be881abaeae030090b56f713a46ceee0ccc58a5501e9ed26b5812af
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email folders using the himalaya CLI for two accounts (default and gmail), but the 'folder' subcommand is not recognized by the installed version of himalaya. Both invocations returned the same usage error, indicating the command syntax or subcommand name is incorrect for this version.

## Facts
- Command: /opt/homebrew/bin/himalaya folder list --account default and /opt/homebrew/bin/himalaya folder list --account gmail
- Error returned for both accounts: unrecognized subcommand 'folder'
- Tool output exit_code: 0; tool call status: ok, is_error: false
- Task ID: cron:4146a8cc1cca:dd6ad87e06434ed7a086bd4fe5e5bce2

## Concepts
- himalaya email CLI
- folder subcommand
- unrecognized subcommand error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
