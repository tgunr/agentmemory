---
type: CommandRun
title: Check TLS cert SAN and Apache proxy modules on remote host
description: SSH to davec@10.1.2.1; HTTPS pve.polymicro.net returned 200
resource: agentmemory://observation/obs_mtr4xy33_80ec9bcb1039
tags: ["TLS certificate", "subjectAltName", "Apache reverse proxy", "mod_proxy", "mod_rewrite", "commandrun"]
timestamp: 2026-09-07T11:06:26.886696+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

Remote host has a working TLS endpoint at pve.polymicro.net returning HTTP 200. Apache has the proxy and rewrite modules needed for a prefix-stripping reverse proxy. The certificate SAN inspection produced no visible output in this run.

## Facts
- SSH command to davec@10.1.2.1 completed with exit code 0.
- openssl subjectAltName inspection of /etc/letsencrypt/live/carltoncreation.com/fullchain.pem produced no visible output.
- HTTPS request to https://pve.polymicro.net/ returned HTTP 200.
- apache2ctl module list includes proxy_module, proxy_http_module, and rewrite_module, plus other proxy modules.

## Concepts
- TLS certificate
- subjectAltName
- Apache reverse proxy
- mod_proxy
- mod_rewrite

_Importance: 5 · Confidence: 1_
