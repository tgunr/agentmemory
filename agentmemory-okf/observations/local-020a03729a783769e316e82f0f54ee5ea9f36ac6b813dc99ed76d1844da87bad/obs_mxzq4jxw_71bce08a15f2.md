---
type: CommandRun
title: himalaya folder list fails: unrecognized subcommand
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_mxzq4jxw_71bce08a15f2
tags: ["himalaya CLI", "terminal command execution", "unrecognized subcommand error", "commandrun"]
timestamp: 2026-12-23T06:00:25.844885+00:00
source: agentmemory
session_id: local-020a03729a783769e316e82f0f54ee5ea9f36ac6b813dc99ed76d1844da87bad
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email folders using the himalaya CLI for both default and gmail accounts, but the installed himalaya version does not recognize the 'folder' subcommand. Both invocations printed usage help and an unrecognized subcommand error, yet the process exited with code 0.

## Facts
- Executed: /opt/homebrew/bin/himalaya folder list --account default and --account gmail
- Error: unrecognized subcommand 'folder' for both accounts
- Exit code: 0 despite usage errors displayed
- Duration: 189ms; tool_name: terminal
- Task ID: cron:4146a8cc1cca:be83e34c88484ea09a5752068fc87211

## Concepts
- himalaya CLI
- terminal command execution
- unrecognized subcommand error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
