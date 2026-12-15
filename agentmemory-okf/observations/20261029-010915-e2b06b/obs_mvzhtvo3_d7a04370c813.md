---
type: CommandRun
title: Deploy SSL certificate via Certbot
description: Remote execution on pve.local via SSH
resource: agentmemory://observation/obs_mvzhtvo3_d7a04370c813
tags: ["SSL/TLS certificate", "Certbot", "Apache HTTP Server", "Let's Encrypt", "HTTPS deployment", "commandrun"]
timestamp: 2026-11-02T16:48:46.220941+00:00
source: agentmemory
session_id: 20261029_010915_e2b06b
importance: 6
confidence: 1
---
# Summary

The command verified required Apache modules and used Certbot to obtain and install an SSL certificate for docmost.polymicro.net. The process successfully configured HTTPS and set up automatic certificate renewal.

## Facts
- Certbot is located at /usr/bin/certbot
- Apache modules enabled: headers_module, proxy_http_module, proxy_http2_module, rewrite_module, ssl_module
- SSL certificate successfully deployed for docmost.polymicro.net
- New Apache SSL configuration created at /etc/apache2/sites-available/docmost.polymicro.net-le-ssl.conf
- Automatic renewal scheduled by Certbot

## Concepts
- SSL/TLS certificate
- Certbot
- Apache HTTP Server
- Let's Encrypt
- HTTPS deployment

## Files
- `/etc/apache2/sites-available/docmost.polymicro.net-le-ssl.conf`

_Importance: 6 · Confidence: 1_
