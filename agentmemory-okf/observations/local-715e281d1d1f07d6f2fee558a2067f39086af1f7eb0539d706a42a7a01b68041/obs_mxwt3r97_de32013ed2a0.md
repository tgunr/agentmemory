---
type: CommandRun
title: Himalaya envelope list rejected invalid --folder argument
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_mxwt3r97_de32013ed2a0
tags: ["himalaya", "email CLI", "command-line argument validation", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T05:00:28.987515+00:00
source: agentmemory
session_id: local-715e281d1d1f07d6f2fee558a2067f39086af1f7eb0539d706a42a7a01b68041
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list email envelopes with himalaya, but it failed because the envelope list subcommand does not accept a --folder argument. The tool returned the CLI usage error indicating only --account is supported. The command wrapper reported success (exit_code 0, is_error false) even though the underlying command produced an error message.

## Facts
- Command: cd ~ && /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 25 2>&1 | head -60
- Error: unexpected argument '--folder' found
- Correct usage per error: himalaya envelope list --account <NAME>
- Exit code: 0; duration: 193ms; is_error: false
- Tool: terminal; task_id: cron:4146a8cc1cca:6ed585e85cde42cca6e8393e5f9f86f6

## Concepts
- himalaya
- email CLI
- command-line argument validation
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
