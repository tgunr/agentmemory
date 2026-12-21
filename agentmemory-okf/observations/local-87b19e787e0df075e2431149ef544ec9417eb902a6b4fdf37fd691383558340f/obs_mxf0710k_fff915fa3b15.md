---
type: CommandRun
title: SSH grep discovers Apache vhost config for carltoncrafted.com
description: Ran remote grep on root@10.1.2.1 for DocumentRoot/ServerName matching carlton|cc
resource: agentmemory://observation/obs_mxf0710k_fff915fa3b15
tags: ["Apache virtual host configuration", "DocumentRoot / ServerName directives", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-08T17:59:07.748955+00:00
source: agentmemory
session_id: local-87b19e787e0df075e2431149ef544ec9417eb902a6b4fdf37fd691383558340f
importance: 3
confidence: 1
---
# Summary

A terminal command was run over SSH to inspect Apache2 site configurations on the remote host. It located the active SSL vhost for carltoncrafted.com pointing to DocumentRoot /alpha/sites/cc, plus a dated backup file containing the same directives. This confirms the web root and domain mapping for the carltoncrafted.com site.

## Facts
- Executed SSH command on root@10.1.2.1 with ConnectTimeout=8 and 60s timeout
- Found /etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf: ServerName carltoncrafted.com, DocumentRoot /alpha/sites/cc
- Found backup file carltoncrafted.com-le-ssl.conf.bak-20261204-065107 with identical ServerName and DocumentRoot values
- Command exit code 0, no error, duration 1472ms

## Concepts
- Apache virtual host configuration
- DocumentRoot / ServerName directives
- SSH remote command execution

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf.bak-20261204-065107`

_Importance: 3 · Confidence: 1_
