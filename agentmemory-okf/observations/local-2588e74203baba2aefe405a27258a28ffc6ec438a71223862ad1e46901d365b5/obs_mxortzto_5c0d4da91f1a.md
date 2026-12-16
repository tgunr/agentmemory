---
type: FileRead
title: Read authentication library code
description: Inspecting auth-lib.php via SSH
resource: agentmemory://observation/obs_mxortzto_5c0d4da91f1a
tags: ["PHP authentication", "Audit logging", "File locking (flock)", "JSON token storage", "PII hashing", "fileread"]
timestamp: 2026-12-15T14:02:44.508025+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

The user executed a remote SSH command to extract specific line ranges from the authentication library. This reveals the core implementation of user lookup, input parsing, auditing, and token storage mechanisms.

## Facts
- File path: /alpha/sites/cc/auth/auth-lib.php
- Function cc_auth_find_user_by_email performs email-based user lookup
- Function cc_auth_read_input handles both JSON and form-encoded POST data
- Function cc_auth_audit logs events to a file in the CC_AUTH_DATA_DIR
- Audit logs use hashed emails (sha256 prefix 'sha=') for privacy
- Token storage is managed in a JSON file with exclusive file locking (flock)

## Concepts
- PHP authentication
- Audit logging
- File locking (flock)
- JSON token storage
- PII hashing

## Files
- `/alpha/sites/cc/auth/auth-lib.php`

_Importance: 5 · Confidence: 1_
