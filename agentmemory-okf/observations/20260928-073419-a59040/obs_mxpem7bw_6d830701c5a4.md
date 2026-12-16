---
type: CommandRun
title: Run Nextcloud app integrity check
description: Executing integrity check via SSH on pve.root
resource: agentmemory://observation/obs_mxpem7bw_6d830701c5a4
tags: ["Nextcloud integrity check", "php occ", "app integrity", "SSH remote command", "commandrun"]
timestamp: 2026-12-16T00:40:32.156893+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The system performed a remote integrity check on all enabled Nextcloud applications to identify file mismatches or corruption. No integrity issues were detected, as the command returned no error strings.

## Facts
- Command iterates through all enabled Nextcloud apps using 'php occ app:list'.
- For each app, it runs 'php occ integrity:check-app'.
- The check looks for keywords: INVALID, EXCEPTION, mismatch, extra file, or modified.
- The command was executed via SSH on 'pve.root' targeting '/var/www/nextcloud'.
- The command returned an empty output with exit code 0.

## Concepts
- Nextcloud integrity check
- php occ
- app integrity
- SSH remote command

## Files
- `/var/www/nextcloud`

_Importance: 5 · Confidence: 1_
