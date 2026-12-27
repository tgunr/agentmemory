---
type: CommandRun
title: Apache Let's Encrypt cert references and live dirs
description: SSH command on pve.root inspecting enabled Apache vhosts and Let's Encrypt live directories
resource: agentmemory://observation/obs_mtr58lwp_30d4eb20462e
tags: ["Apache SSL virtual hosts", "Let's Encrypt certificates", "certbot live symlinks", "SSH remote inspection", "Apache SSLCertificateFile configuration", "commandrun"]
timestamp: 2026-09-07T11:14:44.315726+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 4
confidence: 1
---
# Summary

An SSH command on pve.root enumerated Apache SSL certificate references across enabled vhosts and listed Let's Encrypt live directories. It showed many vhosts share the carltoncreation.com certificate, while others use separate certificates or carltoncreation.com-0001. Output truncated after the carltoncreation.com live directory listing, so the remaining directory details were not captured.

## Facts
- Enabled Apache vhosts reference Let's Encrypt certs for carltoncreation.com, carltoncrafted.com, bbctrl.polymicro.net, davec.polymicro.net-0001, carltoncreation.com-0001, hermes.polymicro.net, plex.polymicro.net, and webui.polymicro.net.
- carltoncreation.com/fullchain.pem and privkey.pem are used by 000-default-le-ssl.conf lines 48-49, carltoncreation-le-ssl.conf lines 16-17, gpt-le-ssl.conf lines 10-11, node-le-ssl.conf lines 14-15, ollama-le-ssl.conf lines 10-11, and share-le-ssl.conf lines 65-66.
- carltoncrafted.com-le-ssl.conf lines 22-23 uses carltoncrafted.com; bbctrl-le-ssl.conf lines 18-19 uses bbctrl.polymicro.net; davec-le-ssl.conf lines 18-19 uses davec.polymicro.net-0001; mymultimaker-le-ssl.conf lines 32-33 uses carltoncreation.com-0001; hermes.polymicro.net.conf lines 42-43 uses hermes.polymicro.net; plex-le-ssl.conf lines 35-36 uses plex.polymicro.net; webui.polymicro.net.conf lines 49-50 uses webui.polymicro.net.
- /etc/letsencrypt/live/carltoncreation.com contains cert.pem -> ../../archive/carltoncreation.com/cert13.pem, chain.pem -> ../../archive/carltoncreation.com/chain13.pem, and fullchain.pem -> ../../archive/carltoncreation.com/fullchain13.pem; the directory is owned by root and dated Jul 23 08:12.
- The command output was truncated after the carltoncreation.com live-directory listing, so full listings for carltoncrafted.com and pve.polymicro.net were not observed.

## Concepts
- Apache SSL virtual hosts
- Let's Encrypt certificates
- certbot live symlinks
- SSH remote inspection
- Apache SSLCertificateFile configuration

## Files
- `/etc/apache2/sites-enabled/000-default-le-ssl.conf`
- `/etc/apache2/sites-enabled/bbctrl-le-ssl.conf`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/etc/apache2/sites-enabled/carltoncreation-le-ssl.conf`
- `/etc/apache2/sites-enabled/davec-le-ssl.conf`
- `/etc/apache2/sites-enabled/gpt-le-ssl.conf`
- `/etc/apache2/sites-enabled/hermes.polymicro.net.conf`
- `/etc/apache2/sites-enabled/mymultimaker-le-ssl.conf`
- `/etc/apache2/sites-enabled/node-le-ssl.conf`
- `/etc/apache2/sites-enabled/ollama-le-ssl.conf`
- `/etc/apache2/sites-enabled/plex-le-ssl.conf`
- `/etc/apache2/sites-enabled/share-le-ssl.conf`
- `/etc/apache2/sites-enabled/webui.polymicro.net.conf`
- `/etc/letsencrypt/live/carltoncreation.com/`

_Importance: 4 · Confidence: 1_
