---
type: CommandRun
title: SSH probe of Asterisk recording DB on remote host
description: Diagnostic of callrecording settings on 192.168.88.230
resource: agentmemory://observation/obs_mw0qdhlf_03b10a01ac23
tags: ["Asterisk database", "FreePBX callrecording module", "dialplan recording mode", "MySQL asterisk database", "commandrun"]
timestamp: 2026-11-03T13:35:44.205978+00:00
source: agentmemory
session_id: local-6e9812324396b2091d17e9810b88c985c73260ca4c7357481846e1475ddcc7c9
importance: 5
confidence: 1
---
# Summary

An SSH-based diagnostic probed the Asterisk database and callrecording module on host 192.168.88.230. The database put/get commands failed with usage errors, likely due to shell quoting, while grep of functions.inc.php confirmed recording mode keys are read via ${DB(AMPUSER/.../recording/in|out/...)} and the MySQL callrecording_module table contains a DID always-record entry for 7269991835.

## Facts
- SSH connection to root@192.168.88.230 executed Asterisk CLI and MySQL queries
- asterisk -rx "database put AMPUSER/100/recording/in/external yes" returned usage error (invalid syntax)
- asterisk -rx "database get AMPUSER/100/recording/in/external" returned usage error
- /var/www/html/admin/modules/callrecording/functions.inc.php references recording keys at lines 235, 265, 287, 288, 290, 372 via DB(AMPUSER/.../recording/in|out/...)
- MySQL asterisk.callrecording_module row: 7269991835 yes DID always record
- exit_code 0

## Concepts
- Asterisk database
- FreePBX callrecording module
- dialplan recording mode
- MySQL asterisk database

## Files
- `/var/www/html/admin/modules/callrecording/functions.inc.php`

_Importance: 5 · Confidence: 1_
