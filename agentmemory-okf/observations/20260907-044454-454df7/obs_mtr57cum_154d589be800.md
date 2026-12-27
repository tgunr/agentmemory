---
type: CommandRun
title: Remote Let's Encrypt and Apache vhost check on davec@10.1.2.1
description: Inspected certificate SANs and enabled Apache site references
resource: agentmemory://observation/obs_mtr57cum_154d589be800
tags: ["Let's Encrypt", "Apache SSL virtual hosts", "subjectAltName certificate inspection", "SSH remote diagnostics", "commandrun"]
timestamp: 2026-09-07T11:13:45.920214+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 2
confidence: 1
---
# Summary

A remote diagnostic SSH command listed Let's Encrypt live certificate directories and checked the carltoncrafted.com certificate SANs plus Apache enabled-site references. The carltoncrafted.com cert includes only DNS:carltoncrafted.com, and the only matching enabled Apache vhost uses that cert and key. carltoncreation.com has certificate directories but no enabled Apache config reference was found.

## Facts
- Ran an SSH command to davec@10.1.2.1 with sudo to inspect /etc/letsencrypt/live and Apache enabled sites; exit code was 0.
- The command was flagged for sudo combined-flag privilege escalation and auto-approved by smart approval.
- /etc/letsencrypt/live contains directories for bbctrl.polymicro.net, carltoncrafted.com, carltoncreation.com, carltoncreation.com-0001, cloud.polymicro.net-0001, davec.polymicro.net-0001, gpt.polymicro.net, hermes.polymicro.net, ollama.polymicro.net, plex.polymicro.net, polymicro.net, polymicro.net-0001, pve.polymicro.net, share.polymicro.net, and webui.polymicro.net.
- The carltoncrafted.com certificate fullchain has Subject Alternative Name DNS:carltoncrafted.com only.
- /etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf sets ServerName carltoncrafted.com, ErrorLog /var/log/apache2/carltoncrafted-error.log, CustomLog /var/log/apache2/carltoncrafted-access.log combined, and SSLCertificateFile /etc/letsencrypt/live/carltoncrafted.com/fullchain.pem plus SSLCertificateKeyFile /etc/letsencrypt/live/carltoncrafted.com/privkey.pem.
- No enabled Apache site configuration mentioning carltoncreation.com was returned by the grep.

## Concepts
- Let's Encrypt
- Apache SSL virtual hosts
- subjectAltName certificate inspection
- SSH remote diagnostics

## Files
- `/etc/letsencrypt/live/carltoncrafted.com/fullchain.pem`
- `/etc/letsencrypt/live/carltoncrafted.com/privkey.pem`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`

_Importance: 2 · Confidence: 1_
