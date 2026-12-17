---
type: CommandRun
title: Inspect Apache configuration and logs for docmost.polymicro.net
description: Remote inspection via SSH on pve.local
resource: agentmemory://observation/obs_mvzht76k_0494df5619ed
tags: ["Apache reverse proxy", "ProxyPass", "Let's Encrypt", "SSH remote command execution", "commandrun"]
timestamp: 2026-11-02T16:48:14.486296+00:00
source: agentmemory
session_id: 20261029_010915_e2b06b
importance: 4
confidence: 1
---
# Summary

The command remotely inspected the Apache site configuration, enabled status, and recent access/error logs for the docmost service. It confirmed the reverse proxy is correctly routing to port 4000 and that the service is responding to health checks.

## Facts
- Apache configuration uses ProxyPass to forward traffic to http://localhost:4000/
- Site is enabled via symlink from sites-available to sites-enabled
- Recent access logs show successful 200 OK responses for /api/health and / via curl
- SSL certificates exist in /etc/letsencrypt/live for various subdomains including docmost.polymicro.net

## Concepts
- Apache reverse proxy
- ProxyPass
- Let's Encrypt
- SSH remote command execution

## Files
- `/etc/apache2/sites-available/docmost.polymicro.net.conf`
- `/etc/apache2/sites-enabled/docmost.polymicro.net.conf`
- `/var/log/apache2/docmost.polymicro.net-access.log`
- `/var/log/apache2/docmost.polymicro.net-error.log`
- `/etc/letsencrypt/live`

_Importance: 4 · Confidence: 1_
