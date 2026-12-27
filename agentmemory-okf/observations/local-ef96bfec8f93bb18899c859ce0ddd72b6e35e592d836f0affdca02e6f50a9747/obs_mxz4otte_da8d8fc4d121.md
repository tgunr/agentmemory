---
type: CommandRun
title: himalaya envelope list rejected invalid date argument
description: Attempted to list default-account emails for 2026-12-21
resource: agentmemory://observation/obs_mxz4otte_da8d8fc4d121
tags: ["himalaya CLI", "email envelope listing", "CLI argument validation", "commandrun"]
timestamp: 2026-12-22T20:00:20.210691+00:00
source: agentmemory
session_id: local-ef96bfec8f93bb18899c859ce0ddd72b6e35e592d836f0affdca02e6f50a9747
importance: 3
confidence: 1
---
# Summary

The command failed because himalaya envelope list does not accept a positional date argument in this invocation. The error indicates the date filter needs to be passed using a supported option rather than a bare argument.

## Facts
- Command was /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-21 --page-size 50
- Himalaya reported error: unexpected argument 'date' found
- Usage shows himalaya envelope list accepts OPTIONS, not a positional date argument
- Tool output exit_code was 0 despite the error message

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument validation

_Importance: 3 · Confidence: 1_
