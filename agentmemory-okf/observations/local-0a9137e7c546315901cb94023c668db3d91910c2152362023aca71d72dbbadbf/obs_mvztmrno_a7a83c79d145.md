---
type: discovery
title: FreePBX exception "Unknown day '1'" in UpdateManager crontab update
description: Scanned /tmp/voipboot/wiz.html for error strings and found a PHP stacktrace
resource: agentmemory://observation/obs_mvztmrno_a7a83c79d145
tags: ["FreePBX", "UpdateManager", "crontab", "PHP exception stacktrace", "VoIP bootstrap", "VoIP 启动", "discovery"]
timestamp: 2026-11-02T22:19:09.823402+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 6
confidence: 1
---
# Summary

A Python one-liner scanned the saved wizard page /tmp/voipboot/wiz.html for "thrown with message", "Exception", and "error" patterns. It revealed that the FreePBX bootstrap wizard failed with a PHP exception "Unknown day '1'" raised in UpdateManager::updateCrontab (UpdateManager.php:213). This points to a malformed day value in the cron schedule handling within the FreePBX installation step of the VoIP bootstrap.

## Facts
- wiz.html contains "thrown with message \"Unknown day '1'\"" from a PHP exception
- Exception originates in FreePBX\Builtin\UpdateManager:updateCrontab at /var/www/html/admin/libraries/Builtin/UpdateManager.php line 213
- Stack frames shown: #5 Exception in ...UpdateManager.php:213, #4 FreePBX\Builtin\UpdateManager:updateCrontab in ...UpdateManager.php
- Third match was only generic CSS from an "error body" page style, not a real error
- Command exited with exit_code 0

## Concepts
- FreePBX
- UpdateManager
- crontab
- PHP exception stacktrace
- VoIP bootstrap
- VoIP 启动

## Files
- `/tmp/voipboot/wiz.html`
- `/var/www/html/admin/libraries/Builtin/UpdateManager.php`

_Importance: 6 · Confidence: 1_
