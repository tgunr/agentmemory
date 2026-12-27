---
type: CommandRun
title: Apache SSL vhost config backed up and inspected remotely
description: SSH command to davec@10.1.2.1 copied the enabled vhost to /tmp and grepped its key directives
resource: agentmemory://observation/obs_mtr52uc7_aa62f0925c0d
tags: ["Apache SSL virtual host", "Let's Encrypt Apache configuration", "SSH remote command", "configuration backup", "commandrun"]
timestamp: 2026-09-07T11:10:15.304339+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 4
confidence: 1
---
# Summary

An SSH command to the remote host backed up the enabled Apache SSL vhost configuration to /tmp and inspected its virtual host and server identity settings. This establishes the current SSL vhost name, alias, and SSL include for future Apache changes.

## Facts
- Backup command succeeded and printed "backup made".
- The Apache config contains a VirtualHost on port 443.
- ServerName is pve.polymicro.net and ServerAlias is polymicro.net.
- It includes /etc/letsencrypt/options-ssl-apache.conf.
- No ProxyPass directive appeared in the grep results; a self-Include line at line 11 is commented out.
- The command exited 0 and was auto-approved because copying a file into a system config path was flagged.

## Concepts
- Apache SSL virtual host
- Let's Encrypt Apache configuration
- SSH remote command
- configuration backup

## Files
- `/etc/apache2/sites-enabled/000-default-le-ssl.conf`
- `/tmp/000-default-le-ssl.conf.bak`

_Importance: 4 · Confidence: 1_
