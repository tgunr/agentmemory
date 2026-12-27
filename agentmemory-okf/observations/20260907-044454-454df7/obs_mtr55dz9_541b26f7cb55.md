---
type: CommandRun
title: Apache/Let's Encrypt cert dirs inaccessible; 443 served by Apache
description: SSH diagnostic to davec@10.1.2.1 for Let's Encrypt and Apache TLS setup
resource: agentmemory://observation/obs_mtr55dz9_541b26f7cb55
tags: ["Let's Encrypt certificate directories", "Apache virtual hosts", "Apache SSL configuration", "HTTPS port 443", "file permission denied", "listening sockets and process ownership", "pmproxy and pmcd services", "commandrun"]
timestamp: 2026-09-07T11:12:14.080574+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

A remote diagnostic tried to inspect Let's Encrypt certificate storage and Apache TLS configuration on davec@10.1.2.1. The certificate directories were not readable by the SSH user, but Apache configuration and listening sockets showed that port 443 is served by Apache2, while pmproxy and pmcd occupy other local high ports.

## Facts
- SSH command ran as davec@10.1.2.1 with a 30 second timeout and attempted to inspect Let's Encrypt directories and Apache configuration/listeners.
- The live directory listing including symlinks could not be opened, and /etc/letsencrypt/archive/ could not be opened; both returned Permission denied, indicating the SSH user lacks read access to those certificate directories.
- apache2ctl -S showed port 80 name-based virtual hosts for polymicro.net, carltoncreation.com, mymultimaker.com, and other sites, with the default 443 server being pve.polymicro.net from /etc/apache2/sites-enabled/000-default-le-ssl.conf:3 and alias polymicro.net.
- Apache emitted AH00558: it could not reliably determine the server's fully qualified domain name and used fe80::ae1f:6bff:fe8d:3621%eno2, suggesting a missing global ServerName directive.
- ss showed 0.0.0.0:443 listening under multiple apache2 processes, including PID 4166380, confirming Apache is the service on 443.
- Separate listeners were found on 0.0.0.0:44321-44323 by pmproxy PID 7815 and pmcd PID 7536, so those ports are distinct from Apache HTTPS.
- The tool output was truncated after the Apache process PID list, so the complete process list was not captured.

## Concepts
- Let's Encrypt certificate directories
- Apache virtual hosts
- Apache SSL configuration
- HTTPS port 443
- file permission denied
- listening sockets and process ownership
- pmproxy and pmcd services

## Files
- `/etc/letsencrypt/live/`
- `/etc/letsencrypt/archive/`
- `/etc/apache2/sites-enabled/000-default-le-ssl.conf`

_Importance: 5 · Confidence: 1_
