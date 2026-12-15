---
type: Error
title: Command blocked by security scan
description: Terminal command attempted to write to a dotfile
resource: agentmemory://observation/obs_mtfrd68b_d07f38dd0e11
tags: ["security scan", "dotfile overwrite", "command redirection", "error"]
timestamp: 2026-08-30T12:00:54.728210+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260830_070017
importance: 5
confidence: 1
---
# Summary

The agent attempted to record the last run timestamp of the email triage process by redirecting output to a hidden file in the home directory. The security engine blocked this action to prevent potential shell configuration overwrites.

## Facts
- Command attempted to write the current UTC date to ~/.hermes/email-triage-lastrun.txt
- Security scanner blocked the execution due to high risk of dotfile overwrite
- The error suggests configuring approvals.cron_mode: approve in config.yaml for dangerous commands

## Concepts
- security scan
- dotfile overwrite
- command redirection

## Files
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
