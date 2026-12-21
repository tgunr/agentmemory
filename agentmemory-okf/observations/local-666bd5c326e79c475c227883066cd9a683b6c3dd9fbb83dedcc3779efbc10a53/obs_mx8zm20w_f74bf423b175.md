---
type: CommandRun
title: SSH command locates apple-all reverse proxy in Apache config
description: Remote host 10.1.2.1 searched for apple-all across web server configs
resource: agentmemory://observation/obs_mx8zm20w_f74bf423b175
tags: ["SSH remote command execution", "Apache reverse proxy ProxyPass", "nginx site configuration", "commandrun"]
timestamp: 2026-12-04T12:56:12.224375+00:00
source: agentmemory
session_id: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53
importance: 5
confidence: 1
---
# Summary

A remote SSH command searched 10.1.2.1 for "apple-all" reverse proxy configuration across nginx, apache2, and lighttpd. It found an Apache SSL virtual host proxying /apple-all/ to http://127.0.0.1:8443/apple-all/ with retry=0 and timeout=60, while nginx directories were empty, resulting in exit code 2.

## Facts
- Executed ssh root@10.1.2.1 grep for "apple-all" in /etc/nginx, /etc/apache2, /etc/lighttpd with 120s timeout
- Duration 971ms, exit code 2, status error
- Found /etc/apache2/sites-available/000-default-le-ssl.conf line 73: ProxyPass /apple-all/ http://127.0.0.1:8443/apple-all/ retry=0 timeout=60
- Found line 74: ProxyPassReverse /apple-all/ http://127.0.0.1:8443/apple-all/
- ls /etc/nginx/sites-enabled and /etc/nginx/conf.d returned empty (no nginx sites configured)
- Tool call ID: call_b06056a0d88eb783a0da98ef; Task ID: local-666bd5c326e79c475c227883066cd9a683b6c3dd9fbb83dedcc3779efbc10a53

## Concepts
- SSH remote command execution
- Apache reverse proxy ProxyPass
- nginx site configuration

## Files
- `/etc/apache2/sites-available/000-default-le-ssl.conf`

_Importance: 5 · Confidence: 1_
