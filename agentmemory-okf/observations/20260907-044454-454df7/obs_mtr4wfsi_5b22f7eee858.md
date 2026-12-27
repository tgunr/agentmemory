---
type: CommandRun
title: Remote Apache vhost inventory via SSH
description: SSH to davec@10.1.2.1 listing ServerName/ServerAlias/DocumentRoot from /etc/apache2/sites-enabled
resource: agentmemory://observation/obs_mtr4wfsi_5b22f7eee858
tags: ["Apache virtual host configuration", "ServerName", "DocumentRoot", "SSH remote command execution", "commandrun"]
timestamp: 2026-09-07T11:05:16.519637+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

Ran an SSH command on davec@10.1.2.1 to inventory Apache2 virtual host configurations, extracting ServerName, ServerAlias, and DocumentRoot from all enabled site configs. The output maps 17+ domains to their document roots, revealing a mix of polymicro.net subdomains, custom domains (.com), and local services (pihole, portainer, ollama) hosted on this machine.

## Facts
- Command executed over SSH to davec@10.1.2.1 with 30s timeout
- 25 Apache site configuration files enumerated in /etc/apache2/sites-enabled/*.conf
- Notable vhosts: pve.polymicro.net, bbctrl.polymicro.net, carltoncrafted.com, carltoncreation.com, davec.polymicro.net, docmost.polymicro.net, gpt.polymicro.net, hermes.polymicro.net, mymultimaker.com, node.polymicro.net, ollama.polymicro.net, pihole, plex.polymicro.net, portainer, share.polymicro.net, vert.polymicro.net, webui.polymicro.net
- Document roots observed: /var/www/html, /alpha/sites/cc, /home/davec/www, /alpha/drop
- Some files have both -le-ssl and non-SSL variants; portainer.conf and portainer-le-ssl.conf returned no matched directives
- Command exit code 0, no errors

## Concepts
- Apache virtual host configuration
- ServerName
- DocumentRoot
- SSH remote command execution

## Files
- `/etc/apache2/sites-enabled/000-default-le-ssl.conf`
- `/etc/apache2/sites-enabled/bbctrl.conf`
- `/etc/apache2/sites-enabled/bbctrl-le-ssl.conf`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/etc/apache2/sites-enabled/carltoncreation.conf`
- `/etc/apache2/sites-enabled/carltoncreation-le-ssl.conf`
- `/etc/apache2/sites-enabled/davec.conf`
- `/etc/apache2/sites-enabled/davec-le-ssl.conf`
- `/etc/apache2/sites-enabled/docmost.polymicro.net.conf`
- `/etc/apache2/sites-enabled/gpt.conf`
- `/etc/apache2/sites-enabled/gpt-le-ssl.conf`
- `/etc/apache2/sites-enabled/hermes.polymicro.net.conf`
- `/etc/apache2/sites-enabled/mymultimaker.conf`
- `/etc/apache2/sites-enabled/mymultimaker-le-ssl.conf`
- `/etc/apache2/sites-enabled/node.conf`
- `/etc/apache2/sites-enabled/node-le-ssl.conf`
- `/etc/apache2/sites-enabled/ollama.conf`
- `/etc/apache2/sites-enabled/ollama-le-ssl.conf`
- `/etc/apache2/sites-enabled/pihole.conf`
- `/etc/apache2/sites-enabled/plex.conf`
- `/etc/apache2/sites-enabled/plex-le-ssl.conf`
- `/etc/apache2/sites-enabled/portainer.conf`
- `/etc/apache2/sites-enabled/portainer-le-ssl.conf`
- `/etc/apache2/sites-enabled/pve.conf`
- `/etc/apache2/sites-enabled/share.conf`
- `/etc/apache2/sites-enabled/share-le-ssl.conf`
- `/etc/apache2/sites-enabled/vert.conf`
- `/etc/apache2/sites-enabled/webui.polymicro.net.conf`

_Importance: 5 · Confidence: 1_
