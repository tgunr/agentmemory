---
type: CommandRun
title: Inspected Apache vhost configs and panel cache file on remote server
description: SSH to root@10.1.2.1; read carltoncreation.conf and carltoncrafted.com-le-ssl.conf
resource: agentmemory://observation/obs_mx97nqfl_6f9a136f1a6d
tags: ["Apache virtual host", "SSL/TLS Let's Encrypt", "PHP-FPM Unix socket proxy", "Apache Alias and directory access control", "commandrun"]
timestamp: 2026-12-04T16:41:27.441882+00:00
source: agentmemory
session_id: 20261204_104002_9430c4
importance: 5
confidence: 1
---
# Summary

An SSH command to the remote server at 10.1.2.1 retrieved two Apache site configurations and identified a cached panel thumbnail. The configs show carltoncreation.com forced to HTTPS and carltoncrafted.com serving PHP via PHP-FPM over a Unix socket, with panel previews aliased from /beta/design/PanelWebcache while source files are access-controlled. This reveals the infrastructure layout for panel design preview serving.

## Facts
- Connected via SSH to root@10.1.2.1 and read /etc/apache2/sites-enabled/carltoncreation.conf and carltoncrafted.com-le-ssl.conf
- Port 80 vhost for carltoncreation.com redirects all HTTP traffic to HTTPS with a permanent rewrite rule
- Port 443 vhost for carltoncrafted.com uses Let's Encrypt certs at /etc/letsencrypt/live/carltoncrafted.com/ and DocumentRoot /alpha/sites/cc
- PHP files are handled via proxy:unix:/run/php/php8.2-fpm.sock|fcgi://localhost/
- Alias /panels maps to /beta/design/PanelWebcache; panel design previews are served live from the render cache, not copied into the webroot
- /beta/design/PanelWebcache/source directory and ^/panels/source URL path are denied via Require all denied and LocationMatch
- /beta/design/PanelWebcache/thumbs/Baroque/1.dxf.png is a PNG image, 400 x 933, 8-bit/color RGBA, non-interlaced

## Concepts
- Apache virtual host
- SSL/TLS Let's Encrypt
- PHP-FPM Unix socket proxy
- Apache Alias and directory access control

## Files
- `/etc/apache2/sites-enabled/carltoncreation.conf`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/beta/design/PanelWebcache/thumbs/Baroque/1.dxf.png`

_Importance: 5 · Confidence: 1_
