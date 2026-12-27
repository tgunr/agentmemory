---
type: CommandRun
title: Himalaya envelope list fails with invalid --folder argument
description: Terminal command returned exit code 2 after 289ms
resource: agentmemory://observation/obs_my2kzy65_961d34f0cc6a
tags: ["CLI argument validation", "himalaya email client", "command-line interface error handling", "commandrun"]
timestamp: 2026-12-25T06:00:11.453281+00:00
source: agentmemory
session_id: local-23d62bf7fa372d39481ea186ff821bdd31102f66618e0d8fa75adcaca4eec9b6
importance: 3
confidence: 1
---
# Summary

A terminal command using the himalaya CLI to list email envelopes failed because the --folder argument is not accepted by the envelope list subcommand. The process exited with code 2 after 289ms, indicating invalid CLI arguments rather than a runtime failure. The --folder flag should be removed or replaced with a supported himalaya subcommand for folder-specific operations.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --account gmail --folder INBOX --page-size 40 2>&1
- Exit code: 2, status: error, duration: 289ms
- Error: unexpected argument '--folder' found
- Expected usage: himalaya envelope list --account <NAME>
- Task ID: cron:4146a8cc1cca:b81bc5a62d2f46f38c0c06cb076a4b2a

## Concepts
- CLI argument validation
- himalaya email client
- command-line interface error handling

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
