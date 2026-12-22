---
type: CommandRun
title: himalaya envelope list rejects -o json flag
description: Terminal command attempted JSON output via unsupported -o option
resource: agentmemory://observation/obs_mxvtqzk6_0dcc2fbfb87d
tags: ["CLI flag validation", "himalaya email client", "JSON output", "commandrun"]
timestamp: 2026-12-20T12:30:46.156528+00:00
source: agentmemory
session_id: local-e7479501b4bfed684bcb06454bb1a37daeb0416beaf186a6b204c762ab41208d
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes as JSON using the -o json flag, but himalaya rejected it as an unexpected argument. The subsequent help output showed that while himalaya supports JSON output through other means, the -o flag is not valid for the envelope list subcommand. This matters because any automation relying on -o json for himalaya envelope list will fail.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 200 -o json
- Error returned: error: unexpected argument '-o' found
- himalaya envelope list does not accept -o or --output flag
- --help output confirms global options exist but -o is not among them for this subcommand
- Exit code was 0 because the pipeline (head, echo) completed successfully despite himalaya error

## Concepts
- CLI flag validation
- himalaya email client
- JSON output

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
