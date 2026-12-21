---
type: CommandRun
title: Certbot SSL provisioning via SSH for four domains
description: Ran certbot --apache remotely on davec@10.1.2.1 to enable HTTPS
resource: agentmemory://observation/obs_mvdtc7cp_7209584fea3e
tags: ["Let's Encrypt", "Certbot", "Apache HTTPS SSL", "SSH remote execution", "SSL/TLS certificate", "commandrun"]
timestamp: 2026-10-18T12:40:01.074336+00:00
source: agentmemory
session_id: 20261018_072104_8693cd
importance: 6
confidence: 1
---
# Summary

A remote SSH command provisioned Let's Encrypt certificates via Certbot for four domains on an Apache server. The certificates were obtained, deployed to the Apache SSL virtual host, and HTTPS redirect was enabled successfully. Auto-renewal is configured, and the certificates expire on 2027-01-16.

## Facts
- SSH command executed to davec@10.1.2.1 with BatchMode=yes and sudo certbot --apache
- Domains covered: carltontechconsulting.com, www.carltontechconsulting.com, carltontc.com, www.carltontc.com
- Certificate saved at /etc/letsencrypt/live/carltontechconsulting.com/fullchain.pem
- Private key saved at /etc/letsencrypt/live/carltontechconsulting.com/privkey.pem
- Certificate expires on 2027-01-16 with automatic renewal scheduled
- Apache SSL config deployed to /etc/apache2/sites-available/ctc-le-ssl.conf for all four domains
- HTTPS redirect enabled; exit code 0, command auto-approved

## Concepts
- Let's Encrypt
- Certbot
- Apache HTTPS SSL
- SSH remote execution
- SSL/TLS certificate

## Files
- `/etc/letsencrypt/live/carltontechconsulting.com/fullchain.pem`
- `/etc/letsencrypt/live/carltontechconsulting.com/privkey.pem`
- `/etc/apache2/sites-available/ctc-le-ssl.conf`

_Importance: 6 · Confidence: 1_
