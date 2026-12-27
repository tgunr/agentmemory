---
type: discovery
title: Apache reverse-proxy vhost and backend inventory for *.polymicro.net
description: reverse-proxy-debug skill reference: pve (Proxmox, Debian 12) Apache layout and Mac mini launchd recovery steps
resource: agentmemory://observation/obs_muf7ncxg_a008bd692ad8
tags: ["Apache reverse proxy", "vhost / ServerName / ProxyPass", "Proxmox and Debian 12", "Let's Encrypt certificates", "macOS launchd agents and bootstrap/load", "mac mini networking and ollama/hermes services", "503 backend connection refused debugging", "health check watchdog", "discovery"]
timestamp: 2026-09-24T07:28:39.984850+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 5
confidence: 1
---
# Summary

Loaded the reverse-proxy-debug skill reference documenting the pve Apache reverse-proxy layout for *.polymicro.net subdomains, their backend upstreams, and Mac mini launchd recovery steps. It enables mapping a ServerName to its ProxyPass target and diagnosing 503s via Apache error logs or launchd service status.

## Facts
- Frontend proxy host pve is Proxmox running Debian 12; apache2 listens on *:80 and *:443; vhosts live in /etc/apache2/sites-available/ and are symlinked into /etc/apache2/sites-enabled/; LE certs are at /etc/letsencrypt/live/<name>/
- To find which backend a subdomain points at: ssh pve.root 'grep -rl "ServerName <host>" /etc/apache2/sites-available/' then cat /etc/apache2/sites-available/<host>.conf; the ProxyPass/ProxyPassReverse lines give the real http://<host>:<port>/ upstream
- HTTPS 503s are almost always caused by backend connection failures logged in /var/log/apache2/<name>-error.log, e.g. AH00957 "http: attempt to connect to <ip>:<port> failed (111) Connection refused" and AH01114 "HTTP: failed to make connection to backend: <ip>"
- Inventory (as of 2026-08-05): hermes.polymicro.net → http://10.1.2.7:8787 (Mac mini ai.hermes.webui, added 2025-07-03); 503 there means the Mac webui is down → launchctl load ~/Library/LaunchAgents/ai.hermes.webui.plist on the mini
- webui.polymicro.net → localhost:3001 (separate node service, different from hermes); pve.polymicro.net and polymicro.net → localhost static pve with 301 redirect; ollama.polymicro.net → http://10.1.2.7:11434 (Mac mini ollama); gpt.polymicro.net → http://10.1.1.1:8080; bbctrl.polymicro.net → http://10.1.1.111/; docmost.polymicro.net → localhost:4000; vert.polymicro.net → localhost:3002; davec, share, plex, portainer, carltoncrafted.com, mymultimaker, node, pihole use various upstreams
- Mac mini (mini) has en0=10.1.2.7 and en1=192.168.88.7; launchd agents: ai.hermes.webui runs bootstrap.py --no-browser on 0.0.0.0:8787 (hermes backend), ai.hermes.gateway runs hermes gateway run --replace, and ai.hermes.webui-watchdog (StartInterval=300) runs /Users/davec/.hermes/scripts/webui-watchdog.sh which probes http://127.0.0.1:8787/health and launchctl bootstraps the webui if it is down
- Recovery for a *.polymicro.net subdomain on the Mac: from the mini run lsof -iTCP:<port> -sTCP:LISTEN to confirm nothing is listening; launchctl list | grep <label> and if absent launchctl load ~/Library/LaunchAgents/<label>.plist; wait ~2s, re-check the port, then curl https://<host>/ should return 302 not 503

## Concepts
- Apache reverse proxy
- vhost / ServerName / ProxyPass
- Proxmox and Debian 12
- Let's Encrypt certificates
- macOS launchd agents and bootstrap/load
- mac mini networking and ollama/hermes services
- 503 backend connection refused debugging
- health check watchdog

## Files
- `/Users/davec/.hermes/skills/devops/reverse-proxy-debug/references/pve-apache-vhosts.md`

_Importance: 5 · Confidence: 1_
