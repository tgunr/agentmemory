---
type: Error
title: Terminal command blocked by security scan
description: Attempted to write timestamp to a dotfile
resource: agentmemory://observation/obs_mtet27rn_c3b75d210449
tags: ["security policy", "dotfile overwrite", "file redirection", "error"]
timestamp: 2026-08-29T20:00:36.560367+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_150009
importance: 5
confidence: 1
---
# Summary

The attempt to record the last run timestamp using a redirected shell command failed due to security policy restrictions regarding dotfile manipulation. An alternative method for persistent state storage that avoids home directory dotfiles is required.

## Facts
- Command 'date -u +%FT%TZ > ~/.hermes/email-triage-lastrun.txt' was blocked
- Security scanner flagged high-risk dotfile overwrite in home directory
- System prevents redirection to dotfiles to avoid accidental shell configuration corruption

## Concepts
- security policy
- dotfile overwrite
- file redirection

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
