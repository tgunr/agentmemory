---
type: CommandRun
title: Query DMARC TXT record for carltontc.com via Cloudflare DNS
description: Terminal dig and nslookup commands verified DMARC policy
resource: agentmemory://observation/obs_mxma61lp_2ddbf0548317
tags: ["DNS", "DMARC", "TXT record", "dig", "nslookup", "Cloudflare", "email authentication", "commandrun"]
timestamp: 2026-12-13T20:12:41.245679+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 3
confidence: 1
---
# Summary

A terminal command queried the DMARC TXT record for _dmarc.carltontc.com using three different methods against Cloudflare's gerardo.ns.cloudflare.com nameserver. All queries consistently returned v=DMARC1 with p=quarantine and rua=mailto:dmarc@carltontc.com with a 3600-second TTL. The operation completed successfully with exit code 0.

## Facts
- Queried _dmarc.carltontc.com TXT record against gerardo.ns.cloudflare.com
- DMARC record: v=DMARC1; p=quarantine; rua=mailto:dmarc@carltontc.com
- TTL: 3600 seconds
- Three methods (+tcp, +noedns, nslookup) all returned consistent results
- Exit code 0, no errors

## Concepts
- DNS
- DMARC
- TXT record
- dig
- nslookup
- Cloudflare
- email authentication

_Importance: 3 · Confidence: 1_
