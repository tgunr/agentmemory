---
type: CommandRun
title: Inspect .htaccess for CC_PUBLIC_BASE_URL
description: Remote command via SSH to check environment configuration
resource: agentmemory://observation/obs_mxot8l8c_5ac688b65df1
tags: ["Apache configuration", ".htaccess", "environment variables", "SSH remote execution", "commandrun"]
timestamp: 2026-12-15T14:42:05.052830+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 5
confidence: 1
---
# Summary

An SSH command was executed to back up and search the .htaccess file for the CC_PUBLIC_BASE_URL configuration. The search confirmed the variable is defined on line 34, controlling the absolute origin for emailed links.

## Facts
- Target host: 10.1.2.1
- File path: /alpha/sites/cc/.htaccess
- CC_PUBLIC_BASE_URL is currently set to https://carltoncrafted.com
- The .htaccess file was backed up to /tmp before inspection

## Concepts
- Apache configuration
- .htaccess
- environment variables
- SSH remote execution

## Files
- `/alpha/sites/cc/.htaccess`

_Importance: 5 · Confidence: 1_
