---
type: CommandRun
title: Himalaya folder list command exited with code 1
description: Cron task listing Gmail and default email folders
resource: agentmemory://observation/obs_mxxjwo3l_449d3bc53588
tags: ["himalaya CLI", "email folder listing", "IMAP folder management", "cron job", "commandrun"]
timestamp: 2026-12-21T17:30:47.937092+00:00
source: agentmemory
session_id: local-5894e3911f619e69a2644487bbebb2a90d96d4af1bd803807a794f431f212449
importance: 3
confidence: 1
---
# Summary

A terminal command ran the himalaya email CLI to list folders matching spam, junk, trash, or all for the gmail and default accounts. The command failed with exit code 1 and produced only the echo separator, meaning no matching folders were returned or the listing failed. This indicates the expected special folders may not exist or be accessible via himalaya for these accounts.

## Facts
- Command: H=/opt/homebrew/bin/himalaya; $H folder list --account gmail 2&>1 | grep -iE 'spam|junk|trash|all' ; echo ---; $H folder list --account default 2&>1 | grep -iE 'spam|junk|trash|all'
- Exit code: 1; is_error: true; status: error; error_message: exit 1
- Tool output contained only "---" separator; no folder names matched the spam/junk/trash/all filter
- Duration: 112 ms; task_id: cron:4146a8cc1cca:8e4e92841afc4085a15f9d0b48f884bd; tool_call_id: call_2c73004d898f6e0927c6f8e3

## Concepts
- himalaya CLI
- email folder listing
- IMAP folder management
- cron job

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
