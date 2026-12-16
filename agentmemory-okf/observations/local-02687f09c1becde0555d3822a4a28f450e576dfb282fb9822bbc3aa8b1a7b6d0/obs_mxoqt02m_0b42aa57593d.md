---
type: CommandRun
title: Remote PHP Configuration Audit
description: SSH command to inspect PHP session settings and directory permissions
resource: agentmemory://observation/obs_mxoqt02m_0b42aa57593d
tags: ["PHP session management", "open_basedir", "sticky bit permissions", "PHP configuration audit", "commandrun"]
timestamp: 2026-12-15T13:33:58.558129+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 5
confidence: 1
---
# Summary

The agent executed a complex remote SSH command to audit the PHP environment on host 10.1.2.1. The audit confirmed session handling configurations, directory permissions, and verified password hashing capability.

## Facts
- PHP module is loaded as a shared object (php_module (shared))
- session.save_handler is set to 'files'
- session.save_path is '/var/lib/php/sessions'
- open_basedir is not configured (no value)
- Directory permissions for /var/lib/php/sessions are drwx-wx-wt (sticky bit set)
- Session files exist in /var/lib/php/sessions with prefix 'ph_plt_'

## Concepts
- PHP session management
- open_basedir
- sticky bit permissions
- PHP configuration audit

## Files
- `/var/lib/php/sessions`

_Importance: 5 · Confidence: 1_
