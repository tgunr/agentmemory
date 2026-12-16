---
type: CommandRun
title: Deploy forgot-password.php to remote server
description: File transfer and permission configuration via SSH/SCP
resource: agentmemory://observation/obs_mxotam36_f201d0918b52
tags: ["file deployment", "scp", "ssh permissions", "md5 checksum", "php linting", "commandrun"]
timestamp: 2026-12-15T14:43:39.474480+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 5
confidence: 1
---
# Summary

The command transferred the forgot-password.php script to the remote server, updated its ownership and permissions, and verified integrity via MD5 and syntax linting. The deployment was successful with no syntax errors.

## Facts
- Source file: admin/forgot-password.php
- Destination: root@10.1.2.1:/alpha/sites/cc/admin/forgot-password.php
- Permissions set to 644 and ownership to www-data:www-data
- MD5 checksum verified as 569e2f50d91327115d6210c8152df760
- PHP syntax check (php -l) passed successfully

## Concepts
- file deployment
- scp
- ssh permissions
- md5 checksum
- php linting

## Files
- `admin/forgot-password.php`

_Importance: 5 · Confidence: 1_
