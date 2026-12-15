---
type: Error
title: Command blocked by security scan
description: Attempted to write timestamp to dotfile in home directory
resource: agentmemory://observation/obs_mtpriita_b1f080f30727
tags: ["dotfile overwrite", "security scan", "command redirection", "error"]
timestamp: 2026-09-06T12:02:46.070891+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_070040
importance: 4
confidence: 1
---
# Summary

The execution of a shell command intended to update a timestamp file in the ~/.hermes directory was blocked by a security scan. The scanner flagged the redirection to a dotfile in the home directory as a potential security risk.

## Facts
- Command: date -u +\"%Y-%m-%dT%H:%M:%SZ\" > ~/.hermes/email-triage-lastrun.txt && cat ~/.hermes/email-triage-lastrun.txt
- Security tool detected a dotfile overwrite pattern (tirith:dotfile_overwrite)
- The command was halted for manual approval due to potential risk of overwriting shell configurations

## Concepts
- dotfile overwrite
- security scan
- command redirection

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 4 · Confidence: 1_
