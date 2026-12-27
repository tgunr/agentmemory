---
type: file_write
title: Created DNS diagnostic script for polymicro.net
description: Bash script queries Cloudflare authoritative NS for CNAME and A records
resource: agentmemory://observation/obs_muf876l5_fc7c5b9c8aab
tags: ["DNS authoritative lookup", "Cloudflare nameserver", "Bash scripting", "dig command", "file_write"]
timestamp: 2026-09-24T07:44:04.884397+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 3
confidence: 1
---
# Summary

A bash DNS diagnostic script was created to query Cloudflare's authoritative name server directly, bypassing local resolver caching. The script checks CNAME and A records for multiple polymicro.net subdomains and retrieves TTL/answer details for DNS troubleshooting or verification.

## Facts
- Script written to /tmp/auth-dns.sh, resolved to /private/tmp/auth-dns.sh
- 813 bytes written, file verified after write
- Queries Cloudflare NS nelly.ns.cloudflare.com directly to bypass LAN resolver cache
- Looks up CNAME and A records for polymicro.net, pve.polymicro.net, hermes.polymicro.net, ollama.polymicro.net
- Retrieves A record TTLs and full answer sections for apex and subdomains

## Concepts
- DNS authoritative lookup
- Cloudflare nameserver
- Bash scripting
- dig command

## Files
- `/tmp/auth-dns.sh`
- `/private/tmp/auth-dns.sh`

_Importance: 3 · Confidence: 1_
