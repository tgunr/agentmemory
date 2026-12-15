---
type: discovery
title: Skill View: reverse-proxy-triage
description: Diagnostic procedure for 503 errors in proxied environments
resource: agentmemory://observation/obs_muupppj4_1e27141bf534
tags: ["reverse proxy triage", "upstream backend", "HTTP 503 Service Unavailable", "NAT traversal", "vhost configuration", "service management (systemd, launchd)", "discovery"]
timestamp: 2026-10-05T03:50:55.357874+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'reverse-proxy-triage' skill, which provides a systematic layer-by-layer troubleshooting guide for diagnosing unreachable services behind a reverse proxy. This knowledge is crucial for distinguishing between network/DNS issues and crashed backend services.

## Facts
- 503 errors with a specific Server header (e.g., Apache) indicate the proxy is working but the upstream backend is down.
- Triage path: DNS/NAT → Proxy listening status → Proxy config (ProxyPass/proxy_pass) → Backend listening status → Backend service manager (systemd/launchd).
- Common pitfall: Testing dependencies in the wrong virtual environment (venv) compared to the one used by the service manager.
- Warning: Avoid `find /` on ZFS-backed hosts to prevent timeouts.

## Concepts
- reverse proxy triage
- upstream backend
- HTTP 503 Service Unavailable
- NAT traversal
- vhost configuration
- service management (systemd, launchd)

_Importance: 5 · Confidence: 1_
