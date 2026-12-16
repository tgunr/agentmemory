---
type: CommandRun
title: Retrieve hermes.polymicro.net Apache vhost configuration
description: Inspecting SSL and proxy settings via SSH
resource: agentmemory://observation/obs_msfzc6mi_1c9dd0ab8b90
tags: ["Apache Reverse Proxy", "WebSocket proxying", "Let's Encrypt SSL", "mod_proxy", "vhost configuration", "commandrun"]
timestamp: 2026-08-05T11:04:23.174741+00:00
source: agentmemory
session_id: 20260805_055554_5fae0e
importance: 5
confidence: 1
---
# Summary

The command retrieved the full Apache virtual host configuration for hermes.polymicro.net from the remote pve.root host. This reveals the proxy architecture, including WebSocket tunneling and the internal target IP 10.1.2.7.

## Facts
- Vhost redirects HTTP (port 80) to HTTPS (port 443)
- Reverse proxy targets http://10.1.2.7:8787/
- WebSocket support is configured via RewriteRules to ws://10.1.2.7:8787
- SSL certificates managed by Let's Encrypt
- ProxyTimeout and TimeOut are set to 300 seconds

## Concepts
- Apache Reverse Proxy
- WebSocket proxying
- Let's Encrypt SSL
- mod_proxy
- vhost configuration

## Files
- `/etc/apache2/sites-available/hermes.polymicro.net.conf`

_Importance: 5 · Confidence: 1_
