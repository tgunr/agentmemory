---
type: Error
title: Command blocked: heredoc script execution not allowed in cron mode
description: Attempt to inspect shell profile files was rejected by safety approval hook
resource: agentmemory://observation/obs_mw0tgd5v_93150a160f3c
tags: ["cron mode approval", "dangerous command blocking", "heredoc script execution", "shell profile inspection", "post_tool_call hook", "error"]
timestamp: 2026-11-03T15:01:57.279948+00:00
source: agentmemory
session_id: local-32a66f7a3907749a1297cf0c191e7dda2a6b230f3349a1cd167fdd6447ab42a8
importance: 3
confidence: 1
---
# Summary

The agent tried to inspect the user's shell startup files using a Python heredoc script, but the terminal hook rejected it because heredoc script execution is flagged as dangerous and cron jobs have no user present to approve. The task must be retried with a non-heredoc approach (e.g., direct shell commands) or after enabling cron approvals in config.yaml.

## Facts
- Command attempted to read /Users/davec/.bash_profile, .bashrc, .zshrc, and .zprofile to print the first 200 characters of each
- Blocked by policy: "Command flagged as dangerous (script execution via heredoc) but cron jobs run without a user present to approve it"
- Exit code -1, empty output, status "blocked"
- Alternative suggested: avoid heredoc execution; to permit dangerous commands in cron jobs set approvals.cron_mode: approve in config.yaml

## Concepts
- cron mode approval
- dangerous command blocking
- heredoc script execution
- shell profile inspection
- post_tool_call hook

## Files
- `/Users/davec/.bash_profile`
- `/Users/davec/.bashrc`
- `/Users/davec/.zshrc`
- `/Users/davec/.zprofile`

_Importance: 3 · Confidence: 1_
