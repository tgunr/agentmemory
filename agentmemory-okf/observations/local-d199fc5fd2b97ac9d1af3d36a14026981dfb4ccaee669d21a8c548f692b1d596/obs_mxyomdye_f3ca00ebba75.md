---
type: CommandRun
title: Himalaya envelope list for default and gmail accounts
description: Cron task executing terminal command to list email envelopes
resource: agentmemory://observation/obs_mxyomdye_f3ca00ebba75
tags: ["himalaya CLI", "email envelope listing", "cron job", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T12:30:32.486529+00:00
source: agentmemory
session_id: local-d199fc5fd2b97ac9d1af3d36a14026981dfb4ccaee669d21a8c548f692b1d596
importance: 3
confidence: 1
---
# Summary

A terminal command was executed via a cron task to list email envelopes from two accounts (default and gmail) using the himalaya CLI. Each command output was redirected to a separate temp file under /tmp, and both files were verified to contain 65 lines each, confirming successful retrieval of envelope data for both accounts.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope list for account "default" and "gmail" with page size 60
- Output saved to /tmp/def60.txt and /tmp/gm60.txt respectively
- Both files contain 65 lines each, 130 total lines
- Command completed successfully with exit code 0 in 2256 ms
- Task ID: cron:4146a8cc1cca:86f4c930cee447a68a19c1ad3365904a

## Concepts
- himalaya CLI
- email envelope listing
- cron job
- terminal command execution

## Files
- `/tmp/def60.txt`
- `/tmp/gm60.txt`

_Importance: 3 · Confidence: 1_
