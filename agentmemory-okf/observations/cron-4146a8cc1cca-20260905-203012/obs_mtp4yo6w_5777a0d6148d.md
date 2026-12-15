---
type: Error
title: Command blocked by security scan
description: Attempted dotfile overwrite in terminal
resource: agentmemory://observation/obs_mtp4yo6w_5777a0d6148d
tags: ["dotfile overwrite", "security scanning", "shell redirection", "error"]
timestamp: 2026-09-06T01:31:28.370674+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_203012
importance: 4
confidence: 1
---
# Summary

The attempt to write the current UTC timestamp to a file in the .hermes directory was intercepted by a security scan. The system flagged the redirection as a potential dotfile overwrite risk.

## Facts
- Command: date -u +\"%Y-%m-%dT%H:%M:%SZ\" > ~/.hermes/email-triage-lastrun.txt && cat ~/.hermes/email-triage-lastrun.txt
- Security engine flagged pattern 'tirith:dotfile_overwrite'
- Exit code: -1 (blocked)

## Concepts
- dotfile overwrite
- security scanning
- shell redirection

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 4 · Confidence: 1_
