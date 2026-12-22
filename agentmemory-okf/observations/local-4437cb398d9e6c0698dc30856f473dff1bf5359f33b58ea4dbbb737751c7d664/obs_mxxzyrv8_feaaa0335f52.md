---
type: CommandRun
title: himalaya envelope list fails on unexpected date argument
description: Terminal command rejected date filter syntax
resource: agentmemory://observation/obs_mxxzyrv8_feaaa0335f52
tags: ["CLI argument parsing", "himalaya email client", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T01:00:19.988725+00:00
source: agentmemory
session_id: local-4437cb398d9e6c0698dc30856f473dff1bf5359f33b58ea4dbbb737751c7d664
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list Gmail email envelopes via himalaya for date 2026-12-20, but the CLI rejected 'date' as an unexpected argument. The command exited with code 0 even though the usage error was printed, suggesting the error may not have been properly surfaced or handled by the caller.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-20 --page-size 40 2>&1 | head -50
- Error output: unexpected argument 'date' found
- Exit code: 0 despite error message; status: ok
- Triggered by post_tool_call hook for task cron:4146a8cc1cca:7576fafaf7e54c3da18c915e3aec4818

## Concepts
- CLI argument parsing
- himalaya email client
- terminal command execution

_Importance: 3 · Confidence: 1_
