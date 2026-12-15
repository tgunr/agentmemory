---
type: Error
title: Command blocked by security scan
description: Attempted to write timestamp to dotfile via terminal
resource: agentmemory://observation/obs_mtfthx74_6c7c44fa7c73
tags: ["security policy", "dotfile overwrite", "file redirection", "shell configuration security", "error"]
timestamp: 2026-08-30T13:00:35.532390+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260830_080002
importance: 5
confidence: 1
---
# Summary

The attempt to record the last execution time of the email triage task was blocked by a security policy. The system prevents redirection of output to dotfiles in the home directory to mitigate risks of shell configuration overwrites.

## Facts
- Command: `date -u +%FT%TZ > ~/.hermes/email-triage-lastrun.txt`
- Security scan flagged the operation as [HIGH] risk due to dotfile overwrite in home directory
- Error suggests using `approvals.cron_mode: approve` in `config.yaml` to bypass for cron jobs

## Concepts
- security policy
- dotfile overwrite
- file redirection
- shell configuration security

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
