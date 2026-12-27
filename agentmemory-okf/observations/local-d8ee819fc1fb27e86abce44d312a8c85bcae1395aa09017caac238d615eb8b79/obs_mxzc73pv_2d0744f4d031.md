---
type: CommandRun
title: Himalaya message read failed due to invalid --preview flag
description: Terminal command attempted to read email messages 369983, 369978, 369975
resource: agentmemory://observation/obs_mxzc73pv_2d0744f4d031
tags: ["himalaya CLI email client", "command-line argument validation", "commandrun"]
timestamp: 2026-12-22T23:30:30.163151+00:00
source: agentmemory
session_id: local-d8ee819fc1fb27e86abce44d312a8c85bcae1395aa09017caac238d615eb8b79
importance: 3
confidence: 1
---
# Summary

A terminal command looped over three message IDs (369983, 369978, 369975) attempting to read them via the himalaya CLI with a --preview flag. The flag is invalid for the himalaya message read subcommand, causing all three reads to fail with an argument error, though the shell command itself exited with code 0.

## Facts
- Tool: terminal, duration 285ms, exit code 0, is_error false
- Command looped over message IDs 369983, 369978, 369975 using himalaya message read --account default $id --preview
- himalaya message read does not support --preview; correct usage is himalaya message read --account <NAME> <ID>
- All three reads failed with "unexpected argument '--preview' found"

## Concepts
- himalaya CLI email client
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`
- `/private/tmp`

_Importance: 3 · Confidence: 1_
