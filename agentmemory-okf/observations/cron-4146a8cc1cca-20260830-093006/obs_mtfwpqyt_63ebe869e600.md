---
type: Error
title: Command blocked by security scan
description: Attempted to write timestamp to dotfile in home directory
resource: agentmemory://observation/obs_mtfwpqyt_63ebe869e600
tags: ["security scan", "dotfile overwrite", "command redirection", "cron job security", "error"]
timestamp: 2026-08-30T14:30:39.553583+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260830_093006
importance: 5
confidence: 1
---
# Summary

The attempt to log the last run time of the email triage process failed because the security scanner blocked the redirection of output to a dotfile in the home directory. This is a preventative measure against unauthorized shell configuration changes during automated tasks.

## Facts
- Command: date -u +%FT%TZ > ~/.hermes/email-triage-lastrun.txt
- Error: BLOCKED: Security scan — [HIGH] Dotfile overwrite detected
- Reason: Redirection to dotfiles in home directory is restricted to prevent shell configuration overwrites
- Suggested fix: Use an alternative approach or modify approvals.cron_mode in config.yaml

## Concepts
- security scan
- dotfile overwrite
- command redirection
- cron job security

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
