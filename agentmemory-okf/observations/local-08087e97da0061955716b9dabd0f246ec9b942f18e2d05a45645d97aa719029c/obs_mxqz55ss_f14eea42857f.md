---
type: CommandRun
title: List email junk/spam folders
description: Using himalaya CLI to inspect folder names across accounts
resource: agentmemory://observation/obs_mxqz55ss_f14eea42857f
tags: ["himalaya CLI", "email folder management", "shell scripting", "commandrun"]
timestamp: 2026-12-17T03:02:55.132212+00:00
source: agentmemory
session_id: local-08087e97da0061955716b9dabd0f246ec9b942f18e2d05a45645d97aa719029c
importance: 3
confidence: 1
---
# Summary

The agent executed a shell loop to identify which folders are classified as junk or spam in the himalaya email client. This confirms the folder naming convention for automated email management tasks.

## Facts
- Command iterated through 'default' and 'gmail' accounts
- Used /opt/homebrew/bin/himalaya folder list command
- Found matching folders: 'default junk' and 'gmail junk'

## Concepts
- himalaya CLI
- email folder management
- shell scripting

_Importance: 3 · Confidence: 1_
