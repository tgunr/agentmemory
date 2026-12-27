---
type: FileRead
title: Skill loaded: reverse-proxy-debug
description: Diagnose subdomain/reverse-proxy outages (503/502)
resource: agentmemory://observation/obs_mx9a0mmg_7200d0666cb6
tags: ["reverse proxy debugging", "backend process down", "stale DNS round-robin", "Cloudflare DNS", "certbot renewal", "fileread"]
timestamp: 2026-12-04T17:47:28.264178+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Loaded the reverse-proxy-debug skill document covering diagnosis of subdomain/reverse-proxy outages. It establishes that edge 5xx errors are almost always a dead backend process rather than DNS/proxy/network issues, outlines a six-step verification chain, and documents a stale round-robin DNS pitfall involving a leaked proxied apex A record affecting grey-cloud subdomains.

## Facts
- Public subdomain chain: DNS → frontend proxy host → ProxyPass/upstream → backend service
- 5xx at edge is almost always backend process down, not DNS/proxy/network fault
- Steps: resolve name, find vhost on frontend, read proxy error log (AH00957 connection refused), check backend port listener, check launchd/systemd service state, verify local→proxy→public chain
- Pitfall: intermittent failures indicate stale round-robin DNS; a proxied apex A record (64.239.109.1 Vercel, added 2026-09-11) leaked into grey-cloud subdomains CNAMEing to pve.polymicro.net
- Fix stale DNS via Cloudflare MCP (zone ae182fdb04084b844565051bcdadcf4b), wait TTL 300s, then re-test; check apex with dig @nelly.ns.cloudflare.com +short polymicro.net A
- After DNS fix, cert renewals may also fail; fix DNS first then run certbot renew --cert-name <name> --force-renewal on pve

## Concepts
- reverse proxy debugging
- backend process down
- stale DNS round-robin
- Cloudflare DNS
- certbot renewal

_Importance: 5 · Confidence: 1_
