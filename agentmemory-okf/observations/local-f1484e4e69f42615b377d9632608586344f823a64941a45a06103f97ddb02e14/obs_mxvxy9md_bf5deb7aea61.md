---
type: CommandRun
title: Check agentmemory services and hermes Apache vhost on 10.1.2.1
description: Both agentmemory systemd units disabled/inactive; TLS vhost proxies to Hermes gateway
resource: agentmemory://observation/obs_mxvxy9md_bf5deb7aea61
tags: ["systemd service status", "Apache reverse proxy", "TLS vhost", "LAN access control", "commandrun"]
timestamp: 2026-12-20T14:28:24.756340+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Inspected the 10.1.2.1 host: both agentmemory systemd services are disabled and inactive despite being configured, while the Apache TLS reverse proxy for hermes.polymicro.net is active and locked to trusted LAN subnets, forwarding to the local Hermes gateway on port 9120.

## Facts
- agentmemory and agentmemory-proxy systemd units are both disabled and inactive on 10.1.2.1
- agentmemory service runs /root/ai/agentmemory/dist/cli.mjs with data dir /alpha/data/agentmemory on port 3111
- agentmemory uses OpenAI-compatible backend at localhost:8081 with model kilo-auto/balanced, embedding mxbai-embed-large (1024 dims)
- Apache vhost hermes.polymicro.net redirects HTTP to HTTPS and proxies to 127.0.0.1:9120 (Hermes gateway webapp)
- Access restricted to LAN subnets 127.0.0.1, 192.168.88.0/24, 10.1.1.0/24, 10.1.2.0/24, 10.1.3.0/24
- Let's Encrypt cert CN=hermes.polymicro.net with SAN DNS:hermes.polymicro.net

## Concepts
- systemd service status
- Apache reverse proxy
- TLS vhost
- LAN access control

## Files
- `/etc/systemd/system/agentmemory.service`
- `/etc/apache2/sites-enabled/hermes.polymicro.net.conf`

_Importance: 5 · Confidence: 1_
