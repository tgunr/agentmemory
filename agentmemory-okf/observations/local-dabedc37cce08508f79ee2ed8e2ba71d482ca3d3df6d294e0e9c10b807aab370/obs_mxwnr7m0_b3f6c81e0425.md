---
type: CommandRun
title: himalaya folder list fails with unrecognized subcommand
description: Terminal command listing email folders for default and gmail accounts
resource: agentmemory://observation/obs_mxwnr7m0_b3f6c81e0425
tags: ["himalaya email CLI", "folder listing", "unrecognized subcommand", "commandrun"]
timestamp: 2026-12-21T02:30:45.576210+00:00
source: agentmemory
session_id: local-dabedc37cce08508f79ee2ed8e2ba71d482ca3d3df6d294e0e9c10b807aab370
importance: 3
confidence: 1
---
# Summary

Attempted to list email folders using the himalaya CLI for both the default and gmail accounts, but 'folder' is not a recognized subcommand. Both invocations fell back to printing the general usage help instead of folder listings, indicating the subcommand name or syntax is incorrect for this version of himalaya.

## Facts
- Command: /opt/homebrew/bin/himalaya folder list --account default and --account gmail, piped through head -20
- Both accounts returned: error: unrecognized subcommand 'folder'
- Exit code was 0 despite the error (pipeline exit reflects head)
- Task ID: cron:4146a8cc1cca:fd2ecefc69df499381ac0ac32541e95d
- Duration: 208 ms, status ok, no error_message

## Concepts
- himalaya email CLI
- folder listing
- unrecognized subcommand

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
