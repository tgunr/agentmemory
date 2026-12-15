---
type: CommandRun
title: Add DMARC TXT record to Cloudflare
description: Configuring email security policy for calrtoncrafted.org
resource: agentmemory://observation/obs_mw22fg4g_a6142cd1d3f9
tags: ["DMARC", "DNS TXT record", "Cloudflare DNS", "Email security", "commandrun"]
timestamp: 2026-11-04T12:00:57.180258+00:00
source: agentmemory
session_id: local-1da1cb48b02fa4aab69e76c22567805e283b8bc6bf698a759d52f26f30edc976
importance: 5
confidence: 1
---
# Summary

A new DMARC TXT record was successfully added to the Cloudflare DNS for calrtoncrafted.org. The record is configured with a 'p=none' policy to monitor email authentication via aggregate reports sent to davec@mac.com.

## Facts
- Record type: TXT
- Name: _dmarc.calrtoncrafted.org
- Content: v=DMARC1; p=none; rua=mailto:davec@mac.com
- Policy mode: monitor-only (p=none)
- Zone ID: 3c41322c5ead3ddc46e7688d57a5efdd
- Record ID: c1d11d8dd1d55436f1f0f6e1737a7d02

## Concepts
- DMARC
- DNS TXT record
- Cloudflare DNS
- Email security

_Importance: 5 · Confidence: 1_
