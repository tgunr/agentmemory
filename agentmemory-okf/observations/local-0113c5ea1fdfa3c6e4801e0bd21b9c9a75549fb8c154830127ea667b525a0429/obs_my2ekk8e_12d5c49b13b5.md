---
type: CommandRun
title: Himalaya envelope list command failed with unexpected argument
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_my2ekk8e_12d5c49b13b5
tags: ["himalaya CLI", "command-line argument error", "email envelope listing", "commandrun"]
timestamp: 2026-12-25T03:00:15.854572+00:00
source: agentmemory
session_id: local-0113c5ea1fdfa3c6e4801e0bd21b9c9a75549fb8c154830127ea667b525a0429
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list Gmail email envelopes using the himalaya CLI, but it failed because 'date' was passed as an unexpected argument. The himalaya envelope list subcommand does not accept a date argument, resulting in a usage error message instead of email data.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60 date 2026-12-24 2&>1 | tail -60
- Tool name: terminal
- Command output: error: unexpected argument 'date' found
- Usage hint shown: himalaya envelope list [OPTIONS]
- Command exit code: 0
- Tool status: ok, no tool-level error
- Task ID: cron:4146a8cc1cca:b8be18f6a18a4641920a92c7001bfea8
- Timeout: 120 seconds

## Concepts
- himalaya CLI
- command-line argument error
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
