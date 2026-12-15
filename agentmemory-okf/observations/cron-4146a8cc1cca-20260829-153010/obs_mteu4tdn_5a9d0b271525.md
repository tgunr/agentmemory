---
type: Error
title: Command blocked by security scan
description: Attempted to write timestamp to a dotfile
resource: agentmemory://observation/obs_mteu4tdn_5a9d0b271525
tags: ["security scan", "dotfile overwrite", "command redirection", "error"]
timestamp: 2026-08-29T20:30:37.496111+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_153010
importance: 5
confidence: 1
---
# Summary

The attempt to log the last run time to a dotfile was intercepted by a security scanner. The system prevents dotfile overwrites to mitigate risks associated with automated cron jobs.

## Facts
- Command: `date -u +%Y-%m-%dT%H:%M:%SZ > ~/.hermes/email-triage-lastrun.txt`
- Error: BLOCKED: Security scan — [HIGH] Dotfile overwrite detected
- Reason: Redirection to a dotfile in the home directory is flagged as high risk for potential shell configuration overwrite

## Concepts
- security scan
- dotfile overwrite
- command redirection

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
