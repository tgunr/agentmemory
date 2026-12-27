---
type: CommandRun
title: himalaya envelope list rejects unsupported --folder flag
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_mxzufxvm_bb87c62cf0d7
tags: ["himalaya CLI", "email envelope listing", "command-line argument validation", "commandrun"]
timestamp: 2026-12-23T08:01:15.586568+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 3
confidence: 1
---
# Summary

The terminal ran himalaya envelope list with --folder Junk and --page-size 25, but the CLI does not support --folder for this subcommand. The only accepted argument is --account <NAME>. Despite the error message, the shell pipeline returned exit code 0 and the hook recorded status ok.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --folder Junk --page-size 25 2>&1 | tail -30
- Error: unexpected argument '--folder' found
- Usage: himalaya envelope list --account <NAME>
- Exit code: 0, status: ok, is_error: false
- Task ID: cron:4146a8cc1cca:1cee8bd5de8c4e3da1f43266c3c25744
- Tool call ID: call_f5e29ef4d45cca683b7637b9

## Concepts
- himalaya CLI
- email envelope listing
- command-line argument validation

_Importance: 3 · Confidence: 1_
