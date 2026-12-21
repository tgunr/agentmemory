---
type: CommandRun
title: himalaya folder list subcommand not recognized
description: Terminal command attempted to list email folders for default and gmail accounts
resource: agentmemory://observation/obs_mxu8z5an_a2b086ddee00
tags: ["himalaya CLI email client", "folder subcommand not found", "未识别的子命令", "commandrun"]
timestamp: 2026-12-19T10:01:29.231794+00:00
source: agentmemory
session_id: local-7cedf3155778b48730b0d0dc10458d9ceee010fa2598f572ae38ab53ecabbf89
importance: 3
confidence: 1
---
# Summary

The agent attempted to list email folders using himalaya's CLI for both the default and gmail accounts, but the 'folder' subcommand does not exist in this version of himalaya. The command failed with 'unrecognized subcommand folder' for both accounts, indicating the folder management interface uses a different command structure. This is a discovery about the himalaya CLI API rather than a system error.

## Facts
- Command: /opt/homebrew/bin/himalaya folder list --account default and --account gmail
- himalaya binary located at /opt/homebrew/bin/himalaya
- Error: unrecognized subcommand 'folder' returned for both accounts
- Tool execution status: ok, exit_code 0, is_error false
- Task ID: cron:4146a8cc1cca:65718b95f2fe40869b9acd831b99a2f2

## Concepts
- himalaya CLI email client
- folder subcommand not found
- 未识别的子命令

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
