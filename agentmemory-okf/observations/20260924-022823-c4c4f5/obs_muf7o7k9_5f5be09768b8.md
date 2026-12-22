---
type: CommandRun
title: Diagnosed hermes.polymicro.net HTTPS failure and empty local backend
description: Post-tool-call terminal diagnostics on public endpoint, local backend, and PVE Apache vhost
resource: agentmemory://observation/obs_muf7o7k9_5f5be09768b8
tags: ["Apache reverse proxy", "SSL/TLS termination", "WebSocket proxying", "abortive shutdown", "commandrun"]
timestamp: 2026-09-24T07:29:19.688142+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 6
confidence: 1
---
# Summary

Ran connectivity diagnostics against hermes.polymicro.net and its local backend. Public HTTP returns 404, HTTPS fails with SSL syscall errors, and the local backend on port 8787 returns an empty body. The Apache reverse-proxy config on the PVE host forwards to 10.1.2.7:8787, and error logs show repeated abortive SSL shutdowns from a single client IP, suggesting the backend may not be responding or the TLS termination is misconfigured.

## Facts
- HTTP to hermes.polymicro.net returns 404 with no redirect URL
- HTTPS to hermes.polymicro.net fails with LibreSSL SSL_ERROR_SYSCALL (exit code 35)
- Local backend at 127.0.0.1:8787 returns empty body
- Apache vhost hermes.polymicro.net.conf proxies to 10.1.2.7:8787 with WebSocket rewrite rules and X-Forwarded headers
- Apache error log shows repeated AH01998 abortive shutdowns from client 146.75.164.228 on port 443
- Command was flagged HIGH for plain HTTP URL but auto-approved

## Concepts
- Apache reverse proxy
- SSL/TLS termination
- WebSocket proxying
- abortive shutdown

## Files
- `/etc/apache2/sites-available/hermes.polymicro.net.conf`
- `/var/log/apache2/*hermes*-error.log`

_Importance: 6 · Confidence: 1_
