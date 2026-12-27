---
type: CommandRun
title: himalaya folder list fails with unrecognized subcommand
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_mxzyppph_da73eef35774
tags: ["himalaya CLI", "terminal command", "email client", "commandrun"]
timestamp: 2026-12-23T10:00:50.021702+00:00
source: agentmemory
session_id: local-b41be683459808cc55cd0f695f3c11bd83ee35217d833439e0fbf98dd83c9592
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list email folders using the himalaya CLI, but the 'folder' subcommand is not recognized by the installed version of himalaya, resulting in a usage error message despite exit code 0.

## Facts
- Command executed: /opt/homebrew/bin/himalaya folder list --account default 2>&1 | head -20
- Tool output error: unrecognized subcommand 'folder'
- Exit code: 0, is_error: false, status: ok
- Duration: 270ms
- Task ID: cron:4146a8cc1cca:5ac5a74a37b749beb5371351662a8868

## Concepts
- himalaya CLI
- terminal command
- email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
