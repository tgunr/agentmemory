---
type: discovery
title: Remote host 10.1.2.1 agentmemory services and ports
description: Inspected PID 2060078, systemd units, and listening sockets
resource: agentmemory://observation/obs_mxvxx8tb_3f14fe55a1f3
tags: ["agentmemory", "systemd services", "port mapping", "remote host inspection", "discovery"]
timestamp: 2026-12-20T14:27:37.054715+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

SSH inspection of 10.1.2.1 revealed the agentmemory worker (PID 2060078) running compose with namespace agentmemory-3111, three related systemd units, and listening sockets on 3111/3113 plus HTTPS on 443 via apache2. No caddy binary present. This maps the remote service topology for further debugging.

## Facts
- PID 2060078 (PPID 10387) running "iii:c:agentmemory-3111 compose --namespace agentmemory-3111 --up --file /home/davec/data/agentmemory/compose/worker-compose.yaml" started Sat Dec 19 16:48:05 2026
- systemd units present: agentmemory-proxy.service, agentmemory.service, agentmemory.service.backup
- Web servers installed: nginx (/usr/sbin/nginx), apache2 (/usr/sbin/apache2); caddy not found
- Port 3113 listened by MainThread (pid 2060666); port 3111 listened by http (pid 2060549); port 443 listened by apache2 (multiple pids)

## Concepts
- agentmemory
- systemd services
- port mapping
- remote host inspection

## Files
- `/home/davec/data/agentmemory/compose/worker-compose.yaml`

_Importance: 5 · Confidence: 1_
