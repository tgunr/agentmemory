---
type: Error
title: Command blocked by security scan
description: Attempted to write timestamp to a dotfile in home directory
resource: agentmemory://observation/obs_mtfccn81_52ece92a40c6
tags: ["security scan", "dotfile overwrite", "file redirection security", "error"]
timestamp: 2026-08-30T05:00:35.852729+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260830_000001
importance: 5
confidence: 1
---
# Summary

The attempt to log the last run time of the email triage process was blocked by the security engine. The system prevents automatic redirection of output to hidden files (dotfiles) in the home directory to mitigate risk of configuration overwriting.

## Facts
- Command: date -u +%Y-%m-%dT%H:%M:%SZ > ~/.hermes/email-triage-lastrun.txt
- Security error: BLOCKED: Security scan — [HIGH] Dotfile overwrite detected
- Reason: Redirecting output to a dotfile in the home directory is flagged as a risk for overwriting shell configurations
- Suggested fix: Use an alternative approach or set approvals.cron_mode: approve in config.yaml

## Concepts
- security scan
- dotfile overwrite
- file redirection security

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
