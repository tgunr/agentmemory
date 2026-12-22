---
type: CommandRun
title: DNS, HTTP, and SSL check for polymicro.net subdomains
description: Terminal diagnostic command flagged for plain HTTP, auto-approved
resource: agentmemory://observation/obs_muf7pp4n_59492cdb5ec8
tags: ["DNS resolution", "HTTP status codes", "SSL/TLS certificates", "Let's Encrypt", "Vercel deployment", "SSH remote execution", "commandrun"]
timestamp: 2026-09-24T07:30:29.108384+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command checked DNS resolution, HTTP connectivity, and SSL certificates for hermes.polymicro.net and ollama.polymicro.net via SSH to pve.root. The scan flagged plain HTTP URLs as HIGH risk but auto-approved the command. Results show ollama.polymicro.net is publicly reachable with HTTP 200, while hermes.polymicro.net returns a Vercel 404 deployment error and its certificate has expired.

## Facts
- hermes.polymicro.net resolves to 98.96.55.218 and 64.239.109.1
- ollama.polymicro.net resolves to 64.239.109.1
- HTTP to hermes.polymicro.net returns 404 from Vercel with X-Vercel-Error: DEPLOYMENT_NOT_FOUND
- HTTP to ollama.polymicro.net returns status 200
- hermes.polymicro.net Let's Encrypt certificate expired Sep 21 18:21:22 2026 GMT
- ollama.polymicro.net Let's Encrypt certificate valid until Dec 19 23:13:32 2026 GMT
- Command was flagged HIGH for plain HTTP URLs and auto-approved by smart approval
- 18 Let's Encrypt live directories exist on pve.root

## Concepts
- DNS resolution
- HTTP status codes
- SSL/TLS certificates
- Let's Encrypt
- Vercel deployment
- SSH remote execution

## Files
- `/etc/letsencrypt/live/hermes.polymicro.net/`
- `/etc/letsencrypt/live/ollama.polymicro.net/`
- `/var/log/apache2/hermes-access.log`

_Importance: 4 · Confidence: 1_
