---
type: CommandRun
title: himalaya message read fails due to unsupported --no-headers flag
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_my1c0456_e9f3bd1373ff
tags: ["himalaya CLI", "command-line argument parsing error", "commandrun"]
timestamp: 2026-12-24T09:00:36.474210+00:00
source: agentmemory
session_id: local-7f067bb65a060b0c223ea3fd0fbbe43cec1b1e9fd62c8deeb43879105f1b09b5
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to read email message 370125 using the himalaya CLI with the --no-headers flag, which is not supported by the message read subcommand. The command errored with "unexpected argument '--no-headers' found" and displayed the correct usage pattern. The tool wrapper reported exit code 0 and status ok despite the application-level error.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 370125 --no-headers 2&>1 | head -60
- Error: unexpected argument '--no-headers' found
- Correct usage: himalaya message read --account <NAME> <ID>
- Tool: terminal, duration: 203ms, wrapper status: ok
- Exit code reported: 0 despite himalaya application error

## Concepts
- himalaya CLI
- command-line argument parsing error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
