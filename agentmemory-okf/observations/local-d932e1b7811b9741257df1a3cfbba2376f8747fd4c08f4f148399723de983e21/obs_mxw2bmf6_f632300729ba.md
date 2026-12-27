---
type: CommandRun
title: Checked himalaya envelope list JSON output support
description: Verified --json flag exists for machine-readable output
resource: agentmemory://observation/obs_mxw2bmf6_f632300729ba
tags: ["CLI JSON output", "himalaya email client", "command-line help parsing", "commandrun"]
timestamp: 2026-12-20T16:30:46.338891+00:00
source: agentmemory
session_id: local-d932e1b7811b9741257df1a3cfbba2376f8747fd4c08f4f148399723de983e21
importance: 3
confidence: 1
---
# Summary

Ran a help-grep against the himalaya CLI to determine whether the envelope list subcommand supports JSON output. Confirmed the --json flag exists and formats command output or errors as JSON strings, which is relevant for building automated email workflows.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help piped through grep for output/json options
- --json flag is available: "Enable JSON output. When set, command output (data or errors) is displayed as JSON string."
- Exit code: 0, no error
- Tool call ID: call_9f9750e69492b9807d9434de

## Concepts
- CLI JSON output
- himalaya email client
- command-line help parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
