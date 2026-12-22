---
type: CommandRun
title: himalaya envelope list fails with --folder argument
description: Attempted to list Junk folder envelopes for default and gmail accounts
resource: agentmemory://observation/obs_mxwnre7n_c7e99fb1a9ad
tags: ["himalaya CLI email client", "command line argument error", "himalaya envelope list", "commandrun"]
timestamp: 2026-12-21T02:30:54.131401+00:00
source: agentmemory
session_id: local-dabedc37cce08508f79ee2ed8e2ba71d482ca3d3df6d294e0e9c10b807aab370
importance: 3
confidence: 1
---
# Summary

Attempted to list email envelopes from Junk folders for both default and gmail accounts using the himalaya CLI. Both invocations failed because the envelope list subcommand does not accept a --folder argument; it only supports --account <NAME>. The errors appeared in tool output but the hook reported no error with exit code 0, likely due to piping through head.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --folder "Junk" -s 10
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --folder "Junk" -s 10
- Error: unexpected argument '--folder' found for both accounts
- Correct usage: himalaya envelope list --account <NAME>
- Hook reported is_error: false and exit_code 0 despite CLI errors (output piped through head)

## Concepts
- himalaya CLI email client
- command line argument error
- himalaya envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
