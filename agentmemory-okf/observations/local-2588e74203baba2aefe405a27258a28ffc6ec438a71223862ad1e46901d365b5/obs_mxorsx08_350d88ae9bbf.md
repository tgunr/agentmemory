---
type: CommandRun
title: DNS Record Investigation for carltontc.com
description: Running dig commands to inspect MX, A, and TXT records
resource: agentmemory://observation/obs_mxorsx08_350d88ae9bbf
tags: ["DNS lookup", "MX records", "SPF record", "DMARC policy", "dig command", "commandrun"]
timestamp: 2026-12-15T14:01:54.200086+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 3
confidence: 1
---
# Summary

The user executed multiple DNS lookups using the dig command to audit the mail server configuration and security policies for carltontc.com and carltoncrafted.com. The results confirm Google Workspace usage and a quarantine DMARC policy for the primary domain.

## Facts
- carltontc.com MX records: Google (aspmx.l.google.com, alt1-4.aspmx.l.google.com)
- carltoncrafted.com MX records: Cloudflare (route1-3.mx.cloudflare.net)
- carltontc.com A record: 98.96.55.218
- carltontc.com SPF record: v=spf1 include:_spf.google.com ~all
- carltontc.com DMARC record: v=DMARC1; p=quarantine; rua=mailto:dmarc@carltontc.com

## Concepts
- DNS lookup
- MX records
- SPF record
- DMARC policy
- dig command

_Importance: 3 · Confidence: 1_
