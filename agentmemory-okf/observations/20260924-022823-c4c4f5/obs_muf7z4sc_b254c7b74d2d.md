---
type: CommandRun
title: Network probe results for hermes.polymicro.net SSL and routing
description: bash /tmp/probe2.sh executed with 120s timeout
resource: agentmemory://observation/obs_muf7z4sc_b254c7b74d2d
tags: ["SSL certificate expiration", "Let's Encrypt renewal", "network diagnostics", "HTTPS probing", "302 redirect", "conexión fallida", "commandrun"]
timestamp: 2026-09-24T07:37:49.302782+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 5
confidence: 1
---
# Summary

A diagnostic probe script was run to check HTTPS connectivity through multiple network paths and inspect SSL certificate status. Results show the hermes.polymicro.net certificate has expired (valid until Sep 21, 2026), Vercel routing fails completely (000), while home WAN and LAN PVE both return 302 redirects. Let's Encrypt renewal configurations reveal mixed authenticators: standalone for hermes, apache for ollama and pve domains.

## Facts
- HTTPS via home WAN (98.96.55.218) returns HTTP 302
- HTTPS via Vercel (64.239.109.1) returns 000 (connection failed)
- HTTPS via LAN PVE (10.1.2.1) returns HTTP 302
- SSL certificate for hermes.polymicro.net expired on Sep 21 18:21:22 2026 GMT; current date is Sep 24 2026
- Certificate validity: notBefore=Jun 23 18:21:23 2026 GMT, notAfter=Sep 21 18:21:22 2026 GMT, subject CN=hermes.polymicro.net
- Let's Encrypt renewal config for hermes.polymicro.net uses authenticator=standalone
- Let's Encrypt renewal configs for ollama.polymicro.net and pve.polymicro.net use authenticator=apache and installer=apache

## Concepts
- SSL certificate expiration
- Let's Encrypt renewal
- network diagnostics
- HTTPS probing
- 302 redirect
- conexión fallida

## Files
- `/tmp/probe2.sh`
- `/etc/letsencrypt/renewal/hermes.polymicro.net.conf`
- `/etc/letsencrypt/renewal/ollama.polymicro.net.conf`
- `/etc/letsencrypt/renewal/pve.polymicro.net.conf`

_Importance: 5 · Confidence: 1_
