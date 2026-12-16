---
type: CommandRun
title: Provision site directories via SSH
description: Remote directory creation and permission configuration
resource: agentmemory://observation/obs_mxomwmy7_bdc8ce915452
tags: ["SSH remote execution", "Linux file permissions", "setgid bit", "directory provisioning", "commandrun"]
timestamp: 2026-12-15T11:44:49.711673+00:00
source: agentmemory
session_id: local-cc0f5ea17242bae046308b8f1ebf846babf1841ee67f8fb33de00f140da6503a
importance: 5
confidence: 1
---
# Summary

The user executed a remote SSH command to initialize the directory structure for the cc and cc-admin sites. This ensures correct ownership and setgid permissions for web server access.

## Facts
- Created directories /alpha/sites/cc/admin and /alpha/sites/cc-admin on host 10.1.2.1
- Set ownership to www-data:www-data for both directories
- Applied permissions 2775 (setgid, rwxrwxr-x) to /alpha/sites/cc/admin
- Applied permissions 2770 (setgid, rwxrwx---) to /alpha/sites/cc-admin

## Concepts
- SSH remote execution
- Linux file permissions
- setgid bit
- directory provisioning

## Files
- `/alpha/sites/cc/admin`
- `/alpha/sites/cc-admin`

_Importance: 5 · Confidence: 1_
