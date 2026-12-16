---
type: CommandRun
title: Check PHP Opcache Configuration
description: SSH command to inspect Opcache settings on remote server
resource: agentmemory://observation/obs_mxouggg6_0195208fadb0
tags: ["PHP Opcache", "opcache.revalidate_freq", "opcache.validate_timestamps", "PHP configuration", "commandrun"]
timestamp: 2026-12-15T15:16:11.718477+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 4
confidence: 1
---
# Summary

The user executed a remote SSH command to retrieve PHP Opcache configuration via php -i. This confirms the current caching and timestamp validation behavior on the target server (10.1.2.1).

## Facts
- opcache.enable is On
- opcache.enable_cli is On
- opcache.revalidate_freq is 60
- opcache.validate_timestamps is On
- opcache.enable_file_override is Off

## Concepts
- PHP Opcache
- opcache.revalidate_freq
- opcache.validate_timestamps
- PHP configuration

## Files
- `10.1.2.1`

_Importance: 4 · Confidence: 1_
