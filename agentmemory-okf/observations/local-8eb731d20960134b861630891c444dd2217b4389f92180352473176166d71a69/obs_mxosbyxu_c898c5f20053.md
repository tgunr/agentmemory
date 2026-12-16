---
type: CommandRun
title: Deploy designs-index.php to remote server
description: Automated file deployment via SSH/SCP
resource: agentmemory://observation/obs_mxosbyxu_c898c5f20053
tags: ["remote deployment", "file integrity verification", "SSH/SCP", "PHP linting", "backup rotation", "commandrun"]
timestamp: 2026-12-15T14:16:43.170169+00:00
source: agentmemory
session_id: local-8eb731d20960134b861630891c444dd2217b4389f92180352473176166d71a69
importance: 6
confidence: 1
---
# Summary

The user successfully deployed a modified PHP file to a remote production server. The process included creating backups, verifying file integrity via SHA256, performing a syntax check (php -l), and ensuring correct file permissions/ownership.

## Facts
- Local file: live/designs-index.php (SHA256: e0cecc23166ffaac5a80eaf0d72556ed188e3a0aa48cd30fc69836b69fd41d04)
- Remote destination: root@10.1.2.1:/alpha/sites/cc/designs/index.php
- Backup strategy: Creates timestamped backups in /tmp/ on remote host before overwriting
- Deployment steps: checksum local file, backup remote file, SCP new file to /tmp, install with chmod 644 and ownership davec:davec, run php -l lint check
- Verification: Remote SHA256 and stat match the local file after deployment

## Concepts
- remote deployment
- file integrity verification
- SSH/SCP
- PHP linting
- backup rotation

## Files
- `live/designs-index.php`
- `/alpha/sites/cc/designs/index.php`

_Importance: 6 · Confidence: 1_
