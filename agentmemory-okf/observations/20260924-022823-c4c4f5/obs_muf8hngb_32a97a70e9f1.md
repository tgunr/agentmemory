---
type: file_write
title: Create DNS verification script for hermes.polymicro.net
description: Wrote /tmp/ttl-wait-verify.sh to check DNS and HTTP after TTL expiry
resource: agentmemory://observation/obs_muf8hngb_32a97a70e9f1
tags: ["DNS TTL caching", "DNS propagation verification", "bash script", "hermes.polymicro.net", "recursive resolver", "file_write"]
timestamp: 2026-09-24T07:52:13.284436+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 3
confidence: 1
---
# Summary

A bash verification script was written to /tmp/ttl-wait-verify.sh. It waits 210 seconds for recursive DNS caches (TTL 300s) to expire, then checks A record resolution for hermes.polymicro.net via Cloudflare (1.1.1.1), Google (8.8.8.8), and the local resolver, followed by repeated HTTPS GETs and HTTP GETs (expecting 301). The file was written and verified successfully at 708 bytes.

## Facts
- Script path: /tmp/ttl-wait-verify.sh (resolved to /private/tmp/ttl-wait-verify.sh)
- Bytes written: 708
- Script sleeps 210s to allow recursive DNS resolver caches (TTL 300s) to expire
- DNS checks against 1.1.1.1, 8.8.8.8, and default LAN resolver for hermes.polymicro.net A records
- HTTPS checks x5 with --max-time 12, expecting HTTP status codes
- HTTP checks x3 expecting 301 redirects
- File verified: true, lint skipped (no linter for .sh)

## Concepts
- DNS TTL caching
- DNS propagation verification
- bash script
- hermes.polymicro.net
- recursive resolver

## Files
- `/tmp/ttl-wait-verify.sh`

_Importance: 3 · Confidence: 1_
