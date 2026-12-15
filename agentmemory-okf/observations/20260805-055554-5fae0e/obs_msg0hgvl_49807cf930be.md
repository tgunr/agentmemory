---
type: discovery
title: Infrastructure Architecture: hermes.polymicro.net
description: Reverse-proxy chain and service recovery for Hermes WebUI
resource: agentmemory://observation/obs_msg0hgvl_49807cf930be
tags: ["reverse-proxy chain", "Apache ProxyPass", "macOS LaunchAgent", "MikroTik NAT", "service watchdog", "discovery"]
timestamp: 2026-08-05T11:36:29.358499+00:00
source: agentmemory
session_id: 20260805_055554_5fae0e
importance: 7
confidence: 1
---
# Summary

Documented the full reverse-proxy chain for the Hermes WebUI service. This mapping is essential for troubleshooting 503 errors and understanding the multi-hop network path from public DNS to the local Mac mini host.

## Facts
- 503 error indicates Hermes WebUI on Mac mini (port 8787) is down
- Traffic path: DNS CNAME -> PVE Public (98.96.55.218) -> MikroTik NAT -> PVE Apache2 -> Mac mini (10.1.2.7:8787)
- Apache config: /etc/apache2/sites-available/hermes.polymicro.net.conf
- Mac mini service managed via LaunchAgent: ai.hermes.webui
- Recovery involves launchctl load or watchdog restart

## Concepts
- reverse-proxy chain
- Apache ProxyPass
- macOS LaunchAgent
- MikroTik NAT
- service watchdog

## Files
- `/etc/apache2/sites-available/hermes.polymicro.net.conf`
- `/Users/davec/Library/LaunchAgents/ai.hermes.webui.plist`
- `/Users/davec/Library/LaunchAgents/ai.hermes.webui-watchdog.plist`
- `/Users/davec/.hermes/scripts/webui-watchdog.sh`

_Importance: 7 · Confidence: 1_
