---
type: CommandRun
title: Apache vhost inspection on remote host 10.1.2.1
description: SSH as davec to check polymicro.net vhosts, SSL, and listening ports
resource: agentmemory://observation/obs_mtr4w3au_45f19d928c5e
tags: ["Apache virtual host", "DocumentRoot", "ServerName", "mod_ssl", "Froxlor", "reverse proxy", "commandrun"]
timestamp: 2026-09-07T11:05:00.306720+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 4
confidence: 1
---
# Summary

Ran an SSH command on 10.1.2.1 to inventory Apache vhosts serving polymicro.net, determine whether configs are SSL/Froxlor-generated, look for an existing node.js proxy pattern (hermes), and list listeners on common ports. The output shows pve.polymicro.net and davec.polymicro.net vhosts, ports 80 and 443 in use, and no hermes proxy config present.

## Facts
- Connected via SSH to davec@10.1.2.1; command exit code 0
- /etc/apache2/sites-enabled/000-default-le-ssl.conf, pihole.conf, and pve.conf contain DocumentRoot /www/html
- 000-default-le-ssl.conf sets ServerName pve.polymicro.net; davec.conf sets ServerName davec.polymicro.net
- 000-default-le-ssl.conf begins with <IfModule mod_ssl.c> and <VirtualHost *:443>, indicating an SSL vhost
- /etc/apache2/sites-enabled/hermes.polymicro.net-le-ssl.conf was not found; no existing node proxy reference
- Ports 80 and 443 are listening per ss -tlnp

## Concepts
- Apache virtual host
- DocumentRoot
- ServerName
- mod_ssl
- Froxlor
- reverse proxy

## Files
- `/etc/apache2/sites-enabled/000-default-le-ssl.conf`
- `/etc/apache2/sites-enabled/pihole.conf`
- `/etc/apache2/sites-enabled/pve.conf`
- `/etc/apache2/sites-enabled/davec.conf`
- `/etc/apache2/sites-enabled/hermes.polymicro.net-le-ssl.conf`

_Importance: 4 · Confidence: 1_
