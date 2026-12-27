---
type: CommandRun
title: himalaya message read fails with invalid --preview flag
description: Terminal command attempted to read messages 370013 and 370012
resource: agentmemory://observation/obs_mxzhk5id_0cf4be853006
tags: ["CLI argument validation", "himalaya email client", "command-line flag error", "commandrun"]
timestamp: 2026-12-23T02:00:37.093213+00:00
source: agentmemory
session_id: local-91b725d1e7de1092d9941cde3dea7db9f3d107319fefa5a0c379ea4d0de537ae
importance: 3
confidence: 1
---
# Summary

A terminal command tried to read two email messages using the himalaya CLI but failed because --preview is not a valid argument for the message read subcommand. Both message IDs (370013 and 370012) returned the same argument error, indicating the flag needs to be removed or the command syntax corrected.

## Facts
- Command: himalaya message read --account default --preview --no-headers for IDs 370013 and 370012
- Error: "unexpected argument '--preview' found" for both messages
- Correct usage per CLI: himalaya message read --account <NAME> <ID>
- Exit code was 0 despite the error output
- himalaya binary located at /opt/homebrew/bin/himalaya

## Concepts
- CLI argument validation
- himalaya email client
- command-line flag error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
