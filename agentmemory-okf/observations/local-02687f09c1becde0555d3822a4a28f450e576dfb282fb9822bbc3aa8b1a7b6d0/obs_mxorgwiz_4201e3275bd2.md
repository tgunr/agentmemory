---
type: CommandRun
title: Inspect cc-admin configuration and audit logs
description: Remote inspection of token state and authentication activity via SSH
resource: agentmemory://observation/obs_mxorgwiz_4201e3275bd2
tags: ["authentication audit logs", "rate limiting", "token reset mechanism", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-15T13:52:33.707861+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 5
confidence: 1
---
# Summary

The command executed a series of remote checks on the cc-admin site via SSH to audit recent authentication attempts and configuration state. The logs suggest a sequence of successful logins followed by suspicious password recovery attempts from the same IP.

## Facts
- reset-tokens.json is empty (version 1, no tokens).
- reset-throttle.json shows rate limiting for 'forgot-ip', 'forgot-email', and 'reset-ip'.
- Audit logs show multiple successful admin logins from 192.168.88.1, followed by a failed login attempt and subsequent 'forgot-password' attempts with an unknown email and an invalid token.
- README.md exists in /alpha/sites/cc-admin/ with permissions -rw-rw---- owned by davec:www-data.

## Concepts
- authentication audit logs
- rate limiting
- token reset mechanism
- SSH remote command execution

## Files
- `/alpha/sites/cc-admin/reset-tokens.json`
- `/alpha/sites/cc-admin/reset-throttle.json`
- `/alpha/sites/cc-admin/audit.log`
- `/alpha/sites/cc-admin/README.md`

_Importance: 5 · Confidence: 1_
