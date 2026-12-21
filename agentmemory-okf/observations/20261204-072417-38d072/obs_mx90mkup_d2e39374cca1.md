---
type: CommandRun
title: SSH inspection of pve server and Apache virtual hosts
description: Remote diagnostics on 10.1.2.1 for carlton sites
resource: agentmemory://observation/obs_mx90mkup_d2e39374cca1
tags: ["SSH remote execution", "Apache virtual host configuration", "NameVirtualHost", "Linux file permissions", "commandrun"]
timestamp: 2026-12-04T13:24:36.241458+00:00
source: agentmemory
session_id: 20261204_072417_38d072
importance: 5
confidence: 1
---
# Summary

A terminal command was executed via SSH to inspect server pve at 10.1.2.1, checking hostname, index.php ownership and permissions, directory listing, and Apache virtual host configuration filtered for carlton. The output confirms carltoncreation.com as the default HTTP virtual host and reveals numerous name-based virtual hosts across ports 80 and 443, including SSL-enabled sites.

## Facts
- Hostname: pve
- Target IP: 10.1.2.1
- File /alpha/sites/cc/index.php owned by davec:davec with permissions 664 and size 25800 bytes
- Directory /alpha/sites/cc contains designs, files, oauth, pages, resources, rw_common, signs, wall subdirectories and multiple config files
- Apache configured as NameVirtualHost on *:80 and *:443
- Default port 80 virtual host: carltoncreation.com (/etc/apache2/sites-enabled/carltoncreation.conf:2)
- Default port 443 virtual host: pve.polymicro.net (/etc/apache2/sites-enabled/000-default-le-ssl.conf:3)
- Multiple vhosts detected including carltontechconsulting.com, cloud.polymicro.net, davec.polymicro.net, docmost.polymicro.net, vert.polymicro.net, webui.polymicro.net, voip.carltontc.com, share.polymicro.net, carltoncrafted.com

## Concepts
- SSH remote execution
- Apache virtual host configuration
- NameVirtualHost
- Linux file permissions

## Files
- `/alpha/sites/cc/index.php`
- `/etc/apache2/sites-enabled/carltoncreation.conf`
- `/etc/apache2/sites-enabled/000-default-le-ssl.conf`

_Importance: 5 · Confidence: 1_
