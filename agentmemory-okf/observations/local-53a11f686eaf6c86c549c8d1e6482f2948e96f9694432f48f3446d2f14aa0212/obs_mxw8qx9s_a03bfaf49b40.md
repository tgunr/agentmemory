---
type: CommandRun
title: himalaya message read fails with unsupported --no-headers flag
description: Terminal loop attempted to read email messages 369740, 369800, 369752
resource: agentmemory://observation/obs_mxw8qx9s_a03bfaf49b40
tags: ["himalaya CLI", "command-line argument error", "email message retrieval", "commandrun"]
timestamp: 2026-12-20T19:30:37.936690+00:00
source: agentmemory
session_id: local-53a11f686eaf6c86c549c8d1e6482f2948e96f9694432f48f3446d2f14aa0212
importance: 3
confidence: 1
---
# Summary

A shell loop attempted to read three email messages via the himalaya CLI, but the --no-headers flag is not supported by the installed version. Each invocation (IDs 369740, 369800, 369752) failed with an unexpected argument error. The command needs to be revised to remove unsupported flags before message retrieval can succeed.

## Facts
- Command ran in /tmp using /opt/homebrew/bin/himalaya message read --account default --no-headers --preview -- ID
- All three message IDs (369740, 369800, 369752) returned error: unexpected argument '--no-headers' found
- Correct usage per CLI help: himalaya message read --account <NAME> <ID>
- Tool wrapper reported status ok and exit_code 0 despite CLI errors

## Concepts
- himalaya CLI
- command-line argument error
- email message retrieval

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
