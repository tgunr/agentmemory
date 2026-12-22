---
type: FileRead
title: Retrieved reverse-proxy-triage diagnostic skill
description: skill_view for homelab reverse proxy 503 triage
resource: agentmemory://observation/obs_muuqvfmq_717c7194b09d
tags: ["reverse proxy troubleshooting", "503 Service Unavailable", "Apache ProxyPass", "nginx proxy_pass", "systemctl", "launchctl", "fileread"]
timestamp: 2026-10-05T04:23:22.076751+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

Viewed the reverse-proxy-triage skill, a layer-by-layer runbook for diagnosing unreachable subdomains behind a reverse proxy. It teaches that a 503 served with the proxy's Server header points to a dead backend rather than DNS/NAT issues, and provides systematic steps from curl/dig/NAT checks through proxy vhost inspection to backend service restart on macOS and Linux.

## Facts
- Skill name: reverse-proxy-triage; diagnoses proxied host 503 tracing the NAT→proxy→backend chain.
- HTTP 503 served with the proxy's Server: header means the proxy is reachable and the upstream backend is down; do not touch DNS/NAT/certs.
- Valid Let's Encrypt cert plus 503 indicates a purely upstream/backend failure, the most common recurring case.
- curl 000/timeout/no TLS means the break is earlier: DNS, router NAT, firewall, or proxy not listening.
- 400/404 from proxy means the proxy is reachable but the upstream path/target is wrong; check ProxyPass/proxy_pass.
- Apache vhost configs live under /etc/apache2/sites-available/<host>.conf; nginx uses server_name and proxy_pass under /etc/nginx/.
- Backend service management: macOS launchctl bootstrap/kickstart; Linux systemctl is-active/start.
- Pitfalls: venv conflation, 503 != network problem, re-enable keepalive/watchdog, MikroTik flash limits, avoid find / on ZFS hosts.

## Concepts
- reverse proxy troubleshooting
- 503 Service Unavailable
- Apache ProxyPass
- nginx proxy_pass
- systemctl
- launchctl

## Files
- `skill://reverse-proxy-triage`

_Importance: 4 · Confidence: 1_
