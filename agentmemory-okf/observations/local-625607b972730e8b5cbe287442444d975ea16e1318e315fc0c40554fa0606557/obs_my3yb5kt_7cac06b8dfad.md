---
type: CommandRun
title: Himalaya CLI folder list fails: unrecognized subcommand
description: post_tool_call hook terminal command execution
resource: agentmemory://observation/obs_my3yb5kt_7cac06b8dfad
tags: ["himalaya CLI email client", "terminal command execution", "email folder management", "commandrun"]
timestamp: 2026-12-26T05:00:35.453253+00:00
source: agentmemory
session_id: local-625607b972730e8b5cbe287442444d975ea16e1318e315fc0c40554fa0606557
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email folders using himalaya CLI for default and gmail accounts. Both invocations failed because the installed himalaya version does not recognize the 'folder' subcommand. The surrounding tool wrapper reported success (exit_code 0, is_error: false) even though the CLI emitted error messages.

## Facts
- Executed: /opt/homebrew/bin/himalaya folder list --account default 2&>1 | head -20 and same for --account gmail
- Both accounts returned: error: unrecognized subcommand 'folder'
- himalaya binary at /opt/homebrew/bin/himalaya does not support the folder subcommand
- tool_output exit_code: 0; wrapper status: ok, is_error: false despite CLI error
- Task ID: cron:4146a8cc1cca:637f9bac01934cffaac668b7b6f3f44e; tool_call_id: call_a1fb9313204fc4ff53cb3b4e

## Concepts
- himalaya CLI email client
- terminal command execution
- email folder management

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
