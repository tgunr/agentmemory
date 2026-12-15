---
type: discovery
title: Skill Discovery: reverse-proxy-debug
description: Accessing troubleshooting procedures for subdomain outages
resource: agentmemory://observation/obs_muf7n7ft_9c278cfff304
tags: ["reverse proxy debugging", "502 Bad Gateway", "503 Service Unavailable", "upstream connection refused", "vhost configuration", "service lifecycle management", "Hermes terminal guard bug", "discovery"]
timestamp: 2026-09-24T07:28:32.870865+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 5
confidence: 1
---
# Summary

The user retrieved the 'reverse-proxy-debug' skill content. This skill outlines a systematic methodology for debugging public subdomain outages, emphasizing backend verification over DNS/proxy changes and providing specific commands for different environments (macOS/Linux).

## Facts
- The skill provides a mental model for diagnosing 502/503 errors: DNS → Proxy Host → ProxyConfig → Backend Service.
- A 5xx error at the edge usually indicates the backend process is down, not a DNS or proxy configuration fault.
- Diagnosis steps include DNS resolution, finding vhost config (Apache/Nginx/Caddy), checking proxy error logs, and verifying backend port listening via lsof/ss.
- Identifies a specific "Hermes terminal guard" bug where commands containing 'asyncio' or certain lifecycle scripts fail with a ValueError.

## Concepts
- reverse proxy debugging
- 502 Bad Gateway
- 503 Service Unavailable
- upstream connection refused
- vhost configuration
- service lifecycle management
- Hermes terminal guard bug

_Importance: 5 · Confidence: 1_
