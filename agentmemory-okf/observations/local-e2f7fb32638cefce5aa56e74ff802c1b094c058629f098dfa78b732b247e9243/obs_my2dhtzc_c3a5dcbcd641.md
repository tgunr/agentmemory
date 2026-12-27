---
type: CommandRun
title: Himalaya envelope list command rejected invalid 'date' argument
description: Terminal command execution failed with exit code 2
resource: agentmemory://observation/obs_my2dhtzc_c3a5dcbcd641
tags: ["command-line interface", "CLI argument validation", "himalaya email client", "commandrun"]
timestamp: 2026-12-25T02:30:08.904182+00:00
source: agentmemory
session_id: local-e2f7fb32638cefce5aa56e74ff802c1b094c058629f098dfa78b732b247e9243
importance: 3
confidence: 1
---
# Summary

The terminal command to list himalaya email envelopes failed because 'date' was supplied as a positional argument, which the CLI does not accept. The error indicates that 'himalaya envelope list' only accepts options, not positional date arguments. This is a routine command syntax error requiring the date filter to be passed as a supported option or removed.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 date 2026-12-24
- Exit code: 2, duration: 224ms, tool: terminal
- Error: unexpected argument 'date' found; valid usage is himalaya envelope list [OPTIONS]
- Account: gmail, page-size: 25

## Concepts
- command-line interface
- CLI argument validation
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
