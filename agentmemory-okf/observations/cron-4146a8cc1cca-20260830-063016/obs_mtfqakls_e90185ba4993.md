---
type: Error
title: Command blocked by security scan
description: Terminal command attempted to write to a dotfile
resource: agentmemory://observation/obs_mtfqakls_e90185ba4993
tags: ["security scan", "dotfile overwrite", "command redirection", "error"]
timestamp: 2026-08-30T11:30:53.773071+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260830_063016
importance: 5
confidence: 1
---
# Summary

The attempt to record the timestamp of the last email triage run failed because the security scanner blocked the redirection of command output to a dotfile in the home directory. This is a safety measure to prevent accidental corruption of shell configurations in automated environments.

## Facts
- Command: `date -u +%FT%TZ > ~/.hermes/email-triage-lastrun.txt`
- Error: BLOCKED: Security scan — [HIGH] Dotfile overwrite detected
- Reason: Redirecting output to a dotfile in the home directory is prohibited to prevent shell configuration overwrites during automated runs

## Concepts
- security scan
- dotfile overwrite
- command redirection

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
