---
type: discovery
title: Apache SSL vhost config for polymicro.net on 10.1.2.1
description: Single SSL vhost serves both pve.polymicro.net and polymicro.net with redirect
resource: agentmemory://observation/obs_mtr4wobt_5fa64c1be045
tags: ["Apache virtual host", "Let's Encrypt SSL certificate", "mod_rewrite redirect", "SSL certificate mismatch", "discovery"]
timestamp: 2026-09-07T11:05:27.576340+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

Inspected Apache virtual host configuration on the remote server. Only an SSL vhost is enabled, serving pve.polymicro.net with polymicro.net as an alias and redirecting the latter to the former. Notably, the TLS certificate is issued for carltoncreation.com rather than polymicro.net, which may indicate a cert mismatch or shared cert.

## Facts
- SSH target: davec@10.1.2.1
- SSL vhost file: /etc/apache2/sites-enabled/000-default-le-ssl.conf
- ServerName pve.polymicro.net; ServerAlias polymicro.net
- DocumentRoot /var/www/html
- RewriteEngine redirects polymicro.net host to https://pve.polymicro.net (301)
- SSL cert/key sourced from /etc/letsencrypt/live/carltoncreation.com/ (fullchain.pem, privkey.pem)
- Non-SSL vhost /etc/apache2/sites-enabled/000-default.conf does not exist; only 000-default-le-ssl.conf present

## Concepts
- Apache virtual host
- Let's Encrypt SSL certificate
- mod_rewrite redirect
- SSL certificate mismatch

## Files
- `/etc/apache2/sites-enabled/000-default-le-ssl.conf`

_Importance: 5 · Confidence: 1_
