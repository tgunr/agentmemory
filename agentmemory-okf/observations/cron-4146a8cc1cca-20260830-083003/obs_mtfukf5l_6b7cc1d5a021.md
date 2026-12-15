---
type: Error
title: Command blocked by security scan
description: Terminal command attempt to write to dotfile
resource: agentmemory://observation/obs_mtfukf5l_6b7cc1d5a021
tags: ["security scan", "dotfile overwrite", "command redirection", "error"]
timestamp: 2026-08-30T13:30:31.732816+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260830_083003
importance: 5
confidence: 1
---
# Summary

The attempt to record the last run timestamp into a dotfile was blocked by the security engine. The system prevents potential shell configuration overwrites caused by automated commands.

## Facts
- Command: `date -u +%Y-%m-%dT%H:%M:%SZ > ~/.hermes/email-triage-lastrun.txt`
- Reason: Security scan flagged [HIGH] Dotfile overwrite detected
- Security policy prevents redirecting output to dotfiles in the home directory during automated/cron execution

## Concepts
- security scan
- dotfile overwrite
- command redirection

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
