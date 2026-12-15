---
type: CommandRun
title: Diagnostic inspection of hung Nextcloud cron process
description: Remote SSH command to analyze PHP process, MySQL state, and strace
resource: agentmemory://observation/obs_mvqj01e5_1e429560ce8e
tags: ["PHP cron job", "MySQL processlist", "strace debugging", "Nextcloud filecache", "database schema filling", "commandrun"]
timestamp: 2026-10-27T10:11:37.609940+00:00
source: agentmemory
session_id: 20261021_093202_8d0edd
importance: 6
confidence: 1
---
# Summary

The user executed a diagnostic script via SSH to investigate a potentially hung Nextcloud cron job. The results indicate the PHP process is stuck in a loop of network I/O, likely waiting on or executing database operations related to `oc_filecache`, while one MySQL thread is busy filling a schema table.

## Facts
- PHP process PID 2626664 (/usr/bin/php8.4 -f /var/www/nextcloud/cron.php) has been running for 2791 seconds.
- MySQL processlist shows a thread (id 67229) in 'Filling schema table' state.
- Other active MySQL queries include UPDATE on `oc_jobs` and DELETE from `oc_filecache`.
- strace reveals the hung process is engaged in repeated network I/O (recvfrom/sendto) involving SELECT and DELETE queries on `oc_filecache`.
- SQL queries for `oc_jobs` and `oc_taskprocessing_tasks` failed due to unknown columns 'last_result' and 'error' respectively.

## Concepts
- PHP cron job
- MySQL processlist
- strace debugging
- Nextcloud filecache
- database schema filling

## Files
- `/var/www/nextcloud/cron.php`

_Importance: 6 · Confidence: 1_
