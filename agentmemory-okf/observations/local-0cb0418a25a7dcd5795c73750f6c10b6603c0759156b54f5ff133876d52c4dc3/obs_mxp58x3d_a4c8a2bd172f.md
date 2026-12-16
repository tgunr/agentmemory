---
type: CommandRun
title: Remote Nextcloud Database Backup
description: Executing mysqldump via SSH on remote host 10.1.2.1
resource: agentmemory://observation/obs_mxp58x3d_a4c8a2bd172f
tags: ["mysqldump", "SSH remote command execution", "database backup", "Nextcloud", "commandrun"]
timestamp: 2026-12-15T20:18:15.817672+00:00
source: agentmemory
session_id: local-0cb0418a25a7dcd5795c73750f6c10b6603c0759156b54f5ff133876d52c4dc3
importance: 5
confidence: 1
---
# Summary

Performed a remote database dump of the Nextcloud instance via SSH. The backup was compressed with gzip and stored in the /root/nc-backup directory. Verified the existence and size of recent backup files.

## Facts
- Database user: nextcloud
- Backup destination: /root/nc-backup/
- Latest backup: nextcloud-db-20261215-1415.sql.gz (123M)
- Command uses --single-transaction and --quick for consistent, efficient dumping

## Concepts
- mysqldump
- SSH remote command execution
- database backup
- Nextcloud

## Files
- `/root/nc-backup/nextcloud-db-20261215-1415.sql.gz`

_Importance: 5 · Confidence: 1_
