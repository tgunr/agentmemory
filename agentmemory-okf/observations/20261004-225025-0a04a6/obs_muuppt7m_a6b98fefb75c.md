---
type: FileRead
title: Reverse proxy topology reference viewed
description: skill_view read references/polymicro-topology.md for reverse-proxy-triage
resource: agentmemory://observation/obs_muuppt7m_a6b98fefb75c
tags: ["reverse proxy topology", "Apache2 vhost ProxyPass", "NAT port forwarding", "launchd LaunchAgent", "Hermes WebUI outage triage", "fileread"]
timestamp: 2026-10-05T03:51:00.126053+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the polymicro-topology.md reference for the reverse-proxy-triage skill, documenting the full inbound chain from WAN through MikroTik NAT to pve Apache2 vhosts and their backend upstreams. It includes the root cause of a 2026-08-05 hermes.polymicro.net 503 outage (unloaded launchd job on the Mac mini Hermes WebUI) and the exact relaunch/kickstart commands plus watchdog and log paths for triage.

## Facts
- Chain: host.polymicro.net -> 98.96.55.218 (MikroTik hAP ac2 WAN, router 192.168.88.1) -> NAT rules 4/5 dst-port 80/443 on ether1 -> 192.168.88.2 (pve eno1) -> pve Apache2 :443 vhost -> ProxyPass -> backend service
- pve host has three IPs on one box: 192.168.88.2 (eno1 LAN), 10.1.2.1 (eno2 10GbE to Mac), 10.1.3.1 (eno3)
- Host->upstream map: hermes->10.1.2.7:8787, webui->localhost:3001, ollama->10.1.2.7:11434, gpt->10.1.1.1:8080, plex->10.1.1.1:32400, bbctrl->10.1.1.111, node->10.1.1.1:9000, docmost->localhost:4000, vert->localhost:3002, pve->pve web UI
- 2026-08-05 hermes.polymicro.net 503 root cause: Hermes WebUI launchd job ai.hermes.webui unloaded, nothing listening on Mac mini :8787
- Fix: relaunch with launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/ai.hermes.webui.plist then launchctl kickstart -k gui/$(id -u)/ai.hermes.webui; re-enable watchdog ai.hermes.webui-watchdog
- Logs: ~/.hermes/logs/webui.log and webui.error.log; Apache vhost error log /var/log/apache2/hermes-error.log; Let's Encrypt certs under /etc/letsencrypt/live/<host>/

## Concepts
- reverse proxy topology
- Apache2 vhost ProxyPass
- NAT port forwarding
- launchd LaunchAgent
- Hermes WebUI outage triage

## Files
- `references/polymicro-topology.md`

_Importance: 4 · Confidence: 1_
