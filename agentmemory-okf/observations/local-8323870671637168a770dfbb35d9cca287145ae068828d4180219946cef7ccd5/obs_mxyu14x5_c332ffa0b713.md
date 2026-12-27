---
type: CommandRun
title: Himalaya CLI rejects --folder flag
description: Attempted to list Spam emails for Gmail account
resource: agentmemory://observation/obs_mxyu14x5_c332ffa0b713
tags: ["Himalaya CLI", "email envelope listing", "CLI argument compatibility", "commandrun"]
timestamp: 2026-12-22T15:01:58.697123+00:00
source: agentmemory
session_id: local-8323870671637168a770dfbb35d9cca287145ae068828d4180219946cef7ccd5
importance: 4
confidence: 1
---
# Summary

The attempted Spam folder listing failed because this installed Himalaya version does not accept --folder. Only --account is shown in the command usage, so folder selection needs a different supported syntax or version-specific option.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --folder Spam --page-size 20
- Error: unexpected argument '--folder' found
- Usage shown: himalaya envelope list --account <NAME>
- Exit code reported as 0 despite CLI error output

## Concepts
- Himalaya CLI
- email envelope listing
- CLI argument compatibility

_Importance: 4 · Confidence: 1_
