---
type: Error
title: execute_code execution blocked
description: Security violation in unattended session
resource: agentmemory://observation/obs_mxoy5k43_a7622c5875ff
tags: ["security policy enforcement", "unattended session restrictions", "IMAP authentication", "credential extraction", "error"]
timestamp: 2026-12-15T16:59:41.715942+00:00
source: agentmemory
session_id: local-74a7dae11ccc5ee68264003ba16da7e4f3501f489c46c6c8514d79f6d8d5f1f1
importance: 8
confidence: 1
---
# Summary

The system blocked an attempt to execute a Python script via 'execute_code' that was trying to perform IMAP operations using credentials from ~/.msmtprc. The block occurred because the execution was triggered in an unattended session which violates security constraints for arbitrary code execution.

## Facts
- Tool 'execute_code' was blocked by security policy.
- Attempted code was an IMAP script designed to extract credentials from .msmtprc and search Gmail mailboxes.
- Error reason: single-query mode (-q) started by Hermes turn without user approval for arbitrary local Python execution.

## Concepts
- security policy enforcement
- unattended session restrictions
- IMAP authentication
- credential extraction

## Files
- `~/.msmtprc`
- `/tmp/imapcheck.py`

_Importance: 8 · Confidence: 1_
