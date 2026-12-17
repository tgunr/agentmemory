---
type: CommandRun
title: DNS Record Audit for polymicro.net
description: Running auth-dns.sh to verify authoritative DNS records
resource: agentmemory://observation/obs_muf879wl_68926d2c2e4b
tags: ["DNS records", "CNAME", "A records", "Cloudflare DNS", "commandrun"]
timestamp: 2026-09-24T07:44:09.184343+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 3
confidence: 1
---
# Summary

The script /tmp/auth-dns.sh was executed to audit the DNS configuration of the polymicro.net domain. It confirmed CNAME chains and resolved multiple A records for the root and various subdomains, identifying Cloudflare as the provider.

## Facts
- polymicro.net A records: 104.21.52.50, 172.67.195.145
- pve.polymicro.net CNAME: polymicro.net; A records: 64.239.109.1, 98.96.55.218
- hermes.polymicro.net CNAME: polymicro.net; A records: 64.239.109.1, 98.96.55.218
- ollama.polymicro.net CNAME: pve.polymicro.net; A records: 64.239.109.1, 98.96.55.218
- DNS is managed via Cloudflare (nelly.ns.cloudflare.com)

## Concepts
- DNS records
- CNAME
- A records
- Cloudflare DNS

## Files
- `/tmp/auth-dns.sh`

_Importance: 3 · Confidence: 1_
