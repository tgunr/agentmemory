---
type: CommandRun
title: Himalaya CLI folder subcommand not recognized
description: Terminal command failed with exit code 2
resource: agentmemory://observation/obs_mxx2rn7r_07beb5fe5a81
tags: ["CLI subcommand error", "himalaya email client", "commandrun"]
timestamp: 2026-12-21T09:31:00.039096+00:00
source: agentmemory
session_id: local-670d25b010a91d8064620dc2d8ff5d96e9e526538927d1cb014b598677ff18fa
importance: 2
confidence: 1
---
# Summary

A terminal command invoking the himalaya CLI with the 'folder list' subcommand failed because 'folder' is not a recognized subcommand. The command exited with code 2 and returned usage information, indicating either an incorrect subcommand name or a version mismatch in the himalaya email client CLI.

## Facts
- Command: /opt/homebrew/bin/himalaya folder list --account default
- Error: unrecognized subcommand 'folder'
- Exit code: 2
- is_error: true
- Task ID: cron:4146a8cc1cca:a7080c9253f94a86b07240b8396f31f4

## Concepts
- CLI subcommand error
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
