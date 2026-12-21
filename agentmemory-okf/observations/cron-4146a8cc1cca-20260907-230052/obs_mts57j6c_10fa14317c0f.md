---
type: CommandRun
title: himalaya folder list failed: --account flag unsupported
description: CLI rejected --account argument when listing email folders
resource: agentmemory://observation/obs_mts57j6c_10fa14317c0f
tags: ["himalaya CLI", "email folder listing", "CLI argument error", "commandrun"]
timestamp: 2026-09-08T04:01:40.304203+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_230052
importance: 2
confidence: 1
---
# Summary

The himalaya CLI rejected the --account flag when attempting to list folders, indicating the installed version uses a different global option or account-selection mechanism. The user needs to consult himalaya --help to find the correct syntax before retrying the folder listing.

## Facts
- Command run: himalaya --account default folder list (timeout 30)
- Error: unexpected argument '--account' found
- CLI usage printed: himalaya [OPTIONS] [COMMAND]
- Exit code reported as 0 despite the argument error
- Suggested next step: check himalaya --help for correct account selection flag

## Concepts
- himalaya CLI
- email folder listing
- CLI argument error

_Importance: 2 · Confidence: 1_
