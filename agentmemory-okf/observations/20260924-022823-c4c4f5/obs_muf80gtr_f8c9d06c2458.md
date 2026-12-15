---
type: file_write
title: Create Certbot renewal fix script
description: Automating transition from standalone to apache authenticator for hermes.polymicro.net
resource: agentmemory://observation/obs_muf80gtr_f8c9d06c2458
tags: ["certbot renewal", "apache authenticator", "bash automation", "ssl certificate management", "file_write"]
timestamp: 2026-09-24T07:38:51.564317+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 5
confidence: 1
---
# Summary

A bash script was created to fix a Certbot renewal issue by switching the authentication and installation method from standalone to apache. This ensures consistency with other working certificates on the system.

## Facts
- Script targets /etc/letsencrypt/renewal/hermes.polymicro.net.conf
- Changes authenticator from 'standalone' to 'apache'
- Adds 'installer = apache' if not already present
- Includes a backup mechanism using timestamped .bak files
- Performs a dry-run renewal to verify the fix

## Concepts
- certbot renewal
- apache authenticator
- bash automation
- ssl certificate management

## Files
- `/tmp/fix-certbot.sh`

_Importance: 5 · Confidence: 1_
