---
type: Error
title: Terminal command blocked by security scan
description: Attempted to write timestamp to a dotfile in home directory
resource: agentmemory://observation/obs_mtev7ghw_f731375e5283
tags: ["security scan", "dotfile overwrite", "cron job security", "error"]
timestamp: 2026-08-29T21:00:40.386136+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_160011
importance: 5
confidence: 1
---
# Summary

The attempt to record the last run time of the email triage process to a dotfile in the user's home directory was blocked by the security policy. The system prevents dotfile overwrites to avoid accidental shell configuration corruption during automated tasks.

## Facts
- Command: date -u +%Y-%m-%dT%H:%M:%SZ > ~/.hermes/email-triage-lastrun.txt
- Error: BLOCKED: Security scan — [HIGH] Dotfile overwrite detected
- Reason: Redirecting output to a dotfile in the home directory is flagged as a security risk for cron jobs

## Concepts
- security scan
- dotfile overwrite
- cron job security

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
