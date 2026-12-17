---
type: discovery
title: Remote Apache Configuration Discovery via SSH
description: Inspecting remote host 10.1.2.1 Apache VirtualHosts and local files
resource: agentmemory://observation/obs_mvdszdx4_eecca2a45187
tags: ["Apache VirtualHost", "SSH remote execution", "NameVirtualHost", "SSL/TLS configuration", "discovery"]
timestamp: 2026-10-18T12:30:03.058430+00:00
source: agentmemory
session_id: 20261018_072104_8693cd
importance: 5
confidence: 1
---
# Summary

The user executed a remote command via SSH to audit the Apache2 configuration on a remote server (10.1.2.1). This revealed a wide array of VirtualHost definitions for various subdomains and domains, providing a map of the web services hosted on that machine.

## Facts
- Remote host 10.1.2.1 is a Proxmox Virtual Environment (pve) node.
- Apache2 is running with numerous VirtualHost configurations in /etc/apache2/sites-enabled/.
- Identified several active domains including polymicro.net, carltoncreation.com, and others on ports 80 and 443.
- Local directory /Volumes/www/html/ctc/ exists for file checking.
- Python3 html.parser is functional on the local machine.

## Concepts
- Apache VirtualHost
- SSH remote execution
- NameVirtualHost
- SSL/TLS configuration

## Files
- `/etc/apache2/sites-enabled/bbctrl.conf`
- `/etc/apache2/sites-enabled/carltoncreation.conf`
- `/etc/apache2/sites-enabled/polymicro.net.conf`
- `/Volumes/www/html/ctc/`

_Importance: 5 · Confidence: 1_
