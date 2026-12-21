---
type: CommandRun
title: Himalaya email CLI check partially failed
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxwmo6gf_6d609caf6aee
tags: ["himalaya CLI", "email envelope listing", "Gmail unread count", "commandrun"]
timestamp: 2026-12-21T02:00:24.495175+00:00
source: agentmemory
session_id: local-3af9fb6bd012f203d43707158429e5be0bdacc05a12c46fe3084557657d4cd3a
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using the himalaya CLI. The default account query failed because 'date' is not a valid argument for 'envelope list', but the Gmail unread count succeeded, reporting 47 unread messages.

## Facts
- Tool: terminal, duration 818ms, exit_code 0, is_error false
- Command: himalaya envelope list --account default date 2026-12-20 --page-size 100 failed with "error: unexpected argument 'date' found"
- Command: himalaya envelope list --account gmail --page-size 50 | grep -c '*' returned 47 unread Gmail messages
- himalaya binary located at /opt/homebrew/bin/himalaya

## Concepts
- himalaya CLI
- email envelope listing
- Gmail unread count

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
