---
type: CommandRun
title: himalaya message read returns FETCH no body error
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_my35divl_02464b3614bb
tags: ["himalaya CLI", "IMAP FETCH error", "email message read", "commandrun"]
timestamp: 2026-12-25T15:30:37.137839+00:00
source: agentmemory
session_id: local-563be04292928b717cba6eac540852f7ca0523fbb849321a7b0f2e696dcd11be
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read email message 267842 using the himalaya CLI with the default account. The command returned exit code 0 but the output contained an error stating "FETCH returned no body for the requested message," suggesting the IMAP fetch operation retrieved no message body despite the shell-level success.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 267842 2>&1 | head -40
- Tool output: Error: FETCH returned no body for the requested message
- Exit code: 0 despite error message from himalaya
- Duration: 1154 ms, status: ok, is_error: false
- Task ID: cron:4146a8cc1cca:60244894ccf9474fa2e8469d3498c7f9

## Concepts
- himalaya CLI
- IMAP FETCH error
- email message read

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
